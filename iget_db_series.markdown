## series
シリーズ

```
CREATE TABLE `series` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `name` varchar(255) NOT NULL COMMENT 'シリーズ名',
 `viewid` smallint(5) NOT NULL DEFAULT '0' COMMENT '表示ID',
 `idx_parent` smallint(2) NOT NULL DEFAULT '0' COMMENT '親索引',
 `idx_child` smallint(2) NOT NULL DEFAULT '0' COMMENT '子索引',
 `series_type` enum('anime','gay','comic') DEFAULT NULL,
 `base_file` varchar(255) DEFAULT NULL COMMENT 'ベースファイル',
 PRIMARY KEY (`id`),
 KEY `name_index_idx` (`name`),
 KEY `idx_parent_viewid_idx` (`idx_parent`,`viewid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

viewidはソートに使われる表示順
idx_parentは名前のひらがなの頭文字の行
idx_childは名前のひらがなの頭文字の50音順
早漏チ○ポ強化合宿　なら　idx_parent=3 idx_child=15
base_fileはコンテンツサーバーのディレクトリ名で、contentテーブルと同様の使われ方をしている。

contentテーブルにseries_idとしてidを持ちリレーションしている。