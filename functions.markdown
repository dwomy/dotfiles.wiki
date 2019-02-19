# 機能メモ


### 定期バッチ関連

- www1でrootとkobinユーザーのcronが動いている
    - 集計系とか色々ある


### バックアップ

- 本番DBのバックアップ
    - スレイブ(sdb02)の/root/dbbkup/にバックアップをデイリーで数日分とっている模様
        - スクリプトは/root/bin/配下

### 外部認証系

- Google
    - 任意のGoogleアカウントでGoogle OAuth2.0の設定をすれば良い
    - https://qiita.com/kite_999/items/bddd62c395f260e745bc
- 楽天IDでのログイン
    - 本番環境もSTG環境もクライアント側で許容ドメインを設定してもらう必要あり
- YahooIDでのログイン
    - 本番環境はクライアント側で許容ドメインを設定してもらう必要あり
    - STG環境は別途yahooIDで開発用アカウントを取得すれば動作検証可能

```text
例: YahooのSTG環境設定例、これをクライアント側に伝えて変えてもらったりする
サイトURL：
https://appstgi.getmovie.jp

アプリケーションID：
dj0zaiZpPUxEQVdRalRTYlpGdiZzPWNvbnN1bWVyc2VjcmV0Jng9NjQ-

シークレット：
baf7889b54bab457a4b4c1800ab389a08426bd00

コールバックURL：
https://appstgi.getmovie.jp/yahoo/loginReceive
https://appstgi.getmovie.jp/change_member_type/changeToYahoo
```

### 未分類

- 管理画面のプレビューで使われてる会員IDは、lib/vendor/welox/User/wxPreviewUser.phpで設定されている
- config/key/frontend.gachikey => 広告ASPとの繋ぎ込み処理でユニークなIDを発行する為に使用
    - 使用する度にインクリメントしている
    - ファイルパスはwelox.ymlで定義してます

