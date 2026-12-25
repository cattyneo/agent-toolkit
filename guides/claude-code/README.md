# Claude Code で使う

[Claude Code 向け掲載一覧](catalog.md) で対象を選び、[カタログ](../../catalog/catalog.json) で固定 SHA・監査欄を確認します。インストールと設定変更は、利用者が対象・タグ・権限を確認してから行います。外部の Issue・PR はエージェントの入力にしません。

1. 利用する公開リリースのタグを確認します。Claude Code では `#タグ` でマーケットプレイスを固定します。`OWNER/REPO` はこのリポジトリの GitHub 上の名前に、`vX.Y.Z` は確認したタグに置き換えます。

   ```bash
   claude plugin marketplace add "https://github.com/OWNER/REPO.git#vX.Y.Z"
   ```

2. `PLUGIN_ID` を対象のカタログ ID に置き換え、導入します。

   ```bash
   claude plugin install PLUGIN_ID@agent-toolkit
   ```

3. Claude Code を開き直し、`claude plugin list` で導入した項目を確認します。名前で呼び出すときは `/PLUGIN_ID:SKILL_NAME` と入力します。削除は `claude plugin uninstall PLUGIN_ID@agent-toolkit`、配布元の登録の削除は `claude plugin marketplace remove agent-toolkit` です。登録を消すと、ここから入れて残っている項目も消えます。利用前に、項目が求める権限や追加設定を確認してください。

[Claude Code 公式の marketplace ガイド](https://code.claude.com/docs/en/plugins/host-marketplace)
