### Google OAuthのセットアップ
https://console.cloud.google.com/apis にアクセス。

プロジェクトを作成。プロジェクト名は任意で構いません。
<img src="https://i.gyazo.com/625bd811957092454b0c02c76872ec52.png" alt="Image from Gyazo" width="500"/>

1. 認証情報の作成

「認証情報を作成」をクリック後、「OAuthクライアントID」を選択してください。
<img src='https://i.gyazo.com/d67cf59a001c2f388d847dcb2df33da7.png' width='500'/>

その後、User Typeは「外部」を選択し、作成ボタンを押下します。  
OAuth同意画面では、必須の情報のみを入力し、次へ進みます。  
スコープは何も設定せず次へ。  
テストユーザーも同様です。  
その後、最下部の「ダッシュボードへ戻る」をクリックしてください。

もう一度、「認証情報を作成」をクリック後、「OAuthクライアントID」を選択してください。  
以下のように入力後、下の作成ボタンを押下するとクライアントIDとクライアントシークレットが作成されます。  
これらをそれぞれ、`AUTH_GOOGLE_ID`と`AUTH_GOOGLE_SECRET`に設定してください。  
<img src='https://i.gyazo.com/6473d7190303210d5227ca7c435db40e.png' width='500'/>