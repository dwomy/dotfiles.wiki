## content
コンテンツ

```
CREATE TABLE `content` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(255) NOT NULL COMMENT 'タイトル名',
  `explanation1` text NOT NULL COMMENT '作品説明(1)',
  `explanation2` text NOT NULL COMMENT '作品説明(2)',
  `series_id` int(10) DEFAULT '0' COMMENT 'シリーズID',
  `issued_date` datetime DEFAULT NULL COMMENT '発売日',
  `maker_id` int(10) DEFAULT '0' COMMENT 'メーカーID',
  `play_time` varchar(64) DEFAULT NULL COMMENT '再生時間',
  `play_time_ixh` varchar(64) DEFAULT NULL,
  `base_file` varchar(255) NOT NULL,
  `xml_id` varchar(32) DEFAULT NULL COMMENT 'アプリ用javascript第一引数',
  `actor_name` varchar(255) DEFAULT NULL COMMENT '女優名',
  `actor_name_2` varchar(255) DEFAULT NULL COMMENT '女優名2',
  `actor_name_3` varchar(255) DEFAULT NULL COMMENT '女優名3',
  `actor_name_4` varchar(255) DEFAULT NULL COMMENT '女優名4',
  `actor_name_5` varchar(255) DEFAULT NULL COMMENT '女優名5',
  `genre_name` varchar(255) DEFAULT NULL COMMENT 'ジャンル名',
  `published_date` datetime DEFAULT NULL COMMENT '公開開始日',
  `expiration_date` datetime DEFAULT NULL COMMENT '公開終了日',
  `affiliate_price` int(10) unsigned DEFAULT NULL COMMENT '単価',
  `point` int(10) unsigned DEFAULT NULL COMMENT 'ポイント',
  `campaign_start_date` datetime DEFAULT NULL COMMENT 'キャンペーン開始日',
  `campaign_end_date` datetime DEFAULT NULL COMMENT 'キャンペーン終了日',
  `campaign_flg` tinyint(1) unsigned DEFAULT NULL COMMENT 'キャンペーンフラグ',
  `campaign_point` int(10) unsigned DEFAULT NULL COMMENT 'キャンぺーンポイント',
  `dvd_title` varchar(255) DEFAULT NULL,
  `summary_dl_flg` tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT 'まとめてDLフラグ',
  `substance` text COMMENT 'まとめてDL表示用の内容',
  `level` int(11) DEFAULT NULL COMMENT '公開レベル',
  `is_active` tinyint(1) NOT NULL DEFAULT '0' COMMENT '公開フラグ',
  `is_valid_iphone` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'iPhone対応フラグ',
  `is_valid_android` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'Android対応フラグ',
  `is_valid_etc` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'その他対応フラグ',
  `is_valid_pc` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'PC対応フラグ',
  `content_type` enum('anime','gay','comic','dojin','threed','amateur','game') DEFAULT NULL COMMENT '動画種類',
  `color_flg` tinyint(1) DEFAULT NULL,
  `del_flag` tinyint(1) NOT NULL DEFAULT '0' COMMENT '削除フラグ',
  `category_id` int(11) NOT NULL COMMENT 'カテゴリID',
  `tantosya` varchar(255) DEFAULT NULL,
  `acti_id` varchar(100) DEFAULT NULL COMMENT 'ActiBook ID',
  `acti_pw` varchar(100) DEFAULT NULL COMMENT 'ActiBook PW',
  `rank` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '売上順位',
  `rank_in_daily` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '日間売上順位',
  `rank_in_weekly` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '週間売上順位',
  `rank_in_monthly` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '月間売上順位',
  `rank_in_yearly` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '年間売上順位',
  `sales` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '販売数',
  `sales_in_daily` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '日間販売数',
  `sales_in_weekly` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '週間販売数',
  `sales_in_monthly` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '月間販売数',
  `sales_in_yearly` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '年間販売数',
  `rand` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '日間乱数',
  `rand_in_weekly` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '週間乱数',
  `rand_in_monthly` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '月間乱数',
  `review` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '評価順位',
  `created_at` datetime NOT NULL,
  `updated_at` datetime NOT NULL,
  `review_count` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '評価件数',
  `review_rank_in_daily` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '当日評価順位',
  `review_rank_in_weekly` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '週間評価順位',
  `review_rank_in_monthly` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '月間評価順位',
  `review_rank_in_yearly` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '年間評価順位',
  `top_tags` varchar(255) DEFAULT '',
  `hq_flg` tinyint(1) NOT NULL DEFAULT '0' COMMENT '超高画質動画フラグ',
  PRIMARY KEY (`id`),
  KEY `rank_index_idx` (`rank`),
  KEY `rank_in_weekly_index_idx` (`rank_in_weekly`),
  KEY `rank_in_monthly_index_idx` (`rank_in_monthly`),
  KEY `sales_index_idx` (`sales`),
  KEY `sales_in_weekly_index_idx` (`sales_in_weekly`),
  KEY `sales_in_monthly_index_idx` (`sales_in_monthly`),
  KEY `rand_index_idx` (`rand`),
  KEY `rand_in_weekly_index_idx` (`rand_in_weekly`),
  KEY `rand_in_monthly_index_idx` (`rand_in_monthly`),
  KEY `actor_id_idx` (`actor_name`),
  KEY `series_id_idx` (`series_id`),
  KEY `summary_dl_flg_idx` (`summary_dl_flg`),
  KEY `del_flag_idx` (`del_flag`),
  KEY `id_published_date_del_flag_rank_in_weekly_maker_id_content_type` (`id`,`published_date`,`del_flag`,`rank_in_weekly`,`maker_id`,`content_type`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
コンテンツのメインテーブル
基本的にはコメントにある通り

actor_nameはref_actor_contentとのリレーションとかぶるが、actor_nameの方が使われている。

campaign_pointとpointは、ポイントでソートするときにエイリアスを同じsort_pointとして使用し、Order Byしている。

acti_id,acti_pwはactibookのID,Passwordだが、今後getBookに変わる。
その際にはこのカラムを使用し続ける。

color_flgはコミックの場合、カラーか否かを入れている。
NULLはコミック以外