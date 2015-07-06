## member_profile

```
CREATE TABLE `member_profile` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `member_id` int(11) NOT NULL COMMENT 'Member id',
 `profile_id` int(11) NOT NULL COMMENT 'Profile id',
 `profile_option_id` int(11) DEFAULT NULL COMMENT 'Profile option id',
 `value` text COMMENT 'プロパティの値(文字列)',
 `tree_key` bigint(20) DEFAULT NULL,
 `lft` int(11) DEFAULT NULL,
 `rgt` int(11) DEFAULT NULL,
 `level` smallint(6) DEFAULT NULL,
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `lft_index_idx` (`lft`),
 KEY `member_id_idx` (`member_id`),
 KEY `profile_id_idx` (`profile_id`),
 KEY `profile_option_id_idx` (`profile_option_id`),
 CONSTRAINT `member_profile_member_id_member_id` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`) ON DELETE CASCADE,
 CONSTRAINT `member_profile_profile_id_profile_id` FOREIGN KEY (`profile_id`) REFERENCES `profile` (`id`) ON DELETE CASCADE,
 CONSTRAINT `member_profile_profile_option_id_profile_option_id` FOREIGN KEY (`profile_option_id`) REFERENCES `profile_option` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

会員プロフィールテーブルだと思われるが、現在は使用されていない様に見受けられる

不要なら消すべきテーブル。