# CLAUDE.md

## 運用ルール

- 全ての変更はPR経由で行う: 作業ブランチ→PR作成→ユーザーの明示的な承認（「マージして」等の言葉）→マージ、という順序を厳守する。`main`への直接pushはブランチ保護で技術的にも禁止されている
- `data/models.json`の`deprecated_at`/`shutdown_at`を設定する変更には、対応する`deprecated_source`/`shutdown_source`に各社公式ドメインの`https://`URL（廃止告知等の出典）を必ず添える。出典を提示できない場合はこれらのフィールドを設定しない（`scripts/__tests__/validate-model-dates.test.mjs`がCIで機械的に検証する）
- 「〜を廃止/retireする」変更は、該当プロバイダーのAPIを実際に叩いて現存しないことを確認してから行う

## 2026-08-15インシデントの記録

**何が起きたか**: 2026-07-28、コミット`2027ead`（`main`へPRを経由せず直接push）が、`gpt-5.4`・`gpt-5.5`・`gemini-3.1-flash-lite`・`gemini-3-flash`・`claude-opus-4-8`の5モデルに、出典の確認なしで`deprecated_at`/`shutdown_at`を一括設定した。これにより`gpt-5.4`・`gpt-5.5`が約3週間、ユーザーのモデル選択UIから消えた状態が続いた（実際は現役のモデルだった）。

**なぜ起きたか**: 当時のこのリポジトリには`CLAUDE.md`・レビュープロセス・`main`直接pushを防ぐ技術的な歯止めが一切存在せず、「新バージョンが出た＝旧バージョンは廃止された」という未検証の推測が、レビューを経ずにそのまま`main`へ反映されてしまった。

**対応**: `gpt-5.4`・`gpt-5.5`・`gemini-3.1-flash-lite`は実データ確認の上でPR #9・#10により是正済み。本ガバナンス強化（ブランチ保護・出典必須スキーマ・CI検証・本ファイル）は、この種の再発を防ぐために導入された。
- `data/models.json`を更新するPRをマージした後は、必ずjsDelivrのキャッシュをパージする: `curl https://purge.jsdelivr.net/gh/bash0816/Magi-Server@main/data/models.json`。パージしないとアプリは最大12時間古いモデル一覧のままになる（2026-12-27に再発）。パージ後はCDN側の`data/models.json`に新モデルが入っていることを確認する
