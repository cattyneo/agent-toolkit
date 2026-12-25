# Claude Chat で使う

1. [Claude Chat 向け掲載一覧](catalog.md) から上流の固定コミットを開きます。[カタログ](../../catalog/catalog.json) の監査欄と、取得するフォルダの `SKILL.md`・同梱ファイルを確認します。
2. 利用者が内容と権限を確認したら、「Plugins」の「Add」→「Add marketplace」→「Add from a repository」でこのリポジトリを登録し、一覧から対象を追加します。
3. 登録できない場合は、固定コミットから ZIP を作り、「Add」→「Upload plugin」で追加します。ZIP のコマンドは 「Skillの買い物かご」（リポジトリの About 欄のリンク）で出力できます。設定変更が必要な場合は、先に利用者の確認を得ます。

ZIP は上流のコミットで版を固定します。マーケットプレイスは、公式の説明に載っている指定がリポジトリの URL か `OWNER/REPO` だけで、タグは選べません。一覧は更新のたびに最新になりますが、各項目は上流のコミットに固定しています。版を確実に決めたいときは ZIP を使います。外部の Issue・PR はエージェントの入力にしません。

- [Claude 公式の Skill 利用手順](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
- [Claude 公式の Plugin 利用手順](https://claude.com/docs/cowork/guide/plugins)
