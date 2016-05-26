# BTCC 专业交易市场数据Restful API

市场数据Restful API是公开使用的, 无需进行身份验证.<br>
V2.0增加了XBTUSD市场。


## 市场上买卖订单数据

请求买卖订单默认提供市场上100条买单数据和100条卖单数据。可通过设置limit后的参数来获取指定数量的订单数据，通过symbol参数来指定要查询的符号。买单按照价格从高到低排序，卖单按照从低到高排序。


* <a>https://pro-data.btcc.com/data/pro/orderbook</a>  //返回PRO人民币市场100条买卖订单数据
* <a>https://pro-data.btcc.com/data/pro/orderbook?symbol=XBTUSD</a> //返回PRO美元市场100条买卖订单数据

* <a>https://pro-data.btcc.com/data/pro/orderbook?limit=5</a>  //返回5条XBTCNY买卖订单数据。
* <a>https://pro-data.btcc.com/data/pro/orderbook?limit=5&symbol=XBTUSD</a> //  返回5条XBTUSD买卖订单数据

### 返回结果格式

参数名 |类型|描述
--- | ---------  | ---------
asks|array|[0]要价 ，[1]数量
bids|array|[0]出价 ，[1]数量
date|UTCTimestamp|最新更新时间



### 返回示例
```
{
  "asks": [[3003,18],[3004,18],[3005,8],[3006,37]],
  "bids": [[3001,34],[3000,32],[2999,55],[2998,38]],
  "date": 1453947915451
}

```



## 最新行情数据

提供实时的最新行情,用symbol参数指定要查询的行情数据市场（XBTCNY、XBTUSD）。默认返回是Pro XBTCNY市场的最新行情。

* <a>https://pro-data.btcc.com/data/pro/ticker?symbol=XBTCNY</a> // 返回Pro XBTCNY的最新行情
* <a>https://pro-data.btcc.com/data/pro/ticker?symbol=XBTUSD</a> //返回Pro XBTUSD 的最新行情


### 最新行情数据返回格式

参数名 |类型|描述
--- | ---------  | ---------
BidPrice|Double|买价
AskPrice|Double|卖价
Open|Double|开盘价
High|Double|最高价
Low|Double|近24小时内最低价格|
Last|Double|最新成交价格
LastQuantity|Double|最新成交数量
PrevCls|Double|昨日收盘价
Timestamp|UTCTimestamp|时间戳
ExecutionLimitDown|Double|价格下限
ExecutionLimitUp|Double|价格上限

### 返回示例

```
{
  "ticker": 
  {
    "BidPrice": 3001,
    "AskPrice": 3003,
    "Open": 2625.6,
    "High": 3888,
    "Low": 2195,
    "Last": 3002,
    "LastQuantity": 1,
    "PrevCls": 2642,
    "Volume": 31140,
    "Timestamp": 1453894229326,
    "ExecutionLimitDown": 0,
    "ExecutionLimitUp": 5250.6
  }
}
```

##  交易历史
获取Pro Exchange历史交易记录。可以通过设置symbol参数来获取XBTCNY和XBTUSD来获取两个市场的历史交易记录。<br>具体参数如下

### 交易历史请求参数描述：

参数名 |默认值|描述
--- |  ---------|--
since|无|用来设置开始的id
limit|100|用来设置获取历史记录的数量，有效区间是【0，5000】
symbol|XBTCNY|用来指定查询的符号，有XBTCNY和XBTUSD两个值。
sincetype|id|用来设置since的筛选条件，可以设定时间和id。默认值是id。<br>举例：如果sincetype=id&since=10返回结果就是在id=10之后的100条历史交易记录。如果sincetype=time$since=1456757387599返回结果就是从1456757387599时间后的100条记录。

### 交易历史请求示例

##### XBTCNY
* <a>https://pro-data.btcc.com/data/pro/historydata</a> //默认返回最新XBTCNY的100条交易历史记录
* <a>https://pro-data.btcc.com/data/pro/historydata?limit=10</a>  //返回最新的XBTCNY的10条交易记录，默认按id筛选。
* <a>https://pro-data.btcc.com/data/pro/historydata?since=10</a> //从id=10之后返回100条XBTCNY的交易历史记录。
* <a>https://pro-data.btcc.com/data/pro/historydata?since=10&limit=10</a>//从id=10之后返回10条XBTCNY的交易历史记录。
* <a>https://pro-data.btcc.com/data/pro/historydata?since=1456757387645&limit=10&sincetype=time</a>//返回从1456757387645时间后的10条XBTCNY的交易记录

##### XBTUSD

* <a>https://pro-data.btcc.com/data/pro/historydata?symbol=XBTUSD</a> 默认返回最新XBTUSD的100条交易历史记录
* <a>https://pro-data.btcc.com/data/pro/historydata?limit=10&symbol=XBTUSD</a> //返回最新的XBTUSD的10条交易记录，默认按id筛选。
* <a>https://pro-data.btcc.com/data/pro/historydata?since=10&symbol=XBTUSD</a>//从id=10之后返回100条XBTUSD的交易历史记录。
* <a>https://pro-data.btcc.com/data/pro/historydata?since=10&limit=10&symbol=XBTUSD</a>//从id=10之后返回10条XBTUSD的交易历史记录。
* <a>https://pro-data.btcc.com/data/pro/historydata?since=1456757387645&limit=10&sincetype=time&symbol=XBTUSD</a>//返回从1456757387645时间后的10条XBTUSD的交易记录


### 返回格式：

参数名 |类型|描述
--- | ---------  | ---------
Id|String|交易记录编号
Timestamp|UTCTimestamp|Unix的时间（秒）自1970年1月1日
Price|Double|成交价格
Quantity|Double|数量
Side|Char|Sell=卖 Buy=买


### 返回示例

```
{
  "Id": 19,
  "Timestamp": 1456757388489,
  "Price": 2538,
  "Quantity": 2,
  "Side": "Sell"
}
```