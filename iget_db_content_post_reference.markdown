## content_post_reference
コンテンツレビューリファレンス

```
CREATE TABLE `content_post_reference` (
 `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `review_id` int(11) NOT NULL,
 `content_id` int(11) NOT NULL,
 `reviewer_id` int(11) NOT NULL,
 `answer` tinyint(1) NOT NULL DEFAULT '0',
 `alip` tinyint(1) NOT NULL DEFAULT '0',
 `mobile_uid` varchar(255) DEFAULT NULL,
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `id_idx` (`id`),
 KEY `content_id_idx` (`content_id`),
 KEY `review_id_idx` (`review_id`),
 KEY `reviewer_id_idx` (`reviewer_id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```

フロントエンドのcontentアクション内executeCommentで直接テーブルに登録する処理が書いてある。
このレビューは参考になったかという問いに対する答えが入っているテーブル

テンプレートに出力されるタグ内に直接

```
$cnt = Doctrine::getTable('ContentPostReference')>getAlipCount(\$kobin>escape(\$content['id']), \$kobin>escape(\$value['id']) );
```
このように処理が書かれているが、これは
alip = 1のものを\$cnt['cnt']に
answer = 1のものを\$cnt['answer']に
入れることで

```
sprintf('%d人中、%d人が「はい」に投票', \$cnt['cnt'], \$cnt['answer'])
```
このようにレビューごとの参考度を取得している。