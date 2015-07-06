## page_link
ページリンク

```
CREATE TABLE `page_link` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `page_id` int(11) NOT NULL COMMENT 'Page id',
 `uri_type` enum('none','raw','route','function') NOT NULL DEFAULT 'none' COMMENT 'URI種別',
 `uri` text COMMENT 'URI',
 `argument` varchar(255) DEFAULT NULL COMMENT 'ページリンクタグの引数(CSV)',
 `is_display` tinyint(1) NOT NULL DEFAULT '1' COMMENT '表示フラグ',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `page_id_idx` (`page_id`),
 CONSTRAINT `page_link_page_id_page_id` FOREIGN KEY (`page_id`) REFERENCES `page` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
/dev/enterからページを新しく作成した際にリンクをつけた場合コチラに登録される。
システム的な部分なので覚えなくとも問題はない。