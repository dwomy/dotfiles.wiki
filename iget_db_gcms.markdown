## gcms
gcmsサーバーから取得したIDを保存するテーブル

```
CREATE TABLE `gcms` (
 `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `reg_id` varchar(255) NOT NULL DEFAULT '0' COMMENT 'registationID',
 `device_id` varchar(127) NOT NULL DEFAULT '0' COMMENT 'deviceID',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `reg_id_idx_idx` (`reg_id`),
 KEY `device_id_idx_idx` (`device_id`)
) ENGINE=InnoDB AUTO_INCREMENT=129296290 DEFAULT CHARSET=utf8;
```

2014101まで動いていた謎のテーブル
会員登録時に登録されるとのことだが、1億2千9百万件を超えているのでそれはおかしい
必要なければ真っ先に消したいテーブル