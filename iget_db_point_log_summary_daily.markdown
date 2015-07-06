## point_log_summary_daily
ポイントログ集計テーブル

```
CREATE TABLE `point_log_summary_daily` (
 `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
 `maker_id` int(11) unsigned NOT NULL DEFAULT '0',
 `content_id` int(11) unsigned NOT NULL DEFAULT '0',
 `date` date NOT NULL,
 `year` int(4) NOT NULL DEFAULT '0',
 `month` int(2) unsigned zerofill NOT NULL DEFAULT '00',
 `day` int(2) unsigned zerofill NOT NULL DEFAULT '00',
 `minus_normal_point` int(11) unsigned NOT NULL DEFAULT '0',
 `minus_free_point` int(11) unsigned NOT NULL DEFAULT '0',
 `download_count` int(11) unsigned NOT NULL DEFAULT '0',
 `created_at` datetime NOT NULL,
 `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
 PRIMARY KEY (`id`),
 UNIQUE KEY `content_id` (`content_id`,`date`),
 KEY `ym_index` (`year`,`month`),
 KEY `ym_maker_index` (`year`,`month`,`maker_id`),
 KEY `maker_content_index` (`maker_id`,`content_id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```
maker_id、content_idに対してどれだけポイントが使用されたか、どれだけダウンロードされたかを記録するテーブル。

何故かcreated_atは空で、dateカラムの他に、年月日別でカラムを持っている。