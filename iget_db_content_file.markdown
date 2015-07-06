## content_file
コンテンツファイル

```
CREATE TABLE `content_file` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `content_id` int(10) unsigned NOT NULL COMMENT 'Content id',
 `format` varchar(128) NOT NULL COMMENT 'ファイルフォーマット',
 `name` varchar(128) NOT NULL COMMENT 'ファイル名',
 `sequence` varchar(128) NOT NULL COMMENT '連番',
 `size` int(11) NOT NULL COMMENT 'ファイルサイズ(Byte)',
 `type` varchar(32) DEFAULT NULL COMMENT 'ファイルタイプ',
 `link` text COMMENT 'ダウンロードURL',
 `is_sample` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'サンプルフラグ',
 `is_valid_iphone` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'iPhone対応フラグ',
 `is_valid_android` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'Android対応フラグ',
 `is_valid_etc` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'その他対応フラグ',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `content_id_idx` (`content_id`),
 KEY `contentId_sample_iphone` (`content_id`,`is_sample`,`is_valid_iphone`),
 CONSTRAINT `content_file_content_id_content_id` FOREIGN KEY (`content_id`) REFERENCES `content` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
contentテーブルとcontent_idで紐付いており、ファイルの情報を入れておくテーブル。

コンテンツのアップロード、更新が行われた時
管理画面のタイトル一覧から更新を行った時
コンテンツ一括更新タスクを実行した時(weloxcms:batchcontentfileupdate)
上記のタイミングで削除、登録がされる。

iPhone用とAndroid用でわけられている意味はよくわかっていない。