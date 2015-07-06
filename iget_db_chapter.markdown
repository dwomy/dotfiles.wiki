## chapter
チャプター

```
CREATE TABLE `chapter` (
  `content_id` int(10) unsigned DEFAULT NULL,
  `chapter_num` int(10) unsigned DEFAULT NULL COMMENT 'チャプター番号',
  `title` varchar(255) DEFAULT NULL COMMENT 'チャプタータイトル',
  `play_time` varchar(255) DEFAULT NULL COMMENT 'チャプター再生時間'
) ENGINE=MyISAM DEFAULT CHARSET=utf8
```
ref_chapter_contentでは20個までしかチャプターを登録できなかったので、新しく作りなおしたテーブル
content_idはcontentテーブルのid
その他はコメントにある通り
エンジンは「MyISAM」が使用されている。

登録、更新は管理画面のまとめてDLの詳細「チャプター登録」から行い、チャプター登録数の調整はChapterFormの定数を変更することで行っている。
フロントエンドでは、まとめてDVDでのチャプター再生に使用されている。
