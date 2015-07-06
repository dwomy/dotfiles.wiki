## content_post
コンテンツレビュー

```
CREATE TABLE `content_post` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `content_id` int(10) unsigned NOT NULL COMMENT 'コンテンツID',
 `author_id` int(11) NOT NULL COMMENT '投稿者ID',
 `title` longtext COMMENT 'タイトル',
 `message` longtext COMMENT '本文',
 `post_date` datetime NOT NULL COMMENT '投稿日時',
 `rate` int(11) DEFAULT NULL COMMENT '点数',
 `review_flg` tinyint(4) DEFAULT '0' COMMENT 'レビューフラグ',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 `rate_actor` int(11) DEFAULT NULL COMMENT '女優レベル',
 `rate_situation` int(11) DEFAULT NULL COMMENT 'シチュエーション',
 `rate_content` int(11) DEFAULT NULL COMMENT 'プレイ内容',
 `rate_excitement` int(11) DEFAULT NULL COMMENT 'ヌケる度',
 PRIMARY KEY (`id`),
 KEY `content_id_index_idx` (`content_id`),
 KEY `author_id_idx` (`author_id`),
 KEY `contentId_authorId` (`content_id`,`author_id`),
 CONSTRAINT `content_post_author_id_member_id` FOREIGN KEY (`author_id`) REFERENCES `member` (`id`) ON DELETE CASCADE,
 CONSTRAINT `content_post_content_id_content_id` FOREIGN KEY (`content_id`) REFERENCES `content` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

ContentPostTable.class.phpでは
preWrite()でreview_flgを0で仮登録を行い
updateContentPostFlg()でreview_flgを更新している
更新については管理画面のコンテンツ管理内レビュー管理でのみ可能
review_flg=0でoff
review_flg=1でon
review_flg=2で非公開

その他はコメントの通り