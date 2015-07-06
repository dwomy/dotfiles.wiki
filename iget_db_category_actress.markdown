## category_actress

```
CREATE TABLE `category_actress` (
  `category_actress_id` int(11) NOT NULL AUTO_INCREMENT,
  `category_actress_viewid` smallint(5) NOT NULL DEFAULT '0',
  `category_actress_name` varchar(128) NOT NULL DEFAULT '0',
  `idx_parent` char(6) NOT NULL DEFAULT '0',
  `idx_child` char(6) NOT NULL DEFAULT '0',
  PRIMARY KEY (`category_actress_id`,`category_actress_name`),
  UNIQUE KEY `category_actress_id` (`category_actress_id`),
  KEY `category_actress_name` (`category_actress_name`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```
category_actress_viewidはソートに使われる表示順
idx_parentは名前のひらがなの頭文字の行
idx_childは名前のひらがなの頭文字の50音順

エンジンは「MyISAM」が使用されている。

他のテーブルのクラスファイルでJOINされているわけでもなく、クラスファイルを持っているわけでもない
フロントエンドでもバックエンドでも使用されておらず、スキーマにも書かれていない謎のテーブル。

存在する意味はないと思われる。
