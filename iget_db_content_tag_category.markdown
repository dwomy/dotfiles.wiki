## content_tag_category
コンテンツとタグカテゴリーのリレーション

```
CREATE TABLE `content_tag_category` (
 `content_id` int(10) unsigned NOT NULL DEFAULT '0',
 `tag_category_id` int(11) NOT NULL DEFAULT '0',
 `created` int(10) unsigned NOT NULL COMMENT '作成日時',
 `updated` int(10) unsigned NOT NULL COMMENT '更新日時',
 PRIMARY KEY (`content_id`,`tag_category_id`),
 KEY `tag_category_id_idx` (`tag_category_id`),
 KEY `content_id_tag_category_id` (`content_id`,`tag_category_id`),
 CONSTRAINT `content_tag_category_content_id_content_id` FOREIGN KEY (`content_id`) REFERENCES `content` (`id`) ON DELETE CASCADE,
 CONSTRAINT `content_tag_category_tag_cateogry_id_tag_category_id` FOREIGN KEY (`tag_category_id`) REFERENCES `tag_category` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

コンテンツの種別（タグ）を持つtag_categoryテーブルとcontentテーブルをひもづけるテーブル。