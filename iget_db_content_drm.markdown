## content_drm

```
CREATE TABLE `content_drm` (
 `content_drm_id` int(11) NOT NULL AUTO_INCREMENT,
 `base_file` varchar(255) NOT NULL COMMENT 'ディレクトリ名',
 `contents_key` varchar(200) NOT NULL COMMENT 'DRMキー',
 `seg` varchar(10) NOT NULL,
 PRIMARY KEY (`content_drm_id`),
 KEY `base_file_idx` (`base_file`),
 KEY `contents_drm_idx` (`contents_key`)
) ENGINE=InnoDB AUTO_INCREMENT=18871 DEFAULT CHARSET=utf8
```

フロントエンドのandroidアクションのexecuteGetKey()にアクセスがあった時に見に行っているが
登録、更新、削除処理が一切ないテーブル

アクセスはあるようなので、恐らくはコンテンツの整合性を見ている。
内容を解明できた方はこの記事を編集して下さい。
