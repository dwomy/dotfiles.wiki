## part
パーツ

```
CREATE TABLE `part` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `part_category_id` int(11) DEFAULT NULL COMMENT 'PART_CATEGORY_ID',
 `name` varchar(255) NOT NULL COMMENT '名前',
 `description` longtext COMMENT '説明',
 `is_enabled_common` tinyint(1) NOT NULL DEFAULT '0' COMMENT '共通ページ用ソースコードの有効フラグ',
 `common_source` longtext COMMENT '共通ページ用ソースコード',
 `is_enabled_member` tinyint(1) NOT NULL DEFAULT '0' COMMENT '会員ページ用ソースコードの有効フラグ',
 `member_source` longtext COMMENT '会員ページ用ソースコード',
 `template` varchar(255) NOT NULL COMMENT 'partial name',
 `argument` varchar(255) DEFAULT NULL COMMENT '引数',
 `sort_order` int(11) NOT NULL DEFAULT '9999' COMMENT '表示順',
 `is_valid` tinyint(1) NOT NULL DEFAULT '0' COMMENT '有効フラグ',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 UNIQUE KEY `name_index_idx` (`name`),
 KEY `part_category_id_idx` (`part_category_id`),
 CONSTRAINT `part_part_category_id_category_id` FOREIGN KEY (`part_category_id`) REFERENCES `category` (`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
ページ編集時に使用できるパーツが入っているテーブル。
/dev/enterから追加できる。