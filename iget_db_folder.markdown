## folder
フォルダー

```
CREATE TABLE `folder` (
 `folder_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `folder_name` varchar(255) DEFAULT 'メインフォルダ' COMMENT 'フォルダ名',
 `member_id` int(11) NOT NULL COMMENT 'メンバーID',
 `sort_order` int(2) unsigned DEFAULT '0',
 `default_folder` tinyint(1) NOT NULL DEFAULT '1',
 PRIMARY KEY (`folder_id`),
 KEY `member_id_idx` (`member_id`),
 KEY `folder_name_idx` (`folder_name`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```
マイページのフォルダーテーブル
これとref_folderが結びついている
こちらのfolderがフォルダーそのもので、ref_folderはその中身という認識