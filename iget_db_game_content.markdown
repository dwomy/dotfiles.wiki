## game_content
ゲームコンテンツ

```
CREATE TABLE `game_content` (
 `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `original_button` tinyint(1) NOT NULL DEFAULT '0' COMMENT '独自ページへのボタン表示/非表示',
 `original_url` varchar(255) NOT NULL COMMENT '独自ページのURL',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 `demo_url` varchar(255) NOT NULL COMMENT '体験版ゲーム導線URL',
 `app_no` varchar(255) NOT NULL COMMENT 'appNo',
 `buy_id` varchar(32) NOT NULL COMMENT '購入識別文字列',
 `demo_flg` tinyint(1) NOT NULL COMMENT '体験版ゲームがあるかないか',
 `download_file` varchar(255) NOT NULL COMMENT 'androidダウンロードファイル',
 `content_id` int(10) unsigned NOT NULL COMMENT 'コンテントID',
 `supported_url` varchar(255) NOT NULL,
 `support_ios` tinyint(1) NOT NULL DEFAULT '0',
 `support_android` tinyint(1) NOT NULL DEFAULT '0',
 PRIMARY KEY (`id`),
 KEY `content_id_idx` (`content_id`)
) ENGINE=InnoDB AUTO_INCREMENT=82 DEFAULT CHARSET=utf8
```
ゲーム内容を持っている。
それぞれカラム名の通り