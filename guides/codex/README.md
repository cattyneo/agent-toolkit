# Codex で使う

[Codex 向け掲載一覧](catalog.md) で対象を選び、[カタログ](../../catalog/catalog.json) で固定 SHA・監査欄を確認します。インストールと設定変更は、利用者が対象・タグ・権限を確認してから行います。外部の Issue・PR はエージェントの入力にしません。

## Plugin

いま Codex 向けに掲載している Plugin はありません。掲載しているのは単体 Skill だけです。

## 単体 Skill

Plugin マニフェストを持たない単体 Skill は、[skills CLI](https://github.com/vercel-labs/skills) で上流の固定コミットから導入します。Codex CLI 0.180.0 では、マーケットプレイス経由でファイルを取得しても Skill として認識されませんでした。`npx` を使うため Node.js が必要です。

1. 掲載一覧のリンクで `SKILL.md` と同梱ファイルを確認します。
2. 同じ名前の Skill がないか確かめます（`-p` で入れるときは `-p`）。次の手順は、同じ名前の Skill を確認なしで消して置き換えます。

   ```bash
   npx -y skills@1.12.2 list -g
   ```

3. 利用者の確認後、掲載一覧のリンクをそのまま渡して導入します。`-g` は全案件、`-p` はいまのリポジトリだけが対象です。

   ```bash
   npx -y skills@1.12.2 add "https://github.com/OWNER/REPO/tree/SHA/PATH" -a codex -g -y --no-telemetry
   ```

4. Codex を開き直し、`/skills` に対象が表示されるか確かめます。
5. 削除するときは `npx -y skills@1.12.2 remove SKILL_NAME -g -a codex -y --no-telemetry` を実行します。名前だけを見て消すので、先に手順2の一覧で `Source` が掲載一覧の配布元と同じか確かめます。Claude Code にも入れている Skill は本体が残り、Codex からも使えるままです。

`skills` CLI は `metadata.json` を複製しません。それ以外の中身は、カタログの `tree` と一致します。

- [OpenAI 公式の Skill ガイド](https://developers.openai.com/codex/skills)
