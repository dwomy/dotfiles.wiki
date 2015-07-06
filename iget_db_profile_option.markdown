## profile_option
プロフィール入力フォームの選択部分

```
CREATE TABLE `profile_option` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `profile_id` int(11) NOT NULL COMMENT 'Profile id',
 `value` text COMMENT '選択項目',
 `sort_order` int(11) NOT NULL DEFAULT '9999' COMMENT '表示順',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `profile_id_index_idx` (`profile_id`),
 CONSTRAINT `profile_option_profile_id_profile_id` FOREIGN KEY (`profile_id`) REFERENCES `profile` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
対応するprofile_idの選択項目と表示順が入っているテーブル。