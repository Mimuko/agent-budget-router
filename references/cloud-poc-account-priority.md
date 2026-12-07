# Cloud PoC Phase 1・2 — アカウント分類と実務優先運用

> Status: Informative / MY-423 調査成果  
> ABR Core・`budget_context` 自動化は Phase 4 まで対象外。本書は人間起点の枠確認と起動ゲートの整理用である。

## アカウント分類

物理分離や追加契約を必須としない。課金元と優先順位で分類する。

| 分類 | 英語ラベル | 意味 |
|:--|:--|:--|
| 顧客専用 | `Dedicated Customer` | 顧客案件のみが消費する契約（本 Initiative では必須ではない） |
| 個人余剰専用 | `Dedicated Personal Surplus` | 個人開発のみが消費する契約（本 Initiative では必須ではない） |
| **共用・実務優先** | **`Shared / Business Priority`** | **顧客案件と個人開発が同一契約プールを共有し、実務を常に優先する** |
| Linear ワークスペース credits | `Linear Workspace AI Credits` | Claude / ChatGPT サブスクとは別の前払い枠（Linear Code・Automation） |

MY-423 対象の Claude Pro・ChatGPT Business は **`Shared / Business Priority`** に分類する。

## Phase 1・2 で許容する運用

- 人間が各 Provider の Usage 画面（または ABR `capture-codex` 等の読取専用経路）で**残量を確認**する。
- 実務に必要な枠が確保されていると判断したうえで、**明示的な余剰判定**（口頭・Issue コメント・チェックリスト）を記録してから個人開発のクラウド起動を許可する。
- 動的余剰判定、予約枠の機械的確保、3 Host 横断 snapshot、ABR `budget_context` への自動投入は **Phase 4** まで着手しない。
- 枠・費用が不明、従量切替（usage credits / 追加 credits 購入 / Linear credits 投入）が有効、または実務優先を満たせない場合は**個人開発の起動を保留**する。

## 顧客枠の保護（共用アカウント）

物理分離の代わりに次を守る。

1. **優先順位**: 顧客案件の利用を個人開発より常に優先する。競合しうる時間帯の自律起動は避ける。
2. **窓の意識**: Claude は 5 時間枠と週次枠を別に見る。ChatGPT / Codex は一般週次と Code Review 枠を混同しない（公式上 Code Review は GitHub 経由のみ別計上）。
3. **従量の封印**: Claude usage credits OFF、ChatGPT credits 自動購入 OFF、Linear automatic reload OFF を起動前提とする（未確認なら起動しない）。
4. **経路の偏り**: 第一候補 A（実装 = Claude Code on the web、レビュー = Codex GitHub）は、一般 Codex 週次が逼迫しているとき **Codex Cloud 実装を厚く回さない**。
5. **完全な予約保証はしない**: 人間確認と余剰判定でも、同時手動利用との競合は排除できない。Phase 4 以前は「安全側の保留」をデフォルトとする。

## ABR 流用範囲（読取整理）

| 領域 | Phase 1・2 | Phase 4 |
|:--|:--|:--|
| `estimate_task` / `GO`→`DIRECT` 等のタスク規模判定 | 参考にできる（起動ゲートの補助） | 継続 |
| `capture-codex` / `codex_account_snapshot` | Codex **一般 primary** の読取のみ。Code Review 枠は含まない | 正規化・複数窓の検討 |
| `budget_context` + `route()` 比率判定 | **手動運用に置換**（自動連携しない） | 固定運用の不足が実測されたら検討 |
| Host 横断残量・予約・競合排他 | 対象外 | MY-294 / MY-414 と合わせて評価 |

## 関連 Issue

- MY-422 — 実務優先・余剰枠活用型基盤（親）
- MY-444 — クラウド実証（候補経路の運用前提が揃えば並行準備可、実起動は別承認）
- MY-423 — 本調査（読取のみ）