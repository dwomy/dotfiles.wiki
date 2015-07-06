## content_ixh_scene
コンテンツixhのシーン

```
CREATE TABLE `content_ixh_scene` (
 `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `content_ixh_id` int(10) unsigned NOT NULL,
 `sequence` int(10) unsigned NOT NULL,
 `scene_name` varchar(255) DEFAULT NULL,
 PRIMARY KEY (`id`),
 KEY `id_idx` (`id`),
 KEY `content_ixh_id_idx` (`content_ixh_id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```
content_ixhシーンに対応するシーン名、シーン順が入っているテーブル。
content_ixhとはcontent_ixh_idでリレーションする。
sequenceがシーン順。