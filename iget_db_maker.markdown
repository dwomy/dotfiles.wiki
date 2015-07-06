## maker
メーカー

```
CREATE TABLE `maker` (
 `maker_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `maker_viewid` smallint(5) DEFAULT NULL,
 `maker_name` varchar(255) DEFAULT NULL,
 `username` varchar(100) DEFAULT NULL COMMENT 'ユーザーネーム',
 `password` varchar(32) DEFAULT NULL COMMENT 'パスワード',
 `pass_view` varchar(100) DEFAULT NULL COMMENT 'パスワード表示',
 `maker_type` enum('movie','comic','threed','game') DEFAULT NULL,
 `label_flg` tinyint(1) DEFAULT NULL,
 `idx_parent` smallint(2) NOT NULL DEFAULT '0',
 `idx_child` smallint(2) NOT NULL DEFAULT '0',
 `base_file` varchar(255) DEFAULT NULL,
 `explanation` text,
 `img_file_name` varchar(255) DEFAULT NULL,
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`maker_id`),
 KEY `maker_id_idx` (`maker_id`),
 KEY `username_password_idx` (`username`,`password`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8
```
maker_viewidはソートに使われる表示順
idx_parentは名前のひらがなの頭文字の行
idx_childは名前のひらがなの頭文字の50音順
ハニーハント　なら　idx_parent=6 idx_child=26
base_fileはコンテンツサーバーのディレクトリ名で、contentテーブルと同様の使われ方をしている。（ほぼ登録自体されていないので使用されているかは不明）
label_flgが１の場合はＤＶＤのレーベルという意味

contentテーブルにmaker_idを持っており、リレーションしているが、このテーブルだけidではなくmaker_idというカラム名なので注意。

バックエンドのcategoryアクションでupdateByAllCondition()というメソッドで
password　と　username　が更新されている。

エンジンは「MyISAM」が使用されている。