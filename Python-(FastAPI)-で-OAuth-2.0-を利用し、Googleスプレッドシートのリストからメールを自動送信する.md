
# 1. 環境準備

## Pythonのインストール: 最新版のPythonをインストールします。

ライブラリのインストール: 以下のライブラリをインストールします。

Bash
`pip install fastapi uvicorn gspread oauth2client`

## Google Cloud Platformのセットアップ:

### 1.プロジェクトを作成します。
・Google Cloud Platform Consoleにアクセス: 
[https://console.cloud.google.com/](https://www.google.com/url?sa=E&source=gmail&q=https://console.cloud.google.com/) 
にアクセスし、Googleアカウントでログインします。
・新しいプロジェクトの作成: 
プロジェクトを作成し、プロジェクト名を設定します。

### 2.スプレッドシートAPIを有効にし、OAuth2.0クライアントIDとクライアントシークレットを取得します。
・APIとサービスの有効化: 
左側のメニューから「APIとサービス」を選択し、「ライブラリ」タブをクリックします。
Google Sheets API と Google Calendar API を検索し、有効にします。（メール送信機能を使用する場合、Gmail APIも有効にする必要があります。）
・認証情報を作成:
左側のメニューから「認証情報」を選択し、「OAuthクライアントIDを作成」をクリックします。
アプリケーションの種類 を「ウェブアプリケーション」を選択し、名前 を入力します。
許可されたJavaScriptオリジン には、ローカル開発環境のURL（http://localhost:8000など）を入力します。
許可されたリダイレクトURI には、コールバックURL（http://localhost:8000/callbackなど）を入力します。
作成 をクリックすると、クライアントIDとクライアントシークレットが発行されます。この情報を安全に保管してください。

### 3.サービスアカウントを作成し、JSONキーをダウンロードします。
・サービスアカウントを作成:
左側のメニューから「IAMと管理」を選択し、「サービスアカウント」をクリックします。
「サービスアカウントを作成」をクリックし、サービスアカウントの名前と役割を設定します。
作成したサービスアカウントを選択し、「キーを作成」をクリックします。
JSONキー を選択し、「作成」をクリックします。ダウンロードされたJSONファイルを安全な場所に保存します。

### 4.JSONキーの利用
作成したJSONキーのファイルパスを、Pythonコードの CLIENT_SECRET_FILE 変数に設定します。
このJSONキーは、Google Cloud Platformへの認証に使用されます。

[注意点]
JSONキーの取り扱い: 
JSONキーは、パスワードと同様に扱ってください。第三者に漏れないように厳重に管理してください。
スコープ: 
OAuth 2.0でアクセスを許可する範囲をスコープといいます。スプレッドシートの読み書き、Gmailの送信など、必要なスコープを適切に設定してください。
OAuth 2.0フロー: 
OAuth 2.0には、認可コードフロー、暗黙的フローなど、複数のフローがあります。使用するアプリケーションに合わせて適切なフローを選択してください。

[その他]
Google Cloud Platformのドキュメント:
Google Cloud Platformのドキュメントには、より詳細な手順が記載されています。
特に、OAuth 2.0に関するドキュメントは、実装の際に役立ちます。
ライブラリの利用:
Pythonでは、Google Cloud Platformの各種サービスを利用するためのライブラリが提供されています。これらのライブラリを利用することで、OAuth 2.0の実装を簡略化できます。


# 2. コード実装
```
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse
from googleapiclient.discovery import build
from google_auth_oauthlib.flow import Flow
from google.auth.transport.requests import Request
from google.oauth2.credentials import Credentials
import gspread
from oauth2client.service_account import ServiceAccountCredentials
import smtplib
from email.mime.text import MIMEText

# グローバル変数
CLIENT_SECRET_FILE = 'credentials.json'
API_NAME = 'sheets'
API_VERSION = 'v4'
SCOPES = ['https://www.googleapis.com/auth/spreadsheets.readonly',
         'https://mail.google.com/mail/u/0/']
REDIRECT_URI = 'http://localhost:8000/callback'

app = FastAPI()

def get_credentials(request: Request):
    if not request.session.get('credentials'):
        flow = Flow.from_clientsecrets_file(
            CLIENT_SECRET_FILE, SCOPES, redirect_uri=REDIRECT_URI)
        authorization_url, state = flow.authorization_url(
            access_type='offline',
            include_granted_scopes='true')
        request.session['state'] = state
        return {'authorization_url': authorization_url}
    else:
        credentials = Credentials(**request.session.get('credentials'))
        if not credentials.valid:
            if credentials.expired and credentials.refresh_token:
                credentials.refresh(Request())
        request.session['credentials'] = credentials.to_dict()
        return credentials

@app.get("/")
async def index(request: Request):
    if not request.session.get('credentials'):
        return {"authorization_url": get_credentials(request)['authorization_url']}
    credentials = get_credentials(request)
    service = build('sheets', API_VERSION, credentials=credentials)
    sheet = service.spreadsheets()
    result = sheet.values().get(spreadsheetId='YOUR_SPREADSHEET_ID',
                                range='Sheet1!A2:B').execute()
    values = result.get('values', [])

    # メール送信処理
    for row in values:
        # それぞれの行の値を使ってメールを送信する処理を記述

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

## コード解説
### OAuth 2.0フローの実装:
ユーザーがアプリケーションにアクセスすると、Googleの認証サーバーにリダイレクトされ、許可を求められます。
ユーザーが許可すると、アプリケーションは認可コードを取得し、アクセストークンを取得します。
取得したアクセストークンを使用して、GoogleスプレッドシートAPIとGmail APIにアクセスします。

### スプレッドシートのデータ取得:
GoogleスプレッドシートAPIを使用して、スプレッドシートからデータを取得します。
メール送信:
取得したデータに基づいて、Gmail APIを使用してメールを送信します。

## 注意点
### セキュリティ:
クライアントシークレットは、安全な場所に保管してください。
アクセストークンは、適切に管理し、漏洩を防ぎましょう。
### エラー処理:
エラーが発生した場合、適切なエラー処理を行い、ユーザーにわかりやすいメッセージを表示しましょう。
### パフォーマンス:
大量のデータ処理を行う場合は、パフォーマンスに注意し、バッチ処理などを検討しましょう。

## その他
### 詳細設定: OAuth 2.0には、様々な設定オプションがあります。
### エラー処理:
### パフォーマンスチューニング:
### セキュリティ:
### デバッグ:
これらの点については、Googleの公式ドキュメントや、Pythonのライブラリのドキュメントを参照してください。

### GoogleのOAuth 2.0ドキュメント: 
https://developers.google.com/identity/protocols/oauth2/

### OAuth 2.0のライブラリ:
google-auth-oauthlib: GoogleのOAuth 2.0認証を行うためのPythonライブラリ
