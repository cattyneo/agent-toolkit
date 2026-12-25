# 監査の記録

入れる前に知っておくべき点がある項目には、内容を書いています。

## accessibility

- 判定: pass-with-notes（2026-12-25）
- 対象: `afa8da942115f2961fdbfa80807ea0b232ff6c00`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 大きい文字の基準を18px（太字14px）と書いているのは誤り。WCAGは18pt（約24px）、太字14pt（約18.7px）
- 点検ツールが無いときは、LighthouseやaxeをNode.jsで版を指定せずに取得して動かす例がある
- 単体で入れると、web-quality-auditへのリンクが1つ切れる。点検の手順には影響しない

## android-testing-setup

- 判定: pass-with-notes（2026-12-25）
- 対象: `c3391a1fd07434c7d4e4b34838cbca26e5f569d0`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- ビルド設定を変え、部品を追加する。作業用のブランチで動かす

## angular-developer

- 判定: pass-with-notes（2026-12-25）
- 対象: `d7fa647197e2f4dc35cb66db4d1b0c2d86be13a5`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- Angular CLIが無い環境で新規作成すると、最新版を取得して実行する
- コードを書くたびにng buildを実行する

## critical-thinking

- 判定: pass-with-notes（2026-12-25）
- 対象: `840bd400cbcb64c8b64d492a144da54fc05776c5`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 元の文書は書き換えない。直した版、短い版、組み直した版、確認事項などを同じフォルダに作る
- 初回にuvがPyYAMLを取得する。版は指定していない
- 最後の推敲はnatural-japaneseに任せる。無ければ推敲していないと返答に書く

## csharp-refactoring

- 判定: pass（2026-12-25）
- 対象: `33c0c744b09ba5c8c0f73b0ec12cbedbc8806412`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## diagnosing-bugs

- 判定: pass（2026-12-25）
- 対象: `688f28b1fffc493a91d0d92f4a41ec1a8a853194`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## docx

- 判定: pass-with-notes（2026-12-25）
- 対象: `719bc4d770751e89b8937629f83a2f87bcdef070`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 変更履歴の一括承認は、時間切れでも「成功」と表示する。結果のファイルを開いて確かめる
- 足りない部品は、版を指定せずに追加で入れる手順になっている
- コメントの追加は、出力先を決めないと元のファイルを上書きする

## dotnet-webapi

- 判定: pass-with-notes（2026-12-25）
- 対象: `33c0c744b09ba5c8c0f73b0ec12cbedbc8806412`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 既存のAPIでは、enumの返り値が数値から文字に変わることがある
- InvalidOperationExceptionを409にする例がある。内部の不具合が隠れるので、独自の例外に分ける
- .NET 10だけの設定が混じる。8や9の案件ではビルドエラーになる

## fastapi

- 判定: pass-with-notes（2026-12-25）
- 対象: `f787b365ff1d86d3112d6acb124e46b2e1ba9997`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- FastAPIの最新版に合わせた内容。古い版の案件では、使っている版を先に伝える
- 公開先が決まっていないと、`fastapi deploy` でFastAPI Cloudへ上げる方法を勧める。コードが社外へ出るので、頼まれるまで実行させない

## flutter-apply-architecture-best-practices

- 判定: pass（2026-12-25）
- 対象: `4525385100af3536abbe04230bcf2fea265ae56d`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- ChangeNotifierを使う設計が前提。別の状態管理を使う案件では方式を伝える

## frontend-design

- 判定: pass（2026-12-25）
- 対象: `719bc4d770751e89b8937629f83a2f87bcdef070`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## gcloud

- 判定: pass-with-notes（2026-12-25）
- 対象: `89b3b354b947a4a19d5f729591f52c4542526eb4`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- gcloud側の確認を省く設定(--quiet)で動く。実行前に対象のプロジェクト名とコマンドを見る
- 作成や設定変更は、禁止リストに無ければ進むことがある。調べるだけなら「変更しないで」と伝える
- Skillを使った印がGoogleに送られる。頼めば外せる

## git-guardrails

- 判定: pass-with-notes（2026-12-25）
- 対象: `688f28b1fffc493a91d0d92f4a41ec1a8a853194`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- コマンドの文字列を見て止めるフックなので、`git -C フォルダ push` のような書き方は通り抜けます。事故を減らすもので、権限の代わりにはなりません。
- `bash` と `jq` が要り、Claude Codeの設定ファイルを書き換えます。

## golang-error-handling

- 判定: pass-with-notes（2026-12-25）
- 対象: `545e9d9aaf00df6a5ac8ff6c7bb3f977a6621bbf`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- goとgitのコマンドを確認なしで動かせる設定が入っている
- 作者自身のライブラリsamber/oopsを勧める
- errors.Joinは1.20、slogは1.21、errors.AsTypeは1.26から使える
- 確認なしで動かせるgitのコマンドには、`git push` や変更の破棄も入る

## grilling

- 判定: pass（2026-12-25）
- 対象: `72188b29f453b07d5759c56e303e1542cb1cea92`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## java-junit

- 判定: pass（2026-12-25）
- 対象: `72b50b3a8e3730d0d4f715cb8202740894414f74`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- JUnit 5と6向け。JUnit 4だけの案件は対象外

## java-springboot

- 判定: pass（2026-12-25）
- 対象: `72b50b3a8e3730d0d4f715cb8202740894414f74`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- Spring Boot 3と4向け。2系は対象外
- 結合テストにDockerを使う案件では、確認時にコンテナが起動する

## natural-japanese

- 判定: pass-with-notes（2026-12-25）
- 対象: `840bd400cbcb64c8b64d492a144da54fc05776c5`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 一部のスクリプトは `uv` で解析用の辞書を自動取得します。
- スクリプトは、読み込んでいるライブラリと外部呼び出しだけを確認しました。
- 入念に直す設定（フルモード）では、環境が許すと `semantic.py` も動きます。約1GBのモデルを取得し、モデルに付いているプログラムの実行も許す設定です（`trust_remote_code=True`）。避けるには「semantic.pyは使わないで」と添えます。

## nihongo

- 判定: pass-with-notes（2026-12-25）
- 対象: `12044c3a03f7f0d9c9951e681235de21ed99db83`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 自分の名前で出す文では、~/.nihongo と作業フォルダの .nihongo にある書き方メモを自動で読む
- メモへの書き込みは、追記する箱と内容を示し、返事をもらってから行う決まり
- MCP（nihongo-mcp）は別に登録したときだけ動く。候補は確認の前に ~/.nihongo/inbox.jsonl へ保存される
- 外部への送信は無い。検査にはPython 3.10以上を使う
- 人から受け取ったフォルダに .nihongo があると、その書き方メモも読む。使う前に中身を見る

## node

- 判定: pass-with-notes（2026-12-25）
- 対象: `80b0da77af6efaed18e8741d9905cac5b95ead08`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 計測の手順で、版を固定しないnpxコマンドを使う（autocannon、@platformatic/flame）
- NestJSなど旧式デコレーターを使う案件には、TypeScriptの設定例が合わない

## optimizing-ef-core-queries

- 判定: pass（2026-12-25）
- 対象: `33c0c744b09ba5c8c0f73b0ec12cbedbc8806412`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## php-best-practices

- 判定: pass-with-notes（2026-12-25）
- 対象: `a57920e5dc3d460335677758a92ec7da0f5bb862`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 個人が作った資料。PHP 8.0から8.6向けで、7系は対象外
- 大量データを分けて読む例は並び順の指定が無い。ORDER BYを足して使う
- ロックの例は、取得に失敗しても処理が進む。戻り値を確かめる

## pptx

- 判定: pass-with-notes（2026-12-25）
- 対象: `719bc4d770751e89b8937629f83a2f87bcdef070`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 既定は英字フォントと目立つ配色。会社のテンプレートがあれば最初に渡す
- 足りない部品は、版を指定せずに追加で入れる手順になっている

## pr

- 判定: pass（2026-12-25）
- 対象: `688f28b1fffc493a91d0d92f4a41ec1a8a853194`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## ruff

- 判定: pass-with-notes（2026-12-25）
- 対象: `5909ea5a409ca1c5cd089c5129fcd0c3467cf67f`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- Skillだけを入れる。プラグインごと入れると、型検査の道具tyの最新版を取って動かす設定も付く

## security-review

- 判定: pass-with-notes（2026-12-25）
- 対象: `6bc9c0e69772c3511c424a063e78f396566927dd`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 手順書はApache-2.0（配布元のLICENSE）、参考資料はOWASP Cheat Sheet Seriesが元でCC BY-SA 4.0です。参考資料に手を加えて配るときは、出典を書き、同じライセンスにします。
- Bash全体を確認なしで使える指定が入っています。Codexでは、Codex側の許可の設定に従います。
- 鍵やパスワードを探す検索例は、見つけた行をそのまま画面に出します。結果を共有する前に消してください。

## show-me

- 判定: pass（2026-12-25）
- 対象: `4d69d20f6e9b57b4fcf0d501ccfb1be961f0f329`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## source-driven-development

- 判定: pass（2026-12-25）
- 対象: `702dac3bb2282d8c88c003acb15070e21331cd08`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## sql-object-impact-analysis

- 判定: pass-with-notes（2026-12-25）
- 対象: `72b50b3a8e3730d0d4f715cb8202740894414f74`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- ファイルの検索が中心。DBの中にしか無いストアドは見つからないので、先に定義を書き出しておく
- 動的SQLは見落としうる。結果は変更前の確認表として使う

## supabase-postgres-best-practices

- 判定: pass（2026-12-25）
- 対象: `c9be0e931b7930f7d02126d04774d904c381e7d7`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## swiftui-pro

- 判定: pass（2026-12-25）
- 対象: `f2920b63995263f57b3e198674e89a602efba6d2`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## tdd

- 判定: pass（2026-12-25）
- 対象: `688f28b1fffc493a91d0d92f4a41ec1a8a853194`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## teach

- 判定: pass（2026-12-25）
- 対象: `688f28b1fffc493a91d0d92f4a41ec1a8a853194`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## terraform-style-guide

- 判定: pass-with-notes（2026-12-25）
- 対象: `5e30fa5c867ba6777c37e4206babfd08049c396f`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 例はTerraform 1.14以上とAWSプロバイダー6系。既存案件では版を先に伝える
- 既存のcountをfor_eachに変えると、作り直しになることがある。適用前に必ずplanを見る
- パスワードをoutputに出す例がある。sensitiveを付けてもstateには残るので、まねしない

## to-questionnaire

- 判定: pass（2026-12-25）
- 対象: `688f28b1fffc493a91d0d92f4a41ec1a8a853194`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## uv

- 判定: pass-with-notes（2026-12-25）
- 対象: `5909ea5a409ca1c5cd089c5129fcd0c3467cf67f`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- Skillだけを入れる。プラグインごと入れると、型検査の道具tyの最新版を取って動かす設定も付く

## vercel-react-best-practices

- 判定: pass-with-notes（2026-12-25）
- 対象: `18e8440f8e9eebe072fe1617bf19af957e942a97`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 配布元にLICENSEファイルはありません。READMEと `SKILL.md` の「MIT」という記載を根拠にしています。
- SVGを軽くする決まりに、版を固定せずに `npx svgo` を動かす例があります。

## vercel-react-native-skills

- 判定: pass-with-notes（2026-12-25）
- 対象: `18e8440f8e9eebe072fe1617bf19af957e942a97`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 部品の追加を勧める決まりが多い。ネイティブ部品は入れた後にアプリの作り直しが要る
- 試験段階の機能（unstable-native-tabs、experimental_backgroundImage）を良い例として挙げている

## verification-before-completion

- 判定: pass（2026-12-25）
- 対象: `522986dabe61efd8bee711a6ffe30df679cf6195`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## vue-best-practices

- 判定: pass（2026-12-25）
- 対象: `198f0cd8f7f9c0a3d9b566ccc16de6677519ee78`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- Vue 3専用。Options APIの案件でも、指定が無ければComposition APIで書く

## webapp-testing

- 判定: pass-with-notes（2026-12-25）
- 対象: `2c5958ecac7cee2b583967a2c4981d0f4a75c579`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- `with_server.py` は、渡された起動コマンドをシェル経由で実行します。自分の案件の開発サーバーだけに使います。

## wp-block-themes

- 判定: pass（2026-12-25）
- 対象: `e6d9f2b65f9d18c991c697423268418bf73cd498`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## wp-plugin-development

- 判定: pass（2026-12-25）
- 対象: `e6d9f2b65f9d18c991c697423268418bf73cd498`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## wp-project-triage

- 判定: pass（2026-12-25）
- 対象: `e6d9f2b65f9d18c991c697423268418bf73cd498`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1

## wp-wpcli-and-ops

- 判定: pass-with-notes（2026-12-25）
- 対象: `e6d9f2b65f9d18c991c697423268418bf73cd498`
- 方法: pattern-search@2026-12-23, reading@2026-12-23, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- WP-CLIは、サイトのデータをまとめて書き換えられます。本番の前に、バックアップと検証環境で確かめます。

## xlsx

- 判定: pass-with-notes（2026-12-25）
- 対象: `719bc4d770751e89b8937629f83a2f87bcdef070`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 再計算にはLibreOfficeが要る。XLOOKUPなど、LibreOfficeが計算できない場合のある数式はExcelで開くまで値が入らない
- 足りないPythonの部品は、版を指定せずに追加で入れる手順になっている
- 既定のフォントはArialなど。日本語の表ではフォントを指定する

## yomiyasu

- 判定: pass-with-notes（2026-12-25）
- 対象: `c39bffbcac7461f8d93c4f7c0c379d691ad947bc`
- 方法: pattern-search@2026-12-25, reading@2026-12-25, cisco-skill-scanner@2.3.4, gitleaks@8.30.1
- 名前で呼んだときか、Skillを使った推敲をはっきり頼んだときだけ使う決まり
- 原稿、資料、最終稿の全文の写しが .yomiyasu フォルダに残る。Gitには入らず、要らなくなれば消してよい
- 付属の検査2本（lintとcheck）は、Claude Codeで許可の確認なしに実行される
- 外部への送信は無い。Pythonの標準機能だけで動く
- 任意のフックは、自分で設定ファイルに貼ったときだけ動く。作業フォルダの .yomiyasu にある登録記録をそのまま信用するので、人から受け取ったフォルダでは使わない
