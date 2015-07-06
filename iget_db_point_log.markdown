## point_log
購入情報、ポイントのログ

```
CREATE TABLE `point_log` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `member_id` int(11) NOT NULL COMMENT 'Member id',
 `type` int(11) NOT NULL COMMENT '区分',
 `free_point` int(11) NOT NULL DEFAULT '0' COMMENT '無料ポイント',
 `normal_point` int(11) NOT NULL DEFAULT '0' COMMENT '有料ポイント',
 `minus_free_point` int(11) NOT NULL DEFAULT '0' COMMENT '無料ポイント',
 `minus_normal_point` int(11) NOT NULL DEFAULT '0' COMMENT '有料ポイント',
 `point` int(11) NOT NULL DEFAULT '0' COMMENT 'ポイント',
 `amount` int(11) NOT NULL DEFAULT '0' COMMENT '金額',
 `reason` varchar(255) DEFAULT NULL COMMENT '理由',
 `variable_id` int(11) DEFAULT NULL COMMENT '可変ID',
 `result_point` int(11) NOT NULL DEFAULT '0' COMMENT '成果分ポイント',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `type_variable_id_index_idx` (`type`,`variable_id`),
 KEY `member_id_idx` (`member_id`),
 KEY `type_member_id_variable_id` (`type`,`member_id`,`variable_id`),
 KEY `variable_id` (`variable_id`),
 CONSTRAINT `point_log_member_id_member_id` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
決済時の支払い価格、付与されたポイントのログ、コンテンツ購入をした際の使用ポイントが入っているテーブル。
管理画面からのポイント付与もこちらに登録される。

typeには区別が入るとあるが、この区別は
lib/model/doctrine/PointLog.class.phpに書いてある
1 = 会員登録
2 = 広告クリック
3 = 広告成果報酬
4 = 招待
5 = ポイント調整（無料）
6 = ポイント購入
7 = 掲示板投稿
8 = コンテンツ購入
9 = 換金申請
10 = ポイント調整(有料)
11 = 銀行振込　（これはクラスファイルには書いていない）
12 = ポイント付与ボタン
13 = メルマガクリック時付与ポイント
14 = ランクアップ広告
15 = コンテンツ購入(カート)