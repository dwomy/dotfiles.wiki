## point_account_late
決済種別

```
CREATE TABLE `point_account_rate` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `asp_type` int(11) NOT NULL DEFAULT '1' COMMENT '決済ASP',
 `name` varchar(255) DEFAULT NULL COMMENT '識別名',
 `price` int(11) NOT NULL COMMENT '価格',
 `point` int(11) NOT NULL COMMENT '総ポイント',
 `normal_point` int(11) NOT NULL COMMENT '有料ポイント',
 `free_point` int(11) NOT NULL COMMENT '無料ポイント',
 `sort_order` int(11) NOT NULL DEFAULT '9999' COMMENT '掲載順',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=56 DEFAULT CHARSET=utf8
```
決済時の種別、価格、付与ポイントが入っているテーブル。