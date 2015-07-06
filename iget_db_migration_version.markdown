## migration_version
マイグレーションバージョン

```
CREATE TABLE `migration_version` (
 `id` bigint(20) NOT NULL AUTO_INCREMENT,
 `version` int(11) DEFAULT NULL,
 PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
マイグレーションのバージョン情報を入れるテーブル。
現在は使用していないように見受けられる。