## WEB/DBサーバ
### スペック/用途
|host|IP|CPU|MEM|DISK|
|:--:|:--:|:--:|:--:|:--:|
|lb1|115.30.2.44|Xeon E31265L V2 (2.50GHz)|4GB|160GB (SWRAID1)|
|lb2|115.30.2.45|Xeon X3460 (2.80GHz)|4GB|160GB (SWRAID1)|
|www11|172.16.13.11|Xeon X5690 (3.46GHz)*2|28GB|1TB (HWRAID5)|
|www12|172.16.13.12|Xeon X5690 (3.46GHz)*2|28GB|1TB (HWRAID5)|
|www13|172.16.13.13|Xeon X5690 (3.46GHz)*2|28GB|1TB (HWRAID5)|
|www14|172.16.13.14|Xeon X5690 (3.46GHz)*2|28GB|1TB (HWRAID5)|
|www15|172.16.13.15|Xeon E5-2667 (2.90GHz)*2|24GB|500GB(SATA 250GBx4 7.2krpm RAID10)|
|www16|172.16.13.2|Xeon E5620 @ (2.40GHz)*2|12GB|146GB (SAS 72G x 4 HWRAID10)|
|www17|172.16.13.23|Xeon E5-2609 0 @ (2.40GHz)*2|12GB|250GB (136GBx4 SAS 15KRPM x 4 RAID10)|
|dbm|172.16.13.22|Xeon E5-2690 0 @ (2.90GHz)*2|32GB|225GB (SAS 15krpm 140GBx4 HWRAID10)|
|sdb01|172.16.13.24|Xeon E5-2670 *2|32GB|SAS 300GB * 4 RAID10|
|sdb02|172.16.13.25|Xeon E5-2670 *2|32GB|SAS 300GB * 4 RAID10|
|new-sdb01|172.16.13.26|||
|new-sdb02|172.16.13.27|||
|new-sdb03|172.16.13.28|||
||172.16.13.100(SlaveDBへの仮想IP)|||
```
2017/06/19時点のDBサーバースペック

HOST		CPU													RAM											STORAGE
Master	"	" Xeon(R) CPU E5-2690 2.90GHz *2(8core 16thread)"	"32GB(4GB 1333 1600 DDR3 / UDIMM)*8"		225GB (SAS 15krpm 140GBx4 HW RAID10)
					
Slave1		"Xeon(R) CPU E5-2430L 2.00GHz *2(6core 12thread)"	"32GB(4GB 1333 DDR3 / UDIMM)*8"				272GB(SAS 15krpm 136GBx4 HW RAID10)
		
Slave2		"Xeon(R) CPU E5-2430L 2.00GHz *2(6core 12thread)"	"32GB(4GB 1333 DDR3 / UDIMM)*8"				272GB(SAS 15krpm 136GBx4 HW RAID10)
		

Slave3		"Xeon(R) CPU L5630  @ 2.13GHz	*2 (4core 16thread)"	"64GB(16GB 1066 1333 DDR3 / RDIMM)*4"	300GB
```

### 備考
*www11からwww12～www17に対して5分毎に自動でrsync実行。
*ログインに複数回失敗すると接続元がiptablesのルールにDROPで自動追加されるので別ルートで入って解除が必要
*プログラム本番反映の際はwww11に対してpulld後、www12～www17に対して手動でrsyncを実行。
*FW/router機能の溢れ(routerのiptablesに記録できるパケット数上限超過)への対応として、毎月1の10:55にルーター(LB)のiptablesを再起動するように設定。(2014/12/08)

### WEB/DBサーバーへの接続

webへの接続は ssh i.getmovie.jp -p 22221　でweb1
その他のwebへの接続は、portの最後を対応するサーバーの数字に変更してください (web3は　ssh i.getmovie.jp -p 22223)
mdbへの接続はwww1からssh db1を行い、sdbへはdb1でrootになった後　ssh db4 (sdb1) / ssh db5 (sdb2)


### ステージングサーバー

#### 接続
ステージングサーバーへはssh stgi.getmovie.jp で接続してください

2017/04/28時点のBasic認証情報
ID: side7
pass:opccd9gv

#### 構成

LB: 
web01
web02  // httpsはこちらに寄せてる
db

### サーバ変更履歴
2014/11/11
新DBサーバとしてsdb01,sdb02を追加(ビットアイルレンタルサーバ)
旧DBサーバはwww16,www17として再利用



## 　
## メールリレーサーバ
### スペック/用途
|host|IP|管理画面URL|
|:--:|:--:|:--:|
|r1i.getmovie.jp|115.30.2.28-32|http://r1i.getmovie.jp/mp/|
|r2i.getmovie.jp|182.236.102.162-166|http://r2i.getmovie.jp/mp/|
|r3i.getmovie.jp|115.30.19.238-242|http://r3i.getmovie.jp/mp/|

### 管理画面BASIC認証 (各サーバ共通)
ID : igetsender
PW : 4uJ7Ygn.

### 備考
*smtpサーバ接続先は"ri.getmovie.jp"を指定。
*DNSラウンドロビンによりr1i,r2iに順番で接続。
*r1i,r2iにて何らかの理由で送れなかった場合にはr3iに転送。
