# Spec-Driven Presentation Maker セットアップ手順（Windows）

Kiro + MCP サーバーを使って、AIにPowerPointプレゼンテーションを自動生成させるハンズオンの環境構築手順です。

---

## 前提条件

- Windows 10 / 11
- インターネット接続
- Kiro インストール済み

---

## 1. Python のインストール

1. https://www.python.org/downloads/ にアクセス
2. 「Download Python 3.1x.x」をクリック
3. インストーラーを実行
4. **⚠️ 重要：「Add Python to PATH」にチェックを入れる**
5. 「Install Now」をクリック

### 確認

```
python --version
```

`Python 3.10.x` 以上が表示されればOK。

---

## 2. Git のインストール

1. https://git-scm.com/download/win にアクセス
2. インストーラーをダウンロード・実行
3. すべてデフォルト設定で「Next」→「Install」

### 確認

```
git --version
```

---

## 3. uv のインストール

コマンドプロンプトまたはPowerShellで：

```
pip install uv
```

### 確認

```
uv --version
```

---

## 4. リポジトリのクローンとセットアップ

```
git clone https://github.com/aws-samples/sample-spec-driven-presentation-maker.git C:\work\sample-spec-driven-presentation-maker
```

```
uv sync --directory C:\work\sample-spec-driven-presentation-maker\mcp-local
```

50個程度のパッケージがインストールされます（1〜2分）。

---

## 5. Kiro の MCP 設定

Kiro の MCP 設定ファイルを開きます：

- コマンドパレット（Ctrl+Shift+P）→「MCP」で検索
- または直接ファイルを編集：`%USERPROFILE%\.kiro\settings\mcp.json`

`mcpServers` の中に以下を追加：

```json
"spec-driven-presentation-maker": {
  "command": "uv",
  "args": [
    "run",
    "--directory",
    "C:\\work\\sample-spec-driven-presentation-maker\\mcp-local",
    "python",
    "server.py"
  ],
  "disabled": false
}
```

保存すると Kiro が自動的にMCPサーバーを認識します。

---

## 6. 動作確認

Kiro のチャットで以下を入力：

```
利用可能なテンプレートを一覧表示して
```

`blank-dark` と `blank-light` が表示されれば成功です。

---

## トラブルシューティング

### `python` コマンドが見つからない

- Python インストール時に「Add Python to PATH」にチェックを入れ忘れた可能性
- 対処：Python を再インストールし、チェックを入れる。またはコマンドプロンプトを再起動

### `uv` コマンドが見つからない

- `pip install uv` 後にターミナルを再起動してください

### MCP サーバーが認識されない

- `mcp.json` の JSON 構文エラーを確認（カンマの過不足など）
- パスの `\` は `\\` にエスケープされているか確認
- Kiro を再起動してみる

### `uv sync` でエラーが出る

- Python 3.10 以上であることを確認
- ネットワーク接続を確認（プロキシ環境の場合は設定が必要）
