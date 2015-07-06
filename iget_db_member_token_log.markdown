## member_token_log

```
CREATE TABLE `member_token_log` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `token` varchar(255) NOT NULL COMMENT 'トークン',
 `mobile_uid` varchar(255) NOT NULL COMMENT '固体識別番号',
 `query` varchar(255) DEFAULT NULL COMMENT '付加情報',
 `member_id` int(11) DEFAULT NULL COMMENT 'Member id',
 `is_done` tinyint(1) NOT NULL DEFAULT '0' COMMENT '処理済フラグ',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 UNIQUE KEY `token_index_idx` (`token`),
 KEY `member_id_idx` (`member_id`),
 CONSTRAINT `member_token_log_member_id_member_id` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

会員トークンのログテーブルだと思われるが、現在は使用されていない様に見受けられる

不要なら消すべきテーブル。