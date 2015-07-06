## girl
女の子

```
CREATE TABLE `girl` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `name` varchar(255) NOT NULL COMMENT '女の子名',
 `viewid` smallint(5) NOT NULL DEFAULT '0' COMMENT '表示ID',
 `idx_parent` smallint(2) NOT NULL DEFAULT '0' COMMENT '親索引',
 `idx_child` smallint(2) NOT NULL DEFAULT '0' COMMENT '子索引',
 `base_file` varchar(255) DEFAULT NULL COMMENT 'ディレクトリ名',
 `updated_flg` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'ディレクトリ名更新済みフラグ',
 PRIMARY KEY (`id`),
 KEY `name_index_idx` (`name`),
 KEY `viewid_idx` (`viewid`),
 KEY `idx_parent_viewid_idx` (`idx_parent`,`viewid`)
) ENGINE=InnoDB AUTO_INCREMENT=642 DEFAULT CHARSET=utf8
```

viewidはソートに使われる表示順
idx_parentは名前のひらがなの頭文字の行
idx_childは名前のひらがなの頭文字の50音順
矢沢優歩　なら　idx_parent=8 idx_child=36
base_fileはコンテンツサーバーのディレクトリ名で、contentテーブルと同様の使われ方をしている。

contentテーブルとはref_girl_contentでリレーションしている。