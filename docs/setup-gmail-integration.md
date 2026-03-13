# Claude Code — Gmail・外部サービス連携セットアップガイド

Claude Codeから Gmail / Chatwork のメールを取得し、マークダウンファイルにまとめるための設定手順。
NotebookLM等のAIツールにメール履歴を投げたい場合に使える。

対応OS：macOS / Windows

---

## 前提条件

- macOS または Windows 10/11
- Google アカウントを持っている
- （Chatwork連携する場合）Chatwork アカウントを持っている

以下のツールは本ガイドの中でインストール手順を説明する：

- Node.js v22以上
- Claude Code
- gws CLI（Google Workspace CLI）

---

## 0. 事前準備：Node.js と Claude Code のインストール

### Node.js のインストール

#### macOS

```bash
# Homebrewを使う場合
brew install node

# または nvm（Node Version Manager）を使う場合
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
nvm install 22
nvm use 22
```

#### Windows

1. https://nodejs.org/ にアクセス
2. LTS版（v22以上）の Windows Installer をダウンロード
3. インストーラーを実行（デフォルト設定のままでOK）
4. インストール後、コマンドプロンプトまたはPowerShellを**新しく開いて**確認：

```powershell
node --version
# → v22.x.x と表示されればOK
```

### Claude Code のインストール

```bash
npm install -g @anthropic-ai/claude-code
```

インストール確認：

```bash
claude --version
```

---

## 1. Gmail連携（gws CLI）

### 1-1. gws CLIをインストール

```bash
npm install -g @googleworkspace/cli
```

インストール確認：

```bash
gws --version
# → gws 0.x.x と表示されればOK
```

### 1-2. Google Cloud Projectのセットアップ

gws CLIは Google Cloud Project の OAuth クライアントを使って認証する。

#### 方法A：gcloud CLIがある場合（簡単）

```bash
gws auth setup
```

対話的にプロジェクト作成・API有効化・OAuthクライアント作成まで自動で行われる。

#### 方法B：手動でセットアップ（gcloud CLIが無い場合）

**ステップ1：プロジェクト作成**

1. https://console.cloud.google.com/ にアクセス
2. 画面上部のプロジェクト選択 → 「新しいプロジェクト」をクリック
3. プロジェクト名を入力（例：`claude-code-gmail`）→ 「作成」

**ステップ2：APIを有効化**

1. 左メニュー「APIとサービス」→「ライブラリ」
2. 以下のAPIを検索して、それぞれ「有効にする」をクリック：
   - Gmail API
   - Google Sheets API（スプレッドシートも使う場合）
   - Google Calendar API（カレンダーも使う場合）
   - Google Drive API（ドライブも使う場合）
   - Google Tasks API（タスクも使う場合）

Gmail連携だけなら **Gmail API のみ有効化すればOK**。

**ステップ3：OAuth同意画面を設定（重要）**

> この手順を飛ばすとOAuthクライアントIDが作成できないので注意。

1. 左メニュー「APIとサービス」→「OAuth同意画面」
2. User Type：「外部」を選択 → 「作成」
3. アプリ情報を入力：
   - アプリ名：任意（例：`gws-cli`）
   - ユーザーサポートメール：自分のGmailアドレス
   - デベロッパーの連絡先メールアドレス：自分のGmailアドレス
4. 「保存して次へ」を押していく（スコープの追加は不要）
5. **テストユーザーの追加**画面で「+ ADD USERS」をクリックし、**自分のGmailアドレスを追加する**
6. 「保存して次へ」→ 完了

**ステップ4：OAuthクライアントIDを作成**

1. 左メニュー「APIとサービス」→「認証情報」
2. 「+ 認証情報を作成」→「OAuthクライアントID」
3. アプリケーションの種類：**「デスクトップアプリ」**
4. 名前：任意（例：`gws-cli`）
5. 「作成」をクリック
6. 作成後に表示されるダイアログで **「JSONをダウンロード」** をクリック

**ステップ5：ダウンロードしたJSONを配置**

macOS：

```bash
mkdir -p ~/.config/gws
mv ~/Downloads/client_secret_*.json ~/.config/gws/client_secret.json
```

Windows（PowerShell）：

```powershell
mkdir "$env:USERPROFILE\.config\gws" -Force
Move-Item "$env:USERPROFILE\Downloads\client_secret_*.json" "$env:USERPROFILE\.config\gws\client_secret.json"
```

### 1-3. OAuth認証（ブラウザでログイン）

```bash
gws auth login --full
```

ブラウザが自動で開くので、Googleアカウントでログインして権限を許可する。

> 「このアプリは確認されていません」という警告が出る場合は「詳細」→「（アプリ名）に移動（安全でないページ）」をクリックして進める。これは自分で作ったOAuthアプリなので問題ない。

**オプション：**

- `--full` → 全スコープ（Gmail読み書き、Drive、Sheets等）を許可
- `--readonly` → 読み取り専用（Gmail取得だけならこれでOK）
- `-s gmail` → Gmail のスコープだけに限定

認証が成功すると認証情報が暗号化保存される。

認証状態の確認：

```bash
gws auth status
# → token_valid: true と表示されればOK
```

### 1-4. Claude Code の MCP設定にgwsを追加

MCP設定ファイルの場所：

- macOS：`~/.claude/mcp.json`
- Windows：`%USERPROFILE%\.claude\mcp.json`

ファイルが無ければ新規作成する。以下の内容を書き込む：

#### macOS

```json
{
  "mcpServers": {
    "gws": {
      "command": "gws",
      "args": ["mcp", "-s", "gmail,sheets,calendar,drive,tasks"],
      "env": {
        "GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE": "/Users/あなたのユーザー名/.config/gws/credentials.enc"
      }
    }
  }
}
```

`あなたのユーザー名` の部分は、ターミナルで `whoami` を実行して出てきた値に置き換える。

#### Windows

```json
{
  "mcpServers": {
    "gws": {
      "command": "gws",
      "args": ["mcp", "-s", "gmail,sheets,calendar,drive,tasks"],
      "env": {
        "GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE": "C:\\Users\\あなたのユーザー名\\.config\\gws\\credentials.enc"
      }
    }
  }
}
```

`あなたのユーザー名` の部分は、PowerShellで `$env:USERNAME` を実行して出てきた値に置き換える。

**ポイント：**

- `"command"` にフルパスを指定してもOK
  - macOS：`which gws` で確認（例：`/Users/xxx/.nvm/versions/node/v22.12.0/bin/gws`）
  - Windows：`where gws` で確認（例：`C:\Program Files\nodejs\gws.cmd`）
- `"-s"` の後のサービス名はカンマ区切りで、使いたいものだけ指定できる
- Gmail だけでいいなら `"gmail"` のみでOK

### 1-5. 動作確認

Claude Code を再起動する（ターミナルで `Ctrl+C` で終了 → `claude` で再起動）。

以下のように聞いてみる：

```
Gmailで最新のメールを5件検索して
```

メールの件名・差出人・日付が表示されれば設定完了。

---

## 2. Chatwork連携

### 2-1. Chatwork APIトークンを取得

1. Chatworkにログイン
2. 右上のプロフィールアイコン →「サービス連携」
3. 「APIトークン」タブ → APIトークンをコピー

### 2-2. MCP設定に追加

`mcp.json`（場所は1-4参照）の `mcpServers` に `chatwork` を追加する：

```json
{
  "mcpServers": {
    "gws": {
      "...（上記Gmail連携の設定をそのまま残す）..."
    },
    "chatwork": {
      "command": "npx",
      "args": ["@chatwork/mcp-server"],
      "env": {
        "CHATWORK_API_TOKEN": "ここにAPIトークンを貼る"
      }
    }
  }
}
```

### 2-3. 動作確認

Claude Code を再起動して（`Ctrl+C` → `claude`）：

```
チャットワークのルーム一覧を見せて
```

ルーム名が表示されれば設定完了。

---

## 3. 完成した mcp.json の全体像

#### macOS版

```json
{
  "mcpServers": {
    "gws": {
      "command": "gws",
      "args": ["mcp", "-s", "gmail,sheets,calendar,drive,tasks"],
      "env": {
        "GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE": "/Users/あなたのユーザー名/.config/gws/credentials.enc"
      }
    },
    "chatwork": {
      "command": "npx",
      "args": ["@chatwork/mcp-server"],
      "env": {
        "CHATWORK_API_TOKEN": "あなたのAPIトークン"
      }
    }
  }
}
```

#### Windows版

```json
{
  "mcpServers": {
    "gws": {
      "command": "gws",
      "args": ["mcp", "-s", "gmail,sheets,calendar,drive,tasks"],
      "env": {
        "GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE": "C:\\Users\\あなたのユーザー名\\.config\\gws\\credentials.enc"
      }
    },
    "chatwork": {
      "command": "npx",
      "args": ["@chatwork/mcp-server"],
      "env": {
        "CHATWORK_API_TOKEN": "あなたのAPIトークン"
      }
    }
  }
}
```

---

## 4. セキュリティに関する注意

- **mcp.json にはAPIトークンが直書きされている。** このファイルをGitリポジトリにコミットしたり、他人に共有しないこと
- **client_secret.json**（Google OAuthクライアントの秘密鍵）も同様に公開しないこと
- `.gitignore` に以下を追加しておくと安心：

```
.claude/mcp.json
.config/gws/
```

---

## 5. NotebookLM用：メール全履歴をマークダウンにまとめるワークフロー

設定が終わったら、Claude Code に以下のように指示するだけ。

### プロンプト例（Gmail）

```
Gmailで、〇〇会社の相手からのメールと私からのメールを全てマークダウンファイルでまとめてほしいです。
要約とかせずにそっくりそのまま文章をコピペしてください。
保存先は ~/Desktop/〇〇会社_メール全履歴.md にしてください。
```

### プロンプト例（Chatwork）

```
チャットワークの「〇〇」ルームのメッセージを全てマークダウンファイルにまとめてください。
そのままの文面でお願いします。
保存先は ~/Desktop/〇〇_チャット全履歴.md にしてください。
```

> **Windows の場合**、保存先は `~/Desktop/` の代わりに `C:\Users\あなたのユーザー名\Desktop\〇〇_メール全履歴.md` のように指定する。

### プロンプトのコツ

Claude は指示しないとメール本文を要約・整形してしまうことがある。
以下のフレーズを入れると原文そのままで出力される：

- 「要約せずにそのままコピペして」
- 「文章を編集・変更しないでそっくりそのまま載せて」
- 「私の文章も相手の文章もそのまま」

逆に、要約が欲しい場合はそのまま指示すれば要約版も作れる。

### 出力されるファイルの形式

```markdown
# 〇〇会社 メール全履歴

期間：全期間

---

## 1. 2026-01-15 10:30｜田中太郎 → 鈴木花子

**件名：お見積もりの件**

（メール本文がそのまま入る）

---

## 2. 2026-01-15 14:00｜鈴木花子 → 田中太郎

**件名：Re: お見積もりの件**

（メール本文がそのまま入る）

---
```

### NotebookLMへの投入

1. 出力されたマークダウンファイルをテキストエディタで開く
2. Google NotebookLM（https://notebooklm.google.com/）にアクセス
3. 「ノートブックを作成」→「ソースを追加」→ テキストをコピペ or ファイルアップロード
4. メール履歴に対して質問・分析ができるようになる

**活用例：**

- 「この案件の経緯を時系列でまとめて」
- 「未回答の質問事項を洗い出して」
- 「先方の要望を箇条書きにして」

---

## 6. トラブルシューティング

### gws auth login でブラウザが開かない

```bash
# 手動でURLをコピーしてブラウザに貼り付ける
gws auth login --full --no-browser
```

### 「このアプリは確認されていません」と表示される

自分で作ったOAuthアプリなので問題ない。
「詳細」→「（アプリ名）に移動（安全でないページ）」で進める。

### 「token_valid: false」になった

トークンが期限切れ。再ログインする：

```bash
gws auth login --full
```

### Claude Code で「MCP server gws failed to start」

- gws のフルパスを確認して mcp.json の `command` に指定する
  - macOS：`which gws`
  - Windows：`where gws`
- Node.js のバージョンが古い場合は v22以上にアップデート

### Chatwork で「401 Unauthorized」

- APIトークンが間違っている or 失効している
- Chatwork の「サービス連携」→「APIトークン」で再発行して mcp.json を更新

### メール検索で件数が少ない

Gmail検索はデフォルトで件数制限がある。プロンプトで件数を指定する：

```
Gmailで「〇〇」のメールを最大100件検索して
```

### Claude Code の再起動方法

MCP設定を変更した後は Claude Code の再起動が必要：

1. ターミナルで `Ctrl+C`（macOS）または `Ctrl+C`（Windows）で終了
2. `claude` で再起動

または、Claude Code 内で `/mcp` と入力して MCP サーバーの接続状況を確認できる。

---

## 7. gws CLI 単体での使い方（参考）

Claude Code を通さず、ターミナルから直接操作することもできる：

```bash
# メール一覧を取得
gws gmail users messages list --params '{"userId": "me", "maxResults": 10}'

# 特定メールの内容を取得
gws gmail users messages get --params '{"userId": "me", "id": "メッセージID"}'

# メール検索
gws gmail users messages list --params '{"userId": "me", "q": "from:example@test.com", "maxResults": 50}'

# Googleスプレッドシートを読む
gws sheets spreadsheets get --params '{"spreadsheetId": "スプレッドシートID"}'

# Googleドライブのファイル一覧
gws drive files list --params '{"pageSize": 10}'
```

> **Windows の PowerShell では**、シングルクォートの中のダブルクォートはそのまま使える。
> コマンドプロンプト（cmd）の場合は、シングルクォートをダブルクォートに変え、中のダブルクォートを `\"` でエスケープする必要がある。
