# 概要
決済およびレビューのランキング結果をクライアントに報告する。

## 月初作業
毎月1日に実施。報告対象は前月分のデータ。

＜報告内容＞
　1. 各種決済額合計
　2. 合計決済額上位50人（前月1日〜月末）
　3. 合計決済額上位50人（前月16日〜月末）
　4. レビューランキング上位50人（前月1日〜月末）
　5. レビューランキング上位50人（前月16日〜月末）


## 月中作業
毎月16日に実施。報告対象は当月分の前半分データ。

＜報告内容＞
　1. 合計決済額上位50人（当月1日〜15日）
　2. レビューランキング上位50人（当月1日〜15日）


# 自動化について
2014年04月分からデータ抽出の自動化を開始。
毎月1日、16日にnet@welox.jp宛に抽出データを送信する。
※ただし自動化されているのはスマホ版のみ。
※ガラケー版のデータは手動でSQL実行が必要。

## 詳細
自動化にあたり、以下のファイルを追加・変更。
改修時は当該ファイルを編集する事により対応可能。

### taskファイル
/lib/task/weloxcmsAutoSendTaskTask.class.php

### 各種決済額合計
/lib/model/doctrine/PointLogTable.class.php
　retrieveTotalSummary()
　retrieveBankSummary()
　retriveBankPrice()
　retriveCartSummary()

### 各種決済額上位50人
/lib/model/doctrine/PointOrderLogTable.class.php
　retriveHigherLankPayment()

### レビューランキング上位50人
/lib/model/doctrine/ContentPostTable.class.php
　retriveReviewRanking()

### ガラケー版データ抽出
　1. getmovie.jpのwebサーバにログイン
　2. webサーバからdbサーバへログイン
　3. dbサーバにて下記select文を実行

SELECT SUM(normal_plus) AS sum_normal_plus, subscribe_id FROM point_manage WHERE point_flg IN (4,7,8,9,10,11) AND change_date >= '2015-04-01 00:00:00' AND change_date <= '2015-04-15 23:59:59' GROUP BY member_id ORDER BY sum_normal_plus DESC LIMIT 55
