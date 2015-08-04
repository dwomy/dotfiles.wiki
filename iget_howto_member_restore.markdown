## 退会取り消し
フロントエンドのmemberアクション内executeDeleteで

 - leave_dateを入れる
 - leave_reasonを入れる
 - is_activeを０に
 - member_configのmobile_address_preの物理削除
 - ダウンロード情報の削除(content_dlテーブルのレコード削除)

という処理が行われているので

```
insert into member_config (name, value, member_id) values("mobile_address_pre", "philadelphia76ers-iverson-no3@docomo.ne.jp", "741991");

update member set leave_reason = null, leave_date = null, is_active = 1 where id = 741991;
```

このようにする。
