## サイト基本情報系テーブル
  cms_config
  site
  category

基本的に上記３つのテーブルが使用される

```
CREATE TABLE `cms_config` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `name` varchar(255) NOT NULL DEFAULT '' COMMENT 'プロパティ名(ASCII)',
 `value` text COMMENT 'プロパティの値',
 PRIMARY KEY (`id`),
 UNIQUE KEY `name_index_idx` (`name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;


CREATE TABLE `site` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `cms_config_id` int(11) DEFAULT NULL COMMENT 'CMS config id',
 `site_category_id` int(11) NOT NULL COMMENT 'Site category id',
 `caption` varchar(255) NOT NULL COMMENT '表示名',
 `description` varchar(255) DEFAULT NULL COMMENT '説明',
 `is_display_config` tinyint(1) NOT NULL DEFAULT '0' COMMENT '設定画面時表示フラグ',
 `is_display_tag` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'タグ画面時表示フラグ',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `caption_index_idx` (`caption`),
 KEY `cms_config_id_idx` (`cms_config_id`),
 KEY `site_category_id_idx` (`site_category_id`),
 CONSTRAINT `site_cms_config_id_cms_config_id` FOREIGN KEY (`cms_config_id`) REFERENCES `cms_config` (`id`) ON DELETE CASCADE,
 CONSTRAINT `site_site_category_id_category_id` FOREIGN KEY (`site_category_id`) REFERENCES `category` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;


CREATE TABLE `category` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `taxonomy` varchar(32) NOT NULL COMMENT '分類',
 `name` varchar(255) NOT NULL COMMENT '名前',
 `is_default` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'デフォルト',
 `sort_order` int(11) NOT NULL DEFAULT '0' COMMENT '表示順',
 PRIMARY KEY (`id`),
 KEY `taxonomy_index_idx` (`taxonomy`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

これらへの更新を行うのはバックエンドのsite_config
その中ではcategoryテーブルがSiteCategoryというエイリアスで使用されている（schema.ymlでextendしている）

サイト基本情報に追加したいと思った場合、cms_configとsiteへの登録、必要であればcategoryテーブルに種別の追加を行う
例

```
insert into site (cms_config_id, site_category_id, caption, is_display_config, is_display_tag, created_at, updated_at)
values(82, 36, 'カート内1ページ表示数', 1, 1, '20141126 00:00:00', '20141126 00:00:00');

insert into cms_config (name, value) values('cart_per_page', 20);
```

siteConfigフォームにバリデータを追加しないとフォームネームが存在しないと怒られるので追加は必須。