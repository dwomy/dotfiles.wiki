## actor
女優テーブル

```
Create Table: CREATE TABLE `actor` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(255) NOT NULL COMMENT '出演者名',
  `name_kana` varchar(255) NOT NULL,
  `viewid` smallint(5) NOT NULL DEFAULT '0' COMMENT '表示ID',
  `idx_parent` smallint(2) NOT NULL DEFAULT '0' COMMENT '親索引',
  `idx_child` smallint(2) NOT NULL DEFAULT '0' COMMENT '子索引',
  `base_file` varchar(255) DEFAULT NULL COMMENT 'ベースファイル',
  `description` varchar(255) DEFAULT NULL,
  `updated_flg` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'ディレクトリ更新済みフラグ',
  PRIMARY KEY (`id`),
  KEY `name_index_idx` (`name`),
  KEY `viewid_idx` (`viewid`),
  KEY `idx_parent_viewid_idx` (`idx_parent`,`viewid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
viewidはソートに使われる表示順
idx_parentは名前のひらがなの頭文字の行
idx_childは名前のひらがなの頭文字の50音順
おおぬきあんり　なら　idx_parent=1  idx_child=5
base_fileはコンテンツサーバーのディレクトリ名で、contentテーブルと同様の使われ方をしている。

contentテーブルとはref_actor_contentでリレーションしているが、このテーブルは管理画面で登録、削除が行われているのにフロントエンドでは一切使用されていないので、存在している理由は不明。
今後不要だと判明すればデータベースの容量を減らすためref_actor_contentは消してもいいと思います。
