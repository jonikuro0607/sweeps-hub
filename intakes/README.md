# intakes — こぐもり商店（OCI :8443）への自動投入キュー

ピクル（毎日 21:30 のメルカリ未知商材レーダー）・Cue・`orca_bot` が発掘した仕入候補や調査メモをここに置くと、OCI 側の systemd タイマー（15 分毎）が自動で回収し、`POST /api/push/intakes` へ投入します。

- 同期タイマー: `cogmori-sweeps-pull.timer`（`*:00/15`）が本リポジトリを read-only pull
- 投入タイマー: `cogmori-intake-pull.timer`（`*:03/15`）が `intakes/queue/*.{json,jsonl}` の新規・変更分だけを `run-intake-push.mjs --send` で投入

## 置き場所とファイル名規約

- **ディレクトリ**: `intakes/queue/`（直下のみ、`*.json` または `*.jsonl`、1 ファイル 1MB 以下、シンボリックリンク不可）
- **命名（エージェント間コンフリクト防止）**: 1 日 1 ファイルまたは 1 実行 1 ファイルで分けてください。
  - ピクル: `intakes/queue/YYYY-MM-DD-pickle-<slug>.jsonl`（または `.json`）
  - Cue: `intakes/queue/YYYY-MM-DD-cue-<slug>.jsonl`（または `.json`）
  - `orca_bot`: `intakes/queue/YYYY-MM-DD-orca_bot-<slug>.jsonl`（または `.json`）
- ファイル名に `-pickle-` / `-cue-` / `-orca_bot-` を含めると、`source_agent` 未指定時にも自動補完されます（各イベントに `source_agent` を明記するのが推奨）。

## 共通ルール（厳守）

1. **予算上限で足切りしない**（5 万円以上の高単価品も投入可、購入判断はオーナーが UI 上で行う）。
2. **費用は未確認を `0` で埋めない**（無料と確認できた場合のみ `0`、不明なら省略または `null`）。
3. **個人情報・秘密鍵・API トークンは絶対に含めない**。
4. **`jan` がまだ分からない未知商材・予約品は `"jan": null`（または省略）でそのまま投入可**（仮キー `"UNKNOWN"` 等は不可）。
5. **内容修正・価格改定は `revision` を上げる**（同一 `source_agent`・`case_id`・`event_id`・`revision` で内容が違うと `409 conflict` になります）。
6. **`case_id` / `event_id` は省略可**（OCI 側が統一規約で自動採番し、`occurred_at` をハッシュに含めないため再探索でも重複排除されます）。

## フォーマット例 1: 未知商材・予約品（`opportunity_intake`）

`intakes/queue/2026-12-25-pickle-mercari.jsonl`（1 行 1 JSON）:

```json
{"type":"opportunity_intake","source_agent":"pickle","method":"RESEARCH","shop_name":"メルカリ","url":"https://jp.mercari.com/item/m123456","title":"商品名","jan":null,"unit_cost_yen":52000,"shipping_yen":850,"commission_yen":0,"note":"初動検知メモ"}
```

- `method`: `LIVE | DROP | LOTTERY | INVITE | PRE_ORDER | RESTOCK | RESEARCH`
- `channel`: 省略可（`pickle` は `LOTTERY`/`INVITE` なら `x_lottery`、それ以外は自動で `scout`）。
- `other_fees_yen`: 確認済みのときだけ整数で追加（不明なら省略）。
- `jan`: 判明時のみ 8 桁または 13 桁の数字文字列。

## フォーマット例 2: AI 調査メモ（`ai_research_note`）

`intakes/queue/2026-12-25-cue-research.json`:

```json
[
  {
    "type": "ai_research_note",
    "source_agent": "cue",
    "channel": "flea_research",
    "jan": null,
    "proposal_reason": "相場が直近3日で上昇",
    "counter_evidence": "再販アナウンスの可能性あり",
    "market_note": "初動のみ注視",
    "search_links": ["https://jp.mercari.com/search?keyword=example"]
  }
]
```

## 更新手順

```bash
git pull --rebase
# intakes/queue/YYYY-MM-DD-<agent>-<slug>.jsonl を作成または追記
git add intakes/queue/YYYY-MM-DD-<agent>-<slug>.jsonl
git commit -m "intake(<agent>): YYYY-MM-DD 候補追加"
git push
```

投入結果は OCI 側 `journalctl -u cogmori-intake-pull.service` で確認できます。
