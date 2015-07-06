## image_tag
画像タグ

```
CREATE TABLE `image_tag` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `title` varchar(255) DEFAULT NULL COMMENT 'タイトル',
 `filename` varchar(255) NOT NULL COMMENT 'ファイル名',
 `size` int(11) NOT NULL COMMENT 'ファイルサイズ',
 `width` int(11) NOT NULL COMMENT '幅',
 `height` int(11) NOT NULL COMMENT '高さ',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
ページ編集の画像タグガイドで呼び出される。
コメントにある通り。