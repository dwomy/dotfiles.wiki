## comic_dojin_sample
同人コミックのサンプル

```
CREATE TABLE `comic_dojin_sample` (
  `content_id` int(11) NOT NULL,
  `sequence` varchar(128) NOT NULL,
  `sample_file` varchar(128) NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` datetime NOT NULL
) ENGINE=MyISAM DEFAULT CHARSET=utf8
```
その名の通り同人コミックのサンプルデータが入っているテーブル

フロントエンドのcontentアクションで
```
$this->sample_pages = $sample_pages;
```
というようにテンプレートへ渡されているが使用されてすらいない

不必要であれば確認後削除するべきテーブル。
