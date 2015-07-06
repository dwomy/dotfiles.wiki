## magazine_mail
メールマガジン

```
CREATE TABLE `magazine_mail` (
 `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `unique_key` varchar(40) NOT NULL COMMENT '外部識別子',
 `schedule_subject` text NOT NULL COMMENT 'スケジュール名称',
 `subject` text NOT NULL COMMENT '件名',
 `subject_au` text NOT NULL,
 `body` longtext NOT NULL COMMENT '本文',
 `body_au` longtext NOT NULL,
 `mail_type` tinyint(1) NOT NULL DEFAULT '0' COMMENT '0:テキスト,1:デコメ',
 `cond` longtext COMMENT '絞り込み条件',
 `scheduled_at` datetime NOT NULL COMMENT '予約配信日時',
 `start_at` datetime DEFAULT NULL COMMENT '配信開始日時',
 `end_at` datetime DEFAULT NULL COMMENT '配信終了日時',
 `end_flg_isoftbank` tinyint(1) NOT NULL DEFAULT '0' COMMENT '配信終了フラグisoftbank用',
 `end_flg_etc` tinyint(1) NOT NULL DEFAULT '0' COMMENT '配信終了フラグisoftbank（以外）用',
 `delivery_total` int(11) NOT NULL DEFAULT '0' COMMENT '配信数',
 `real_delivery_total_isoftbank` int(11) NOT NULL DEFAULT '0' COMMENT '実配信数isoftbank用',
 `real_delivery_total_etc` int(11) NOT NULL DEFAULT '0' COMMENT '実配信数isoftbank以外用',
 `click_point` int(10) unsigned NOT NULL DEFAULT '0' COMMENT 'クリック時付与ポイント',
 `click_term` int(10) unsigned DEFAULT NULL COMMENT 'クリック時付与ポイントの有効期限',
 `click_page_id` int(11) DEFAULT NULL COMMENT 'クリック後に表示するページ',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 `confirm_flag_isoftbank` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'メール送信開始確認フラグisoftbank用',
 `confirm_flag_etc` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'メール送信開始確認フラグisoftbank以外用',
 PRIMARY KEY (`id`),
 UNIQUE KEY `unique_key_index_idx` (`unique_key`),
 KEY `click_page_id_idx` (`click_page_id`),
 CONSTRAINT `magazine_mail_click_page_id_page_id` FOREIGN KEY (`click_page_id`) REFERENCES `page` (`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

管理画面のメルマガ管理から追加され
weloxcms:sendmailmagazine
weloxcms:sendmailmagazineisoftbank
で会員への送信が開始される。