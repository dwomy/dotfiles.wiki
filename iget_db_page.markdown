## page
ページ

```
CREATE TABLE `page` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `page_category_id` int(11) DEFAULT NULL COMMENT 'Page category id',
 `code` varchar(40) NOT NULL COMMENT '識別名',
 `name` varchar(255) NOT NULL COMMENT '名前',
 `target` enum('common','member') NOT NULL DEFAULT 'common' COMMENT '対象',
 `type` enum('custom','system') NOT NULL DEFAULT 'custom' COMMENT '区分',
 `url` varchar(255) DEFAULT NULL COMMENT 'URL',
 `source` longtext COMMENT 'ソースコード',
 `module` varchar(255) NOT NULL DEFAULT 'default' COMMENT 'Module',
 `template` varchar(255) DEFAULT NULL COMMENT 'テンプレート名',
 `is_editable` tinyint(1) NOT NULL DEFAULT '0' COMMENT '編集フラグ',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `code_index_idx` (`code`),
 KEY `page_category_id_idx` (`page_category_id`),
 CONSTRAINT `page_page_category_id_category_id` FOREIGN KEY (`page_category_id`) REFERENCES `category` (`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
管理画面から編集できるページテーブル。

クライアントが触ることができるのはソースコードのみで、ほかは
backend.php/dev/enter
から作成した際の値が入る。