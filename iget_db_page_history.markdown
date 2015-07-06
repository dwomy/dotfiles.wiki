## page_history
ページ履歴

```
CREATE TABLE `page_history` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `page_id` int(11) NOT NULL COMMENT 'Page id',
 `source` longtext COMMENT 'ソースコード',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `page_id_index_idx` (`page_id`),
 CONSTRAINT `page_history_page_id_page_id` FOREIGN KEY (`page_id`) REFERENCES `page` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

ページ編集時の履歴テーブル、ページ編集時に登録されていく。