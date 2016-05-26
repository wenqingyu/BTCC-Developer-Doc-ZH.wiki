## 汇款API访问认证
要进行汇款API的访问认证，您需要将公开的访问密匙 (Access Key) 以及通过秘密密匙 (Secret Key) 签名得到的一个哈希字符串传递给交易 API。签名所采用的算法是 HMAC (Hash-based Message Authentication Code)。除了访问密匙和秘密密匙以外，您还需要传递一个“Tonce”参数。Tonce 是指以毫秒为单位的当前时间的时间戳 (Timestamp)。访问密匙和秘密密匙生成的签名通过 HTTP 基本身份验证 (HTTP Basic Authentication) 传递，Tonce 通过 HTTP 头 (HTTP Header) 传递。
 
## 详细步骤
* 使用如下强制的参数创建签名字符串。将键值对使用“&”符号按照下面列表的顺序连接在一起。请注意连接顺序很重要。所有的键名必须添加，但是键值可以为空 (例如 params)。
* tonce (以毫秒为单位的时间戳，请确保您的系统时间准确)
* accesskey (访问密匙，您可以在您的账户管理页面申请)
method (HTTP 请求方法，目前仅支持“post”)
* id (JSON-RPC 请求 id)
* method method (JSON-RPC 方法名称)
* params (JSON-RPC 方法参数)

```
### Example 1 ###
tonce=1377743828095093
&accesskey=1d87effa-e84d-48c1-a172-0232b86305dd
&requestmethod=post
&id=1
&method=getRemitQuote
&params=
### Example 2 ###
tonce=1377743828095093
&accesskey=1d87effa-e84d-48c1-a172-0232b86305dd
&requestmethod=post
&id=1
&method=createRemitOrder
&params=200,CNY,ARemitOrderSample@btcchina.com
```
使用您的秘密密匙用 HMAC 生成哈希签名。使用 sha1 作为哈希算法。

```
#### PHP
hash_hmac('sha1', $signature, $secretkey)
```
使用 HTTP 基本身份验证传递身份验证信息。您可以通过如下两种方式实现：

* 在网址中传递。您可以在网址中直接传递访问密匙和哈希签名

```
https://<accesskey>:<hash>@api.btcchina.com/api.php/payment
```
HTTP 认证头。计算并创建认证头 (Authorization)，并和其他请求一起传递到 https://api.btcchina.com/api.php/payment。身份信息为用冒号 (:) 连接的访问密匙和哈希签名。最后的认证头的值需要用 Base64 编码。

```
####PHP ###
base64_encode(<accesskey>:<hash>)  //PGFjY2Vzc2tleT46PGhhc2g+
####HTTP HEADER
Authorization: Basic PGFjY2Vzc2tleT46PGhhc2g+
```
最后您需要将 Tonce 也作为 HTTP 头传递给 API。Tonce 的值必须和您在第 1 步生成哈希签名时使用的值一致。

```
#####HTTP HEADER
Json-Rpc-Tonce: 1377743828095093
```
发起 API 请求。如果有错误，API 会返回 HTTP 401 Unauthorized。
 
## 示例代码
点击以下链接，获取更多示例源代码:
Java: <a href="https://github.com/BTCChina/remittance-api-java ">https://github.com/BTCChina/remittance-api-java</a></br>
 
## 汇款API v1
2014-11-24 汇款API v1 包含 getRemitQuote, createRemitOrder 和 getRemitOrder 方法.
## 错误代码
所有 API 方法调用在请求失败或遇到未知错误时会返回 JSON-RPC 错误对象。
**Code	Message**
-32000	Internal error<br>
-32005	Order not found<br>
-32007	Invalid currency<br>
-32008	Invalid amount<br>
-32019	Invalid parameter<br>

```
{   "error":{
    "code":-32000,
    "message":"Internal error",
    "id": 1
    }
}
```
## 返回对象
成功的方法调用会返回如下对象。这些对象的示例会在方法文档中列出。
### RemitOrder
名称|	类型|	描述
---|---|---
id|	number|	汇款订单的订单号.
currency|	string	|汇款的币种，现在只支持“CNY”.
amount	|number|	汇款金额.
address	|string|	汇款订单的比特币地址.
btc|	number|	需要支付的比特币数额.
btc_received|	number|	订单已收到的比特币数额.
creation_time	|number	|订单创建时间，自1970年1月1日以来的秒数.
expiration_time	|number	|订单过期时间，自1970年1月1日以来的秒数.status	string	订单状态. [ new  &#124;  unconfirmed  &#124;  paid  &#124;  settled  &#124;  expired  &#124;  error  &#124;  undefined ].

## API 方法
### getRemitQuote
此方法返回对应查询货币金额的当前等值比特币数量。
### 参数

名称|	类型	|必选？|	描述
---|---|---|---
amount|	string|	是	|要查询的法币金额，支持两位小数.
currency|	string	|是|	要查询的法币类型，目前仅支持“CNY”.
### JSON 请求示例

```
{"method":"getRemitQuote","quot;params":[\"500\",\"CNY\"],"id":1}
```
### 返回

名称	|类型	|描述
---|---|---
result|	number|	返回当前等值的比特币数额.

### JSON 响应示例

```
{"result":"0.21489360","id":"1"}
```
### 创建一个汇款订单
创建一个汇款订单。此方法会返回需要支付的比特币数额及支付地址。<br>
使用此方法，用户需要传入参数标明需要汇款的金额及币种（目前仅支持人民币），请求成功后，此方法会返回需要支付的等值比特币数额以及比特币的支付地址。<br>
用户成功支付后，相应的人民币款项会被汇到收款人的比特币中国账号内。收款人可以将这些款项提现到其个人银行账户中。<br>
注意，为了完成整个汇款过程，收款人需要注册一个比特币中国的账户。 收款人可以选择在汇款人支付完成之前或者之后注册。但其注册信息必须与汇款订单中的信息一致，即具有相同的email地址或者相同的电话号码。<br>
### 参数

名称	|类型|	必选？|	描述
---|---|---|---
amount|	string|	是	|汇款金额.
currency	|string|	是|	汇款币种，目前仅支持人民币.
receiver	|string|	是|	收款人。可以是email地址或者电话号码，为成功完成收款，收款人须使用此信息注册比特币中国账户。
countrycode	|string	|否	|手机号的国家或地区代码，默认为“CN”.
### JSON 请求示例

```
{"method":"createRemitOrder","params":[\"200\",\"CNY\",\"13500000000\",\"CN\"],"id":1}
{"method":"createRemitOrder","params":[\"200\",\"CNY\",\"ARemitOrderSample@btcchina.com\"],"id":1}
```
### 返回


名称	|类型	|描述
---|---|---
result	|object|	返回&#124;汇款订单信息 .

### JSON 响应示例

```
{
  "result":  {
    "id":"83",
    "currency":"CNY",
    "amount":200,
    "address":"moeGdngSUVhbgBYgM8iwN7MqzJL2yFgJkN",
    "btc":"2.14893616",
    "btc_received":null,
    "creation_time":1416798974,
    "expiration_time":1416799874,
    "status":"new"
  },
  "id":"1"
}
```
### getRemitOrder
获取一个或一组汇款订单。
如果未传入订单号参数，此方法会返回属于汇款人的所有汇款订单。 汇款人由访问秘钥唯一标示。
### 参数

名称	|类型	|必选？|	描述
---|---|---|---
id|	number|	否	|汇款订单号.

### JSON 请求示例

```
{"method":"getRemitOrder","params":[84],"id":1}
{"method":"getRemitOrder","params":[],"id":1}
```
### 返回

名称	|类型	|描述
---|---|---
result	|object数组|	返回包含一组(个)汇款订单的汇款订单信息数组.

### JSON 响应示例

```
{
    "result":{
    "orders":[{
    "id":"84",
    "currency":"CNY",
    "amount":"200.00000000",
    "address":"mwts5Djpo5fTEbaDwAjf4CtKFcsBTFTP7k",
    "btc":"2.14893616",
    "btc_received":null,
    "creation_time":1416800481,
    "expiration_time":1416801381,
    "status":"new"
    }]
  },
  "id":"1"
}
```