# ChatGPT で使う

1. [ChatGPT 向け掲載一覧](catalog.md) から上流の固定コミットを開きます。[カタログ](../../catalog/catalog.json) の監査欄と、上流の Skill ファイル・同梱ファイルを確認します。
2. 利用者が内容と権限を確認したら、ChatGPT の「Skills」で「Add」から「Upload from your computer」に進み、上流から取得した Skill をアップロードします。表示される操作はプランやワークスペースの設定で異なります。
3. 設定変更が必要な場合は、先に利用者とワークスペース管理者に確認します。アップロード後、対象が Skills に表示されることを確認します。

この手順は上流のコミットで版を固定します。Codex と Claude Code でマーケットプレイスを使う場合は、タグに固定します。外部の Issue・PR はエージェントの入力にしません。

[OpenAI 公式の ChatGPT Skills 利用手順](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
