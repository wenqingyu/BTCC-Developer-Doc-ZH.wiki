## BTCC FIX交易API

FIX(金融信息交换)协议是在全球范围内被业内人士广泛使用的标准专业交易协议.</br>
想要学习更多关于FIX协议的知识，请参考以下链接：

* <a href="http://www.fixtradingcommunity.org/pg/main/what-is-fix ">http://www.fixtradingcommunity.org/pg/main/what-is-fix</a></br>

想要了解FIX协议的详尽说明文档，请参考以下链接：

* <a href="http://www.fixtradingcommunity.org/FIXimate/FIXimate3.0/ ">http://www.fixtradingcommunity.org/FIXimate/FIXimate3.0/</a></br>
BTCC使用FIX 4.4协议。

FIX 协议每个消息都包括标准消息头和标准消息尾。在标准消息头和标准消息尾中间的是消息体。消息的类型在标准消息头中标签信息类型**35=**中

### 标准消息头

标签	 | 名称 | 数据类型 | 必选？ | 注释
---  | ----| ------  | ----- | ----
8	|BeginString	|String	|是	|'FIX.4.4'.
9	|BodyLength	|length	|是	|消息长度的字节数. 永远在整条消息的第二个字段(不加密).
35	|MsgType        |String	|是	|代表消息类型
34	|MsgSeqNum	|SeqNum	|是	|整型消息序列号.
49	|SenderCompID	|String	|是	|您的访问秘钥.
52	|SendingTime	|UTCTimestamp	|是	|消息发送时间, UTC时间(世界标准时间, 也称作 'GMT').
56	|TargetCompID	|String	|是	|'BTCC-PRO-EXCHANGE-SERVER'.

### 标准消息尾
标签	 | 名称 | 数据类型 | 必选？ | 注释
---  | ----| ------  | ----- | ----
10	|CheckSum	|String	|是	|三个字节的校验码

您须生成您的访问秘钥和秘密秘钥来使用FIX交易API，您可以登录到我们的官方网站生成相应的访问秘钥和秘密秘钥，并请妥善保管您的秘钥不被泄漏：

* https://exchange.btcc.com/account/apikeys

账户的验证方法（获取AccountInfo中FIX tag 1 的详细方法）

请参考 [github链接](https://github.com/wenqingyu/btcc-pro-exchange-fix-client/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

也可以参照我们交易API的验证方法，请参照此处（注意：获取Method的方法不同,Trade API method=getAccountInfo 改成method=getForwardsAccountInfo）：

* <a>https://www.btcc.com/apidocs/authentication-documentation</a>

交易api访问认证 简单来说，就是客户端将请求数据使用秘钥对加密以后生成字符串，并将此加密后的字符串传到服务器端，并由服务器端来验证客户端的正确性.

如果客户端验证失败，服务器端会返回401认证失败错误；否则，则会返回针对请求的响应类型消息.
## 登陆--Logon (A)
客户端需要发送一个'A'类型的登陆消息登陆到BTCC的FIX API服务器。 若登陆成功，服务器会返回一个'A'类型的确认消息；否则，若登录失败，服务器会返回一个登出消息。
Pro人民币客户端的配置文件需要包含以下项目:

```
[session]
BeginString=FIX.4.4
SocketConnectPort=9880
SocketConnectHost=pro-fix.btcc.com
SenderCompID=[ACCESS KEY]
TargetCompID=BTCC-PRO-EXCHANGE-SERVER
```

Pro美元客户端配置：

```
[session]
BeginString=FIX.4.4
SocketConnectPort=9880
SocketConnectHost=prousd-fix.btcc.com
SenderCompID=[ACCESS KEY]
TargetCompID=BTCC-PRO-EXCHANGE-SERVER
```


## 账户信息查询--AccountInfo Method

账户信息查询可以用来获取用户账户余额信息。 此方法非FIX标准API，是BTCC自定义的方法，请求格式须符合BTCC定义的格式。<br/>
###账户信息的推送（2016年5月23日增加功能）
客户端只需要在获取账户信息的请求中增加一个9263的字段，并设置9263=1，就可以接收到推送的账户信息了。用户发送请求后，如果账户信息有更新，我们将第一时间推送最新的账户信息给客户端。


## 账户信息查询请求--Account Info Request (U1000)

账户信息查询请求消息('U1000'类型)用来请求用户账户余额信息。

标签|名称	|数据类型|必选？|	注释
---|---|--------|-----|---
35	|MsgType	|String	|是|	'U1000'.
1|	Account	|String|	是|	经过秘钥加密后的字符串
8000	|AccReqID	|String	|是	|客户端请求的唯一标识ID.
9263|SubAccountInfoRequestType|Char|否|值是‘0’或‘1’（BTCC自定义字段，如果想要使用推送功能，请参照selfFIX44.xml修改您的xml文件）


### 账户信息查询请求消息样本

注意：FIX消息是由一串”标签=数值”的字段表示的，它们之间的分隔符是SOH(0x01). SOH是不可见的字符，在下面的所有样本示例中，我们使用'|'代替SOH来分隔不同字段.

客户端发来的账户信息查询请求消息样本:

```
8=FIX.4.4 | 9=149 | 35=U1000 | 34=2 | 49=<ACCESS KEY>| 52=20150917-02:23:49.088 | 56=BTCC-PRO-EXCHANGE-SERVER | 1=1414580974252000:Basic YmQ2NzI4OTctMTA0ZC00OTRlLWE0ZjItMjI5N2M0ZjdlMTMxOmMzOTYyMTBkNWMyNDk1MjE4YzFkZThlYjczOWQzMjVlNTgyNjMzZmE= | 8000=3b0e8c02-1401-4316-a290-6341af439ce9 | 10=018 |
```

依据上述说明，这条消息表示：

```
BeginString: FIX.4.4
BodyLength: 149
MsgType: AccountInfoRequest (U1000)
MsgSeqNum: 2
SenderCompID: ACCESS KEY
SendingTime: 20150917-02:23:49.088
TargetCompID: BTCC-PRO-EXCHANGE-SERVER
Account: 经过秘钥加密后的字符串
AccReqID: 3b0e8c02-1401-4316-a290-6341af439ce9
CheckSum: 018
```
	
## 账户信息查询响应--User Account Info Response (U2001)

成功收到用户发送的账户信息请求消息后，服务器会返回一个AccountInfoResponse ('U2001'类型)消息给客户端。

标签	|名称	|类型|	必选?|	注释
---|---|---|---|---
35	|MsgType|	String	|是	|'U2001'.
1   |	Account	|String	|Yes	|经过秘钥加密后的字符串.
8000|	AccReqID|String	|Yes	|和请求传过来的AccReqID一样
8002|	UserID|Int|Yes|用户 id .
8003|	SumOfDeposit|Double|Yes|充值总和
8004|	Cash|Double|Yes|现金
8005|	TotalProfit|Double|Yes|总盈亏
8006|	TotalSize|Double|Yes|总量
8007|	TotalInitMarginRequired	| Double|Yes|总共必须的初始保证金
8009|	TotalMaintenanceMarginRequired|Double|Yes|总共必须的维持保证金
8010|	UsableMargin|	Double|	Yes|	可用的保证金
8011|	RemainEquity|	Double|	Yes|	保留的仓位
9001|	ContractList|	NUMINGROUP|	Yes|	合约数量
55|	    Symbol|	String|	Yes|	标示 ，“XBTCNY”或“XBTUSD”
8012|	TotalSellSize|	Double|	No|	总卖量
8013|	TotalBuySize|	Double|	No|	总买量
8014|	OpenPosition|	Double|	Yes|	持仓数量
6|	    AvgPx|	Double|	Yes|	平均价格
8015|	Profit|	Double|	Yes|	收益
8016|	MarketValue|	Double|	Yes|	市场价
8017|	UnchargedFee|	Double|	Yes|	待收手续费
8018|	InitMarginRequired|	Double|	Yes|	需要的初始保证金
8019|	MaintenanceMarginRequired|	Double|	Yes|需要的维持保证金
8020|	InitMarginFactor|	Double|	Yes|	初始保证金比例
8021|	MaintenanceMarginFactor|	Double|	Yes|维持保证金比例

## 账户信息查询响应消息样本

服务器返回的账户信息查询响应消息样本:

```
8=FIX.4.4 | 9=421 | 35=U2001 | 34=2 | 49=BTCC-PRO-EXCHANGE-SERVER | 52=20150917-02:23:52.330 | 56=<ACCESS KEY> | 8000=3b0e8c02-1401-4316-a290-6341af439ce9 | 8002=93 | 8003=0 | 8004=99889.2 | 8005=112.7 | 8006=17 | 8007=1278.4 | 8009=421.12 | 8010=98722.75 | 8011=99580.03 | 9001=2 | 55=XBTCNY | 8012=0 | 8014=14 | 6=1495.95 | 8015=112.6 | 8016=21056 | 8017=0.75 | 8018=0 | 8019=0 | 8020=0.05 | 8021=0.02 | 55=XBTCNY| 8012=0 | 8014=0 | 6=0 | 8015=0 | 8016=0 | 8017=0 | 8018=0 | 8019=0 | 8020=0.05 | 8021=0.02 | 10=129 |
```
依据上述说明，这条消息表示：

```
BeginString: FIX.4.4
BodyLength: 421
MsgType: AccountInfoResponse (U2001)
MsgSeqNum: 2
SenderCompID: BTCC-PRO-EXCHANGE-SERVER
SendingTime: 20150917-02:23:52.330
TargetCompID: ACCESS KEY
AccReqID: 3b0e8c02-1401-4316-a290-6341af439ce9
UserID: 93
SumOfDeposit: 0
Cash: 99889.2
TotalProfit: 112.7
TotalSize: 17
TotalInitMarginRequired: 1278.4
TotalMaintenanceMarginRequired: 421.12
UsableMargin: 98722.75
RemainEquity: 99580.03
ContractList: 2
Symbol: XBTCNY
TotalSellSize: 0
OpenSize: 14
AvgPx: 1495.95
Profit: 112.6
MarketValue: 21056
UnchargedFee: 0.75
InitMarginRequired: 0
MaintenanceMarginRequired: 0
InitMarginFactor: 0.05
MaintenanceMarginFactor: 0.02
CheckSum: 129
```

# 买卖订单--NewOrderSingle Method

买卖订单方法是用来下单交易的。

## 买卖订单请求--New Order Single Request (D)

买卖订单请求('D'类型)消息可用来在市场下市价单或者限价单。 当订单状态改变时，服务器会实时推送相关订单状态给客户端。

标签	|名称	|类型	|必选?|	注释
---|---|---|---|---
35|	MsgType|	String|	是	|'D'.
1       | Account	|String	|是	|经过秘钥加密后的字符串.
11	|ClOrdID|	String|	是|	用户自定义的请求唯一标识ID.
38	|OrderQty|	Double|	是	|订单的数量.
40	|OrdType|	Char|	是|	订单类型: 1=市价单; 2=限价单.
44	|Price|	Double|	否|	单价，在市价单中非必选.
99	|StopPx	|Double	|否	|止损单价格
54	|Side	|Char	|是	|订单买卖类型: 1=买单; 2=卖单.
55	|Symbol|	String|	是|	“XBTCNY”或“XBTUSD”
59	|TimeInForce	|Char	|否	|订单有效时间. 0=当天有效, 1=取消之前都有效
60	|TransactTime|	UTCTimestamp|	是	|交易发生时间.


## ClOrdID (Tag 11)


**ClOrdID  (Tag 11) 每个客户端程序每个订单必须唯一，建议使用UUID生成，如果与他人重复会有安全问题！**

### 买卖订单请求消息样本

客户端发送的买卖订单请求消息样本:

```
FIX.4.4 | 9=206 | 35=D | 34=2 | 49=<ACCESS KEY> 52=20150917-03:48:21.714 | 56=BTCC-PRO-EXCHANGE-SERVER|1=1414580974252000:Basic YmQ2NzI4OTctMTA0ZC00OTRlLWE0ZjItMjI5N2M0ZjdlMTMxOmMzOTYyMTBkNWMyNDk1MjE4YzFkZThlYjczOWQzMjVlNTgyNjMzZmE=| 11=3ccbca4b-7ff5-499a-a020-86eb90a16cc9 | 38=2 | 40=2 | 44=1460 | 54=1 | 55=XBTCNY| 59=0 | 60=20150917-03:48:19.708 | 10=024 |
``` 
依据上述说明，这条消息表示：


```
BeginString: FIX.4.4
BodyLength: 206
MsgType: NewOrderSingle (D)
MsgSeqNum: 2
SenderCompID: ACCESS KEY
SendingTime: 20150917-03:48:21.714
TargetCompID: BTCC-PRO-EXCHANGE-SERVER
Account: 经过秘钥加密后的字符串.
ClOrdID: 3ccbca4b-7ff5-499a-a020-86eb90a16cc9
OrderQty: 2
OrdType: Limit Order (2)
Price: 1460
Side: Buy (1)
Symbol: XBTCNY
TransactTime: 20150917-03:48:19.708
TimeInForce: 0
CheckSum: 024
```
## 买卖订单响应--New Order Single Response (8)

成功收到用户发送的买卖订单后，服务器会返回一个ExecutionReport ('8'类型)消息给客户端。

具体格式如下：

标签|	名称|	类型	|必选?|	注释
---|---|---|---|---
35	|MsgType|	String|	是|	'8'.
6|	AvgPx|	Double|	否	|平均成交价.
11	|ClOrdID	|String|	否|	客户端请求里的用户自定义唯一请求标识ID
14	|CumQty|	Double|	是|	已成交总量.
17	|ExecID	|String|	是|	请求执行消息唯一ID.
31	|LastPx	|Double|	是|	本次成交价.
32  |LastQty|Doulbe  | 是 |    本次成交数量.
37	|OrderID	|String|	是|	订单号.
39	|OrderStatus|	Char|	是	|订单状态: 0=未成交订单, 1=部分成交, 2=完全成交,3=完全成交后关仓, 4=取消, 6=取消中, 8=拒绝, A=下单中（市价单未成交和止损单）.
40	|OrdType|	Char	|否|	订单类型: 1=市价单; 2=限价单.
44	|Price	|Double	|否	|单价，在市价单中非必选.
54	|Side|	Char|	是	|订单买卖类型: 1=买单; 2=卖单.
55	|Symbol|	String|	是	|与请求中此参数相同.
150	|ExecType|	Char|	是	|执行报告类型:  0=新建订单, 4=取消, 5=修改成功，8=拒绝, F=交易, I=订单状态.
151	|LeavesQty	|Double|	是|	剩余未成交数量.


## 买卖订单响应消息样本

服务器返回的买卖订单响应消息样本:

```
8=FIX.4.4|9=174|35=8|34=2|49=BTCC-PRO-EXCHANGE-SERVER|52=20141021-06:09:53.322|56=<ACCESS KEY>|6=0|11=<YOUR UNIQUE ClOrdID>|14=0|17=273157|37=8150|38=0.5|39=0|40=2|44=3200.5|54=1|55=XBTCNY|150=0|151=0.5|10=090
```
依据上述说明，这条消息表示：

```
 BeginString: FIX.4.4
	BodyLength: 174
	MsgType: ExecutionReport (8)
	MsgSeqNum: 2
	SenderCompID: BTCC-PRO-EXCHANGE-SERVER
	SendingTime: 20141021-06:09:53.322
	TargetCompID: 与客户端请求中的SenderCompID相同
	AvgPx: 0
	ClOrdID: <YOUR UNIQUE ClOrdID>
	CumQty: 0
	ExecID: 273157
	OrderID: 8150
	OrderQty: 0.5
	OrdStatus: New (0)
	OrdType: Limit Order (2)
	Price: 3200.5
	Side: Buy (1)
	Symbol: XBTCNY
	ExecType: New (0)
	LeavesQty: 0.5
	CheckSum: 090
 ```

# 订单查询--OrderStatusRequest Method

订单查询方法返回用户指定订单的状态。

## 订单查询请求--Order Status Request (H)

订单查询方法可查询指定订单状态，订单查询请求消息具体格式如下：

标签	|名称|	类型	|必选?|	注释
---|---|---|---|---
35|	MsgType	|String	|是|	'H'.
1|	Account	|String|	是	|经过秘钥加密后的字符串.
11	|ClOrdID|String|	是	|用户自定义的请求唯一标识ID.
37|	OrderID	|String|	是	|订单号.
54	|Side	|Char|	否|	订单买卖类型: 1=买单; 2=卖单.
55	|Symbol|	String	|是	|“XBTCNY”或“XBTUSD”

## 订单查询请求消息样本

客户端发来的订单查询请求消息样本:

```
8=FIX.4.4|9=199|35=H|34=2|49=<ACCESS KEY>|52=20141021-08:18:24.661|56=BTCC-PRO-EXCHANGE-SERVER|1=1414580974252000:Basic YmQ2NzI4OTctMTA0ZC00OTRlLWE0ZjItMjI5N2M0ZjdlMTMxOmMzOTYyMTBkNWMyNDk1MjE4YzFkZThlYjczOWQzMjVlNTgyNjMzZmE= |11=<YOUR UNIQUE ClOrdID>|37=8116|54=1|55=XBTCNY|10=183 
```
依据上述说明，这条消息表示：

```
 BeginString: FIX.4.4
	BodyLength: 199
	MsgType: OrderStatusRequest (H)
	MsgSeqNum: 2
	SenderCompID: ACCESS KEY
	SendingTime: 20141021-08:18:24.661 
	TargetCompID: BTCC-PRO-EXCHANGE-SERVER
	Account: 1414580974252000:Basic      YmQ2NzI4OTctMTA0ZC00OTRlLWE0ZjItMjI5N2M0ZjdlMTMxOmMzOTYyMTBkNWMyNDk1MjE4YzFkZThlYjczOWQzMjVlNTgyNjMzZmE= 
	ClOrdID: <YOUR UNIQUE ClOrdID>
	OrderID: 8116
	Side: Buy (1)
	Symbol: XBTCNY
	CheckSum: 183
```
## 订单查询响应--Order Status Request Response (8)

成功收到用户发送的订单查询消息后，服务器会返回一个ExecutionReport ('8'类型)消息给客户端。 具体格式如下：

标签	|名称|	类型|	必选?|	注释
---|---|---|---|---
35|	MsgType	|String|	是	|'8'.
6	|AvgPx	|Double|	否|	平均成交价.
11|	ClOrdID	|String|	否|客户端请求里的用户自定义唯一请求标识ID.
14|	CumQty|Double|	是|	已成交总量.
17	|ExecID	|String|	是	|请求执行消息唯一ID.
37	|OrderID	|String	|是	|订单号.
39	|OrderStatus|	Char|	是	|订单状态: 订单状态: 0=未成交订单, 1=部分成交, 2=完全成交,3=完全成交后关仓, 4=取消, 6=取消中, 8=拒绝, A=下单中（市价单未成交和止损单）.
44	|Price|	Double|	是|	订单的下单价格.
54	|Side|	Char|	是|	订单买卖类型: 1=买单; 2=卖单.
55	|Symbol|	String|	是|	与请求中此参数相同.
150|	ExecType|	Char|	是|	执行报告类型: 0=新建订单, 4=取消, 5=修改成功，8=拒绝, F=交易, I=订单状态.
151|	LeavesQty|	Double|	是|	剩余未成交数量.

## 订单查询响应消息样本

服务器返回的订单查询响应消息样本:

```
8=FIX.4.4|9=168|35=8|34=2|49=BTCC-PRO-EXCHANGE-SERVER|52=20141021-08:18:25.022|56=<ACCESS KEY>|6=1001.2|11=<YOUR UNIQUE ClOrdID>|14=0.123|17=695855|37=8116|39=2|44=1000|54=2|55=XBTCNY|150=I|151=0|10=151 
```
依据上述说明，这条消息表示：

 ```
 BeginString: FIX.4.4 
	BodyLength: 168
	MsgType: ExecutionReport (8)
	MsgSeqNum: 2
	SenderCompID: BTCC-PRO-EXCHANGE-SERVER
	SendingTime: 20141021-08:18:25.022
	TargetCompID: ACCESS KEY
	AvgPx: 1001.2
	ClOrdID: <YOUR UNIQUE ClOrdID>
	CumQty: 0.123
	ExecID: 695855
	OrderID: 8116
	OrdStatus: Filled (2)
	Price: 1000
	Side: Sell (2)
	Symbol: XBTCNY
	ExecType: Order_Status (I)
	LeavesQty: 0
	CheckSum: 151
```
 
	

# 批量订单查询 (35=AF2) 

批量订单查询方法（35=AF2）是BTCC基于FIX协议批量订单查询（35=AF）的基础上的改进方法。用户可以根据"委托时间"或者"状态"来筛选想要查询的订单状态。该方法可用来获取最多1000条订单细节。
如果用户不设查询时间（9010，9011），默认根据用户下单时间返回给用户24小时之内委托订单的状态。

## 批量订单查询请求  (35=AF2) 

发送请求的具体格式如下：

标签|	名称	|类型|	必选?	|注释
---|---|---|---|---
35	|MsgType|	String	|是	|'AF2'.
1|	Account	|String|	是|	经过秘钥加密后的字符串.
54	|Side|	Char|	否|	订单买卖类型: 1=买单; 2=卖单（注意：我们目前不能根据买卖方向查询订单）.
55	|Symbol	|String|	是|XBTCNY 或 XBTUSD
584	|MassStatusReqID	|String|	是|	查询请求唯一标识ID.
9010     |StartTime|UTCTimestamp|否	|开始时间
9011    |EndTime|UTCTimestamp|否|结束时间
9020    |GroupNums|int|是|查询数据的组数。
39|OrdStatus|Char|是|想要查询订单的状态：0=挂单；1=部分成交；2=完全成交；3=完全成交后平仓；4=取消；5=修改成功；6=准备取消；8=拒绝；A=市价挂单；S=系统强平；G=系统取消；


##### 请求消息样本:

举例：


如果我想请求所有的成交信息需要请求39=1，39=2，39=3和39=S。


这时我需要发送的请求消息样本如下：


```
8=FIX.4.4|9=338|35=AF2|34=2|49=<您的访问秘钥>|52=20160105-09:15:35.308 |56=BTCC-PRO-EXCHANGE-SERVER |1=<经过秘钥加密后的字符串>|54=2|55=XBTCNY|584=reqIDJ7|9010=20151228-16:00:00.000 |9011=20160105-09:15:19.280|9020=4|39=1|39=2|39=3|39=S|10=253


```
	
## 批量订单查询响应

成功收到用户发送查询请求后，服务器会返回查询的订单细节（150=I）

标签|	名称	|类型|	必选?|	注释
---|---|---|---|---
35	|MsgType	|String|	是|	'8'.
6   |AvgPx|	Price|	否	|平均成交价.
14	|CumQty|	Qty	|是	|已成交总量.
17|	ExecID|	String|	是	|请求执行消息唯一ID.
37	|OrderID|	String|	是|	订单号.
39	|OrderStatus|	Char|	是	|订单状态:0=未成交订单, 1=部分成交, 2=完全成交,3=完全成交后关仓, 4=取消, 6=取消中, 8=拒绝, A=下单中（市价单未成交和止损单）.
44	|Price|	Price	|是|	订单的下单价格.
54	|Side	|Char|	是	|订单买卖类型: 1=买单; 2=卖单.
55	|Symbol	|String|	是	| 与请求中此参数相同.
150|	ExecType|	Char|	是|	执行报告类型:I=订单状态.
151	|LeavesQty|	Qty|	是|	剩余未成交数量.
584|	MassStatusReqID	|String|	否|	客户端批量查询请求唯一标识ID，与客户端请求中相同
911	|TotNumReports	|int|	否|	返回的报告总量.
912|	LastRptRequested|	Boolean|	否|	标识是否是当前返回中最后一条报告: N=否, Y=是.


## 响应消息样本

服务器返回的响应消息样本:

```
8=FIX.4.4|9=157|35=8|34=2|49=BTCC-PRO-EXCHANGE-SERVER|52=20141021-08:51:50.027|56=<ACCESS KEY>|6=0|14=0|17=796854|37=8149|39=0|44=1000|54=2|55=XBTCNY|150=I|151=2.1|584=8092|911=5|912=N|10=076
```

依据上述说明，这条消息表示：

```
    BeginString: FIX.4.4 
	BodyLength: 157
	MsgType: ExecutionReport (8)
	MsgSeqNum: 2
	SenderCompID: BTCC-PRO-EXCHANGE-SERVER
	SendingTime: 20141021-08:51:50.027
	TargetCompID: ACCESS KEY
	AvgPx: 0
	CumQty: 0
	ExecID: 796854
	OrderID: 8149
	OrdStatus: New (0)
	Price: 1000
	Side: Sell (2)
	Symbol: XBTCNY
	ExecType: Order_Status (I)
	LeavesQty: 2.1
	MassStatusReqID: 8092
	TotNumReports: 5
	LastRptRequested: False (N)
	CheckSum: 076
	
 ```

# 修改订单 -- OrderCancelReplaceRequest

修改订单请求是用来修改未成交订单的参数的。BTCC 专业交易平台只支持修改未成交订单的数量和价格。


标签 | 名称 | 类型 | 必选？ | 注释
--- | ---------  | --------- | -------- | -------
35	|MsgType	|String	|是	|'G'.
1	|Account	|String	|是	|经过秘钥加密后的字符串.
11	|ClOrdID	|String	|是	|用户自定义的请求唯一标识ID.
38	|OrderQty	|Qty	|是	|修改后的数量
40	|OrdType	|char	|否	|订单类型: 1=市价单（不能被修改）, 2=限价单,3=止损单.
44	|Price	|Price	|否	|限价单价格 
99	|StopPx	|Price	|否	|止损价格
37	|OrderID	|String	|是	|需要修改的订单号
54	|Side	|char	|否|	买卖类型: 1=买; 2=卖.不能被修改
59	|TimeInForce	|char	|否	|不能被修改
60	|TransactTime|	UTCTimestamp	|否|	交易发生时间


## 修改订单请求消息样本

```
8=FIX.4.4|9=306|35=G|34=2|49=<ACCESS KEY>|52=20160323-09:36:24.520|56=BTCC-PRO-EXCHANGE-SERVER|1=1458725777536000:Basic YWI2ODlkM2ItYWNDI4NDjkyMTExMTFiNjA4OGZlMDM4ZGI=|11=<YOUR UNIQUE ClOrdID>|37=d71f75b633834cca874d3e379609f5c5|38=1|44=2998|55=XBTCNY|10=092

```
## 修改订单响应格式

标签|	名称|	类型	|必选?|	注释
---|---|---|---|---
35	|MsgType|	String|	是|	'8'.
6|	AvgPx|	Double|	否	|平均成交价.
11	|ClOrdID	|String|	否|	客户端请求里的用户自定义唯一请求标识ID
14	|CumQty|	Double|	是|	已成交总量.
17	|ExecID	|String|	是|	请求执行消息唯一ID.
31	|LastPx	|Double|	是|	本次成交价.
32  |LastQty|Doulbe  | 是 |    本次成交数量.
37	|OrderID	|String|	是|	订单号.
39	|OrderStatus|	Char|	是	|订单状态:0=未成交订单, 1=部分成交, 2=完全成交,3=完全成交后关仓, 4=取消, 6=取消中, 8=拒绝, A=下单中（市价单未成交和止损单）.
40	|OrdType|	Char	|否|	订单类型: 1=市价单; 2=限价单.
44	|Price	|Double	|否	|单价，在市价单中非必选.
54	|Side|	Char|	是	|订单买卖类型: 1=买单; 2=卖单.
55	|Symbol|	String|	是	|与请求中此参数相同.
150	|ExecType|	Char|	是	|执行报告类型:  0=新建订单, 4=取消, 8=拒绝,5=修改成功 F=交易, I=订单状态.
151	|LeavesQty	|Double|	是|	剩余未成交数量.
## 修改订单响应样本

```
8=FIX.4.4|9=282|35=8|34=2|49=BTCC-PRO-EXCHANGE-SERVER|52=20160323-09:36:25.090
|56=<ACCESS KEY>|6=0|11=<YOUR UNIQUE ClOrdID>|14=0|17=5ebd0f3d-997b-4f67-842b-f94b2e88e986|32=0|37=d71f75b633834cca874d3e379609f5c5|39=0|40=2|44=2998|54=2|55=XBTCNY|59=0|60=20160323-09:35:40.679|150=5|151=1|10=074


```


# 取消订单--OrderCancelRequest Method

取消订单请求可用来取消一个未成交或部分成交订单.

## 取消订单请求--Order Cancel Request (F)

取消订单具体格式如下:

标签	|名称	|类型|	必选?|	注释
---|---|---|---|---
35|	MsgType	|String	|是|	'F'.
1       |Account|	String|	是|	经过秘钥加密后的字符串.
11	|ClOrdID|	String|	是	|用户自定义的请求唯一标识ID.
37	|OrderID	|String|	是|	订单号.
41	|OrigClOrdID|	String|	否|	前一个用户自定义的请求唯一标识ID.
54	|Side|	Char|	否|	订单买卖类型: 1=买单; 2=卖单.
55	|Symbol|	String|	是	|标示"XBTCNY" 或“XBTUSD”
60	|TransactTime|	UTCTimestamp	|是	|交易发生时间.


## 取消订单请求消息样本

客户端发来的取消订单请求消息样本:

```
8=FIX.4.4|9=235|35=F|34=2|49=<ACCESS KEY>|52=20141021-09:22:47.023|56=BTCC-PRO-EXCHANGE-SERVER|1=1414580974252000:Basic YmQ2NzI4OTctMTA0ZC00OTRlLWE0ZjItMjI5N2M0ZjdlMTMxOmMzOTYyMTBkNWMyNDk1MjE4YzFkZThlYjczOWQzMjVlNTgyNjMzZmE= |11=<YOUR UNIQUE ClOrdID>|37=8146|41=1231234|54=1|55=XBTCNY|60=20141021-09:22:47.022|10=117

```

依据上述说明，这条消息表示：

```
 BeginString: FIX.4.4
	BodyLength: 235
	MsgType: OrderCancelRequest (F)
	MsgSeqNum: 2
	SenderCompID: ACCESS KEY
	SendingTime: 20141021-09:22:47.023 
	TargetCompID: BTCC-PRO-EXCHANGE-SERVER
	Account: 1414580974252000:Basic YmQ2NzI4OTctMTA0ZC00OTRlLWE0ZjItMjI5N2M0ZjdlMTMxOmMzOTYyMTBkNWMyNDk1MjE4YzFkZThlYjczOWQzMjVlNTgyNjMzZmE= 
	ClOrdID: <YOUR UNIQUE ClOrdID>
	OrderID: 8146
	OrigClOrdID: 1231234
	Side: Buy (1)
	Symbol: XBTCNY
	TransactTime: 20141021-09:22:47.022
	CheckSum: 117
```
## 取消订单响应--Order Cancel Request Response (8)

成功收到用户发送的取消订单消息后，服务器会返回一个ExecutionReport ('8'类型)消息给客户端。

具体格式如下:

标签	|名称|	类型	|必选?|	注释
---|---|---|---|---
35      |MsgType	|String |是      |'8'.
6	|AvgPx	|Price|	否|	平均成交价.
11	|ClOrdID|	String|	否|	用户自定义的请求唯一标识ID，与客户端请求中相同.
14|	CumQty|	Qty	|是|	已成交数量.
17|	ExecID	|String|	是	|请求执行消息唯一ID.
37	|OrderID	|String|	是	|订单号.
39	|OrderStatus	|Char	|是|	订单状态: 0=未成交订单, 1=部分成交, 2=完全成交,3=完全成交后关仓, 4=取消, 6=取消中, 8=拒绝, A=下单中（市价单未成交和止损单）.
54	|Side|	Char|	是|	订单买卖类型: 1=买单; 2=卖单.
55|	Symbol|	String|	是	| 与请求中此参数相同.
150	|ExecType|	Char|	是|	执行报告类型:  0=新建订单, 4=取消, 5=修改成功,8=拒绝, F=交易, I=订单状态.
151	|LeavesQty|	Qty	|是|	剩余未成交数量.

## 取消订单响应消息样本

服务器返回的取消订单响应消息样本:

```
8=FIX.4.4|9=178|35=8|34=2|49=BTCC-PRO-EXCHANGE-SERVER|52=20141021-09:22:47.768|56=<ACCESS KEY>|6=1001.1|11=<YOUR UNIQUE ClOrdID>|14=1.1|17=114887|37=8146|39=4|54=2|55=XBTCNY|150=4|151=1|10=215 
依据上述说明，这条消息表示：

 BeginString: FIX.4.4 
	BodyLength: 178
	MsgType: ExecutionReport (8)
	MsgSeqNum: 2
	SenderCompID: BTCC-FORWARD-FIX-SERVER
	SendingTime: 20141021-09:22:47.768
	TargetCompID: ACCESS KEY
	AvgPx: 1001.1
	ClOrdID: <YOUR UNIQUE ClOrdID>
	CumQty: 1.1
	ExecID: 114887
	OrderID: 8146
	OrdStatus: Canceled (4)
	Side: Sell (2)
	Symbol: XBTCNY
	ExecType: Canceled (4)
	LeavesQty: 1
	CheckSum: 215
 ```

## 执行报告拒绝--Execution Report Request Reject (8)

当客户端发送了非法的执行报告请求给服务器时，比如当下单时账户余额不足，服务器会返回执行报告拒绝('8'类型)消息。 具体格式如下:

标签	|名称	|类型|	必选?|	注释
---|---|---|---|---
35|	MsgType	|String|	是|	'8'.
6	|AvgPx	|Double|	否|	平均成交价.
11|	ClOrdID	|String|	否|	用户自定义的请求唯一标识ID.
14|	CumQty|	Double	|是	|已成交数量.
17	|ExecID	|String|	是|	请求执行消息唯一ID.
37	|OrderID	|String	|是	|订单号.
39	|OrderStatus|	Char|	是|	请求状态: 8=请求拒绝.
40	|OrdType|	Char|	否	|订单类型: 1=市价单; 2=限价单.
44	|Price|	Double|	否	|单价，在市价单中非必选.
54	|Side|	Char|	是|	订单买卖类型: 1=买单; 2=卖单.
55	|Symbol|	String|	是|	 与请求中此参数相同.
58	|Text|	String|	否|	服务器拒绝原因.
103|	OrdRejReason|	Int|	否|	拒绝原因. 1=非法市场, 13=非法数量, 15=未知的账户, 99=其他，参照Text值.
150|	ExecType|	Char|	是	|执行报告类型: 0=新建订单, 4=取消,5=修改成功, 8=拒绝, F=交易, I=订单状态.
151|	LeavesQty	|Double	|是	|剩余未成交数里.


## 执行报告拒绝消息样本

服务器返回的执行报告拒绝消息样本:

```
8=FIX.4.4|9=204|35=8|34=2|49=BTCC-PRO-EXCHANGE-SERVER|52=20141022-05:42:18.082|56=<ACCESS KEY>|6=0|11=<YOUR UNIQUE ClOrdID>|14=0|17=711639|37=0|39=8|40=2|44=0|54=1|55=XBTCNY|58=Insufficient balance|103=99|150=8|151=111112.1|10=160 
```

依据上述说明，这条消息表示：

```
    BeginString: FIX.4.4
	BodyLength: 204
	MsgType: ExecutionReport (8)
	MsgSeqNum: 2
	SenderCompID: BTCC-PRO-EXCHANGE-SERVER
	SendingTime: 20141022-05:42:18.082
	TargetCompID: <ACCESS KEY>
	AvgPx: 0
	ClOrdID: <YOUR UNIQUE ClOrdID>
	CumQty: 0
	ExecID: 711639
	OrderID: 0
	OrdStatus: Rejected (8)
	OrdType: Limit Order (2)
	Price: 0
	Side: Buy (1)
	Symbol: XBTCNY
	Text: Insufficient balance
	OrdRejReason: Other (99)
	ExecType: Rejected (8)
	LeavesQty: 111112.1
	CheckSum: 160

```

### 注意：
BTCC PRO FIX 用的是自定义的FIX 4.4 协议，在本示例代码中是[selfFIX44.xml](https://github.com/wenqingyu/btcc-pro-exchange-fix-client/blob/master/selfFIX44.xml)文件，最后一次更新在2016年5月18日，请用户参考代码中文件及时更新您的文件。

### [JAVA 版本示例代码 github链接](https://github.com/wenqingyu/btcc-pro-exchange-fix-client)


### [C# 版本示例代码 github链接](https://github.com/btccdev/btcc-pro-fix-client-csharp)