## point_order_log
課金ログ

```
CREATE TABLE `point_order_log` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `member_id` int(11) NOT NULL COMMENT 'Member id',
 `type` int(11) NOT NULL COMMENT '区分',
 `order_id` varchar(64) NOT NULL COMMENT 'Order id',
 `price` int(11) DEFAULT NULL COMMENT '価格',
 `point` int(11) DEFAULT NULL COMMENT 'ポイント',
 `rate_id` int(11) DEFAULT NULL COMMENT 'Point account rate id',
 `tel_no` varchar(64) NOT NULL COMMENT '電話番号',
 `transfer_flg` tinyint(1) NOT NULL DEFAULT '0',
 `is_done` tinyint(1) NOT NULL DEFAULT '0' COMMENT '決済完了フラグ',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `type_order_id_index_idx` (`type`,`order_id`),
 KEY `member_id_idx` (`member_id`),
 KEY `rate_id_idx` (`rate_id`),
 CONSTRAINT `point_order_log_member_id_member_id` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`) ON DELETE CASCADE,
 CONSTRAINT `point_order_log_rate_id_point_account_rate_id` FOREIGN KEY (`rate_id`) REFERENCES `point_account_rate` (`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

どの会員がどんな理由でいくら課金して何ポイントを取得したかが記録される。
typeの値はPointOrderLog.class.phpに載っている。