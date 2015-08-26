## WEB/DBサーバ
### スペック/用途
|用途|IP|CPU|MEM|DISK|
|:--:|:--:|:--:|:--:|:--:|
|web|115.30.2.3|Xeon X3450 (2.67GHz)|4GB|140GB|
|db|127.0.0.1|Xeon X3450 (2.67GHz)|4GB|137GB|
*ユーザー、パスワードはigetのstgと同じ
*dbはrootになってからssh dbでアクセス


### 備考
現状、gitlabで管理していない。

基本的にガラケーのIPからのアクセスじゃないとi.getmovie.jpに飛ばしている。
whitebaseからのは許可したのでポートフォワードすれば見れるはず。

ガラケーサイトのURL
http://getmovie.jp

管理画面(basicパスワードかかってる。とりあえずi.getmovieのstgiと一緒のにしている)
http://getmovie.jp/adprg

弄ったファイル
// ipの許可
.htaccess
// whitebaseからのアクセスを適当な端末っぽく見せるように設定
public/common/get_device.php

3キャリアのアドレスかweloxのアドレスならregister@getmovie.jpに空メールで会員登録可能。（/public/regist辺りを参照）
カートに入れて購入って感じではなくポイントをあらかじめ購入して本編再生でポイントが引かれる(購入する)イメージっぽい。

#29に沿ったものを消す場合は以下の感じ。
「お気に入り」 = favorate
「カート」 = 概念が無いので無視。

基本ガラケー版での作業はコンテンツ配信停止時の対応と月初/月中報告のみ