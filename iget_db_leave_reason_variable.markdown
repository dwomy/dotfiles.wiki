## leave_reason_variable
退会理由詳細

```
CREATE TABLE `leave_reason_variable` (
 `member_id` int(10) unsigned NOT NULL DEFAULT '0',
 `slow_play` tinyint(1) NOT NULL DEFAULT '0' COMMENT '再生が遅い',
 `slow_download` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'ダウンロードが遅い',
 `few_contents` tinyint(1) NOT NULL DEFAULT '0' COMMENT '動画が少ない',
 `bore_contents` tinyint(1) NOT NULL DEFAULT '0' COMMENT '動画がつまらない',
 `bad_quality` tinyint(1) NOT NULL DEFAULT '0' COMMENT '画質、音声が悪い',
 `high_price` tinyint(1) NOT NULL DEFAULT '0' COMMENT '高い',
 `many_mail` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'メルマガが多い',
 `bad_site` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'サイトが見づらい',
 `bad_staff` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'スタッフが悪い',
 `reason_statement` longtext COMMENT '上記以外の理由',
 `spare_1_int` int(11) NOT NULL DEFAULT '0',
 `spare_2_int` int(11) NOT NULL DEFAULT '0',
 `spare_1_str` varchar(255) NOT NULL DEFAULT '0',
 `spare_2_str` bigint(20) NOT NULL DEFAULT '0',
 `spare_1_clob` longtext,
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`member_id`),
 KEY `created_at_idx` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

退会した際の理由が入るテーブル。
テーブルの設計がそもそもおかしいが、そのまま使用している。