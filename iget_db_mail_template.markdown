## mail_template
メールテンプレート

```
CREATE TABLE `mail_template` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `caption` varchar(255) NOT NULL COMMENT '表示名',
 `description` longtext COMMENT '説明',
 `subject` varchar(255) NOT NULL COMMENT '件名',
 `body` longtext COMMENT '本文',
 PRIMARY KEY (`id`),
 KEY `caption_index_idx` (`caption`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

自動送信メールのテンプレート。
タグが使用されており、実際に配信される際には数値、文字列と置き換えられて送信される。