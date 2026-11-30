---
title: "DeepSeek V4.1 Flashを日本で使うコスト・時間・保守の現実解"
description: "V4.1 Flashは安いが、ピーク料金が日本の業務時間に重なる。単価とキャッシュでコストを、出力速度と夜間バッチで時間を、モデルID差し替えと自前運用の判断で保守を整理し、試算コードとスケジューリング例を示す。"
category: operations
tags:
  - DeepSeek
  - V4.1-Flash
  - コスト
  - レイテンシ
  - 運用
publishedAt: 2026-11-30
draft: false
series: "コスト・性能"
order: 1
difficulty: intermediate
minutes: 13
---

[![動画を見る](https://img.youtube.com/vi/we4ckDQ1Vls/0.jpg)](https://www.youtube.com/watch?v=we4ckDQ1Vls)

## リード

DeepSeek V4.1 Flash は「安い」とだけ紹介されがちだが、日本のチームが使うと別の論点が出てくる。料金のピーク帯が業務時間に重なること、長文・エージェント用途で効くキャッシュの扱い、そして `deepseek-flash` というモデルIDの実体が更新されることだ。

この記事は、コスト・時間・保守の3軸で「日本の現場でどう運用するか」を決めるための材料をまとめる。

## 前提

- 想定読者: DeepSeek API を業務システムか社内ツールに組み込もうとしているエンジニア
- 必要な環境: Python 3.11+（`zoneinfo` を使うため）、DeepSeek API キー
- 前提知識: トークン課金の基本、cron / ジョブスケジューラの操作

> 料金・仕様は 2026年11月時点で公開されている二次情報を整理したもの。数値は必ず DeepSeek 公式の Pricing / Change Log と Hugging Face のモデルカードで最終確認してほしい。本記事の数字をそのまま稟議書に貼らないこと。

## 結論から

- **コスト**: オフピークなら入力 $0.15 / 出力 $0.60（100万トークン）。ピークは倍。日本の平日 10:00–13:00 と 15:00–19:00 がピークなので、**バッチは夜間・週末に寄せるだけで単価が半額**になる。
- **時間**: 読み取り層と生成層を分ける CED 構造で、長い入力を読む処理が軽い。KV キャッシュも前世代の約1/4（1トークン約890バイト）とされ、長時間動くエージェントに向く。
- **保守**: `deepseek-flash` は 2026-10-17 に実体が V4.1-Flash-1017 へ差し替わった。**モデルIDは固定でも中身は動く**前提で、評価を定期実行する仕組みが要る。

## コスト：単価表と「ピークの罠」

### 料金の全体像

100万トークンあたりの単価（2026年11月時点の二次情報）。

| 区分 | オフピーク | ピーク |
|---|---|---|
| 入力（キャッシュヒット） | $0.003 | $0.006 |
| 入力（キャッシュミス） | $0.15 | $0.30 |
| 出力 | $0.60 | $1.20 |

ピーク帯は UTC の月〜金 01:00–04:00 と 06:00–10:00（中国の祝日を除く）。**JST に直すと平日 10:00–13:00 と 15:00–19:00** で、昼休みの 13:00–15:00 と夜間、週末、中国の祝日がオフピークになる。

つまり日本の会社のコアタイムがほぼ全部ピークだ。リアルタイム応答が要る機能は仕方ないが、**夜間に回せる処理を昼に流しているなら、それは設計ミス**に近い。

### ピーク判定をコードで持つ

祝日カレンダーを外部に置く前提で、判定は自前で持っておくと事故が減る。

```python
from datetime import date, datetime, time
from zoneinfo import ZoneInfo

UTC = ZoneInfo("UTC")

# UTC 基準。月〜金のみ適用
PEAK_WINDOWS_UTC = ((time(1, 0), time(4, 0)), (time(6, 0), time(10, 0)))


def is_peak(dt: datetime, cn_holidays: set[date]) -> bool:
    u = dt.astimezone(UTC)
    if u.weekday() >= 5:          # 土日は終日オフピーク
        return False
    if u.date() in cn_holidays:   # 中国の祝日もオフピーク
        return False
    return any(start <= u.time() < end for start, end in PEAK_WINDOWS_UTC)
```

`cn_holidays` は `chinesecalendar` などのライブラリか、年1回の手動メンテで持つ。**祝日を無視すると、年間で数十日ぶん損をする**（逆に、祝日を考慮しないと「なぜか今日だけ安い」の原因が分からなくなる）。

### 月額を先に見積もる

「安い」を数字にしないと意思決定できない。リクエスト単価を出す関数を用意する。

```python
PRICES = {
    "offpeak": {"hit": 0.003, "miss": 0.15, "out": 0.60},
    "peak":    {"hit": 0.006, "miss": 0.30, "out": 1.20},
}


def cost_usd(hit: int, miss: int, out: int, peak: bool) -> float:
    p = PRICES["peak" if peak else "offpeak"]
    total = hit * p["hit"] + miss * p["miss"] + out * p["out"]
    return total / 1_000_000
```

たとえば「入力 5,000 トークン（うちキャッシュヒット 4,000）／出力 800 トークン」のリクエストを月 10 万件流す場合。

```python
per_req_off = cost_usd(hit=4000, miss=1000, out=800, peak=False)
per_req_peak = cost_usd(hit=4000, miss=1000, out=800, peak=True)

print(per_req_off, per_req_off * 100_000)   # 約 0.000642 / 約 $64
print(per_req_peak, per_req_peak * 100_000) # 約 0.001284 / 約 $128
```

差額は月 $64 程度。小さいように見えるが、これは**同じ処理を昼に流すか夜に流すかだけの差**で、実装コストはほぼゼロだ。件数が10倍になれば $640 になる。

## 時間：レイテンシとスケジューリング

### 出力速度の目安

Artificial Analysis の計測として、9月版の出力速度は約 175.9 トークン/秒という二次情報がある。800 トークンの出力なら理論値で 4〜5 秒。**最初の1トークンが返るまでの時間（TTFT）は別物**なので、体感速度は必ず自分の環境で測る。

測るときは「入力量を変えて TTFT がどう変わるか」を見る。CED は読み取り層が軽い設計なので、**入力が長くても TTFT の劣化が緩やか**なら設計通りと言える。

```python
import time
from openai import OpenAI  # DeepSeek は OpenAI 互換のエンドポイントを提供

client = OpenAI(api_key=..., base_url="https://api.deepseek.com")

t0 = time.perf_counter()
first = None
stream = client.chat.completions.create(
    model="deepseek-flash",
    messages=[{"role": "user", "content": prompt}],
    stream=True,
)
for chunk in stream:
    if first is None:
        first = time.perf_counter() - t0
print(f"TTFT={first:.2f}s total={time.perf_counter() - t0:.2f}s")
```

> エンドポイントURLとパラメータ名は公式ドキュメントで要確認。OpenAI 互換の SDK が使えるかは時期によって変わる。

### 夜間に寄せる設計

「リアルタイム性が要らない処理」を洗い出すのが先。典型的には以下。

| 処理 | リアルタイム必要か | 寄せ先 |
|---|---|---|
| 問い合わせへの自動返信 | 必要 | ピークでも実行、ただしプロンプトを短く |
| 日次レポート生成 | 不要 | 深夜バッチ（JST 2:00 など） |
| 議事録の要約・抽出 | 不要 | 夜間 or 週末にまとめて |
| 大量ドキュメントの埋め込み生成 | 不要 | 週末 |

スケジューラは JST で書き、内部でピーク判定に通すと意図が読める形になる。

```python
from datetime import datetime
from zoneinfo import ZoneInfo

JST = ZoneInfo("Asia/Tokyo")


def next_run_label(now: datetime | None = None) -> str:
    now = (now or datetime.now(JST)).astimezone(JST)
    return "peak" if is_peak(now, cn_holidays=set()) else "offpeak"
```

cron で組むなら `CRON_TZ=Asia/Tokyo` を宣言しておく。コンテナの TZ が UTC のままで「夜に回したつもりが昼だった」はよくある。

## 保守：モデル更新と自前運用の判断

### モデルIDは固定、中身は動く

`deepseek-flash` は 2026-10-17 に V4.1-Flash-1017 へ切り替わった。**API の呼び出しコードは1行も変えていないのに、出力の傾向が変わり得る**ということだ。

対策はシンプルで、固定の評価セットを定期実行する。

```python
#  nightly_eval.py のイメージ
CASES = [
    {"id": "extract_1", "input": "...", "must_include": ["請求書番号", "合計金額"]},
    {"id": "json_1", "input": "...", "expect_json_keys": ["name", "date"]},
]

def run_eval() -> dict:
    results = {}
    for c in CASES:
        out = call_deepseek(c["input"])
        ok = all(k in out for k in c.get("must_include", []))
        results[c["id"]] = ok
    return results
```

完璧な評価は要らない。**「先月と同じ入力で、明らかに違う出力が出ていないか」**だけ見れば、サイレント更新には十分間に合う。結果は Slack 通知でもファイル出力でもいい。

### 自前ホスティングは「選択肢」であって「前提」ではない

V4.1-Flash は MIT ライセンスで重みが公開されている。ただし必要な GPU メモリ・推論フレームワークの対応状況はモデルカード依存で、**VPS で動かす話と自社 GPU で動かす話は規模がまったく違う**。ここは記憶で語らず、モデルカードの要求スペックを見て判断してほしい。

判断軸はこの3つに絞ると迷わない。

| 要件 | API で足りる | 自前ホスティングが要る |
|---|---|---|
| データを外部に出せない | ✕ | ○ |
| レイテンシを完全に制御したい | △ | ○ |
| とにかく安く済ませたい | ○ | △（GPU 固定費が先に立つ） |
| モデルの更新に追従したくない | ✕ | ○ |

「安いから自前」は大抵逆効果になる。**GPU の固定費は、API の従量費がゼロの月でも発生する**。

## つまずきポイント

| 症状 | 対処 |
|---|---|
| 請求が想定の2倍 | ピーク判定の漏れ。コンテナ TZ が UTC のまま、中国祝日を未考慮 |
| キャッシュヒット率が上がらない | プロンプト先頭に可変データ（日付・ユーザー名・検索結果）を置いている。固定部分を前に、可変部分を後ろに寄せる |
| 先月と同じ入力なのに出力が変わった | モデルIDの実体差し替え。評価セットを定期実行して検知する |
| 長文入力でタイムアウト | 出力をストリーミングにする。入力側は分割かキャッシュ前提の設計に変える |
| 祝日なのに料金が倍 | 中国の祝日カレンダーを年次で更新していない |

## まとめ

- コストは単価より**時間帯**で決まる。日本の平日昼がピークなので、バッチを夜間・週末に寄せるだけで半額になる
- キャッシュヒットは入力単価を 1/50 にする。プロンプトの**先頭を固定**するだけで効く
- 時間は CED と KV キャッシュ圧縮で長文・長時間エージェントに向く。ただし TTFT は自分の環境で測る
- 保守の中心は**モデルIDのサイレント更新検知**。小さな評価セットを定期実行する
- 自前ホスティングは「データを出せない」等の要件があるときの選択肢。安さだけを理由にしない

## チェックリスト

- [ ] 料金表を公式 Pricing ページで確認した（二次情報のまま使っていない）
- [ ] ピーク判定をタイムゾーン込みで実装し、テストを書いた
- [ ] 中国の祝日カレンダーの更新担当と頻度を決めた
- [ ] 夜間に寄せられる処理を洗い出した
- [ ] プロンプトの先頭が固定文字列になっている（キャッシュヒット用）
- [ ] モデル更新検知用の評価セットを用意し、定期実行に載せた
- [ ] 自前ホスティングの要否を「データ主権」「レイテンシ」「固定費」で判断した