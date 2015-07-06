## part_tag
パーツとタグのリレーション

```
CREATE TABLE `part_tag` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `part_id` int(11) NOT NULL COMMENT 'Part id',
 `tag_id` int(11) NOT NULL COMMENT 'Tag id',
 PRIMARY KEY (`id`),
 KEY `part_id_idx` (`part_id`),
 KEY `tag_id_idx` (`tag_id`),
 CONSTRAINT `part_tag_part_id_part_id` FOREIGN KEY (`part_id`) REFERENCES `part` (`id`) ON DELETE CASCADE,
 CONSTRAINT `part_tag_tag_id_tag_id` FOREIGN KEY (`tag_id`) REFERENCES `tag` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
パーツをタグとして使用する際に必要なテーブル。
特に覚える必要は無い。