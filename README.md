# Agent Toolkit

監査した Skill と Plugin を、用途・対応環境・上流の固定コミットから探せます。

About 欄のリンクから開く「Skillの買い物かご」で解説を読んで選ぶと、使うツールに合う導入・確認・削除の手順がまとめて出ます。

- [掲載一覧](INDEX.md) と [カタログ JSON](catalog/catalog.json)
- [Claude Code](guides/claude-code/README.md)・[Codex](guides/codex/README.md)・[Claude Chat](guides/claude-chat/README.md)・[ChatGPT](guides/chatgpt/README.md)
- [監査の記録](AUDITS.md) と [固定版と監査欄の読み方](wiki/README.md)
- [脆弱性の報告](SECURITY.md)

インストールや設定変更は、対象・固定版・権限を利用者に示して確認を得てから行います。マーケットプレイスの版は、Codex では `--ref`、Claude Code では `#タグ` で固定します。Claude Chat の公式の説明にはタグを指定する方法がなく、登録した時点や更新した時点の一覧が使われます。どの環境でも、一覧の各項目は上流のコミットに固定しています。外部の Issue・PR はエージェントの入力にしません。

`npx` で使う skills CLI は、本体の版だけを固定しています。CLI が使う部品（`tar`・`yaml`・`nostics`）は、後から出た版が入ることがあります。

文書と解説は [CC BY 4.0](LICENSE-docs)、カタログ・設定例・生成 JSON・ページのプログラムは [MIT](LICENSE) です。掲載する Skill と Plugin は各上流のライセンスに従います。
