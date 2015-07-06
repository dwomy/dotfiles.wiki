## magazine_mail_member
用途不明なテーブル

```
CREATE TABLE `magazine_mail_member` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `member_id` int(11) NOT NULL COMMENT 'Member id',
 `bounced` int(11) NOT NULL DEFAULT '0' COMMENT 'エラーメール数',
 `rejected` int(11) NOT NULL DEFAULT '0' COMMENT '受信拒否数',
 `bounce_status4` int(11) NOT NULL DEFAULT '0' COMMENT '一時的エラーメール数',
 `bounce_status5` int(11) NOT NULL DEFAULT '0' COMMENT '恒久的エラーメール数',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 UNIQUE KEY `member_id_index_idx` (`member_id`),
 CONSTRAINT `magazine_mail_member_member_id_member_id` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
magazine_mailテーブルとの関係性を匂わせているが、レコードは何も入っていない。
現在は使用していないと思われる。