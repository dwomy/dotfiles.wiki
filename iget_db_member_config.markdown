## member_config
会員情報

```
CREATE TABLE `member_config` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `name` varchar(255) NOT NULL DEFAULT '' COMMENT 'プロパティ名(ASCII)',
 `value` text COMMENT 'プロパティの値',
 `member_id` int(11) NOT NULL COMMENT 'Member id',
 PRIMARY KEY (`id`),
 UNIQUE KEY `name_and_member_id_index_idx` (`name`,`member_id`),
 KEY `name_index_idx` (`name`),
 KEY `member_id_idx` (`member_id`),
 KEY `value_idx` (`value`(10)),
 CONSTRAINT `member_config_member_id_member_id` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
マイページのトークン、メールアドレス等の情報が入っている。

会員テーブルのIDとひもづく