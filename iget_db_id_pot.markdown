## id_pot
ログインID保持テーブル

```
CREATE TABLE `id_pot` (
 `id` bigint(20) unsigned NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```
会員登録時等に
lib/vendor/welox/Util/wxIncrementId.php
内のincreaseメソッドを呼び出して最後にインサートされたログインIDを取得し
それを使って会員登録する。

それだけのテーブル。