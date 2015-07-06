## point_rate
ポイント抽選結果テーブル

```
CREATE TABLE `point_rate` (
 `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `rank` int(11) NOT NULL DEFAULT '0' COMMENT '等',
 `out_of_cnt` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'ハズレフラグ',
 `add_point` int(11) NOT NULL DEFAULT '0' COMMENT '付与ポイント数',
 `elect_count` int(11) NOT NULL DEFAULT '0' COMMENT '当選人数',
 `today_hit_count` int(11) NOT NULL DEFAULT '0' COMMENT '本日当選人数',
 `image_name` varchar(255) DEFAULT NULL COMMENT '画像ファイル名',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 UNIQUE KEY `unq_rank_idx` (`rank`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

等級、ポイント数、当選人数等が入っている。