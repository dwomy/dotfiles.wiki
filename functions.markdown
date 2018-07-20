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
    - 本番環境もSTG環境もクライアント側で許容ドメインを設定してもらう必要あり
