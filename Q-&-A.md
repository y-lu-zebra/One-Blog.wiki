## Q 1. Backend Lint ルールの行ごとの文字数を変更したいときにどこを編集すればいいですか？

以下の3箇所を編集する必要があります。全箇所は同じ設定値にしましょう。

1. ファイル `tox.ini` の項目 `max-line-length`
2. ファイル `pyproject.toml` の項目 `line-length`
3. PyCharm の場合、`設定` → `エディター` → `コードスタイル` → `次でハードラップ`

## Q 2. Backend 依存パッケージを更新するときに、requirements 周りのみ修正してもいいですか？

pre-commit hooks や GitHub Actions の関連設定にも依存パッケージの項目があるので、以下のファイルも確認しましょう。
- `.pre-commit-config.yaml`
- `tox.ini`
- `backend/requirements*`