## profile
プロフィール入力フォーム

```
CREATE TABLE `profile` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `name` varchar(255) NOT NULL COMMENT 'プロパティ名(ASCII)',
 `caption` text NOT NULL COMMENT '表示名',
 `form_type` varchar(32) DEFAULT NULL COMMENT 'フォームの種類',
 `value_type` varchar(32) NOT NULL COMMENT '値の種類',
 `is_required` tinyint(1) NOT NULL DEFAULT '0' COMMENT '必須',
 `is_unique` tinyint(1) NOT NULL DEFAULT '0' COMMENT '一意',
 `value_regexp` text COMMENT '正規表現',
 `value_min` varchar(32) DEFAULT NULL COMMENT '最小値',
 `value_max` varchar(32) DEFAULT NULL COMMENT '最大値',
 `is_display_regist` tinyint(1) NOT NULL DEFAULT '0' COMMENT '登録時に表示',
 `is_display_config` tinyint(1) NOT NULL DEFAULT '0' COMMENT '編集時に表示',
 `is_edit_config` tinyint(1) NOT NULL DEFAULT '1' COMMENT '編集時に変更',
 `sort_order` int(11) NOT NULL DEFAULT '9999' COMMENT '表示順',
 `description` text COMMENT '説明',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 UNIQUE KEY `name_index_idx` (`name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

フォーム内に表示する要素が入っているテーブル。
見た通り。