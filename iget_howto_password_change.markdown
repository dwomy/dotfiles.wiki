select sha1("sf_guard_userテーブルのsaltと変更したいパスワードの文字列結合");  
select結果をsf_guard_userの該当レコードのpasswordに入れる。


update table sf_guard_user set password = "f14e270661b881a2090d14d0a6cf9e545a1b607e" where id = 4;