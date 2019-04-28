通过订阅链接，机场会返回一条经过Base64编码的JSON。
例如：
```
ssd://eyJhaXJwb3J0IjoiU1NQQU5FTCIsInBvcnQiOjEwMjUsImVuY3J5cHRpb24iOiJhZXMtMTI4LWdjbSIsInBhc3N3b3JkIjoiRzZsODdGIiwic2VydmVycyI6W3siaWQiOjMsInNlcnZlciI6Ind3dy5nb29nbGUuY29tIiwicmVtYXJrcyI6Ilx1N2Y4ZVx1NTZmZCBBIiwicmF0aW8iOjF9LHsiaWQiOjQsInNlcnZlciI6Ind3dy5iYWlkdS5jb20iLCJyZW1hcmtzIjoiXHU0ZTJkXHU1NmZkQiIsInJhdGlvIjowLjV9XX0=
```
头部`ssd://`用于标识SSD链接及其版本，未来如果有重大调整，可能会有`ssd2://`、`ssd3://`等头部

客户端去掉头部`ssd://`解码并展开：
```
{
    "airport":"SSPANEL",
    "port":1025,
    "encryption":"aes-128-gcm",
    "password":"G6l87F",
    "servers":
    [
        {
            "id":3,
            "server":"www.google.com",
            "remarks":"\u7f8e\u56fd A",
            "ratio":1
        },
        {
            "id":4,
            "server":"www.baidu.com",
            "remarks":"\u4e2d\u56fdB",
            "ratio":0.5
        }
    ]
}
```

字段类型分为三种类型：

类型|说明
:-  |:-
必须|一定存在，且必须处理
扩展|不一定存在，如果存在则必须处理
可选|不一定存在，即使存在也可以不处理

主字段可能包含以下字段：

字段                      |类型|说明
:-                        |:- |:-
"airport":"SSPANEL"       |必须|机场名
"port":1025               |必须|机场默认端口
"encryption":"aes-128-gcm"|必须|机场默认加密，仅需支持AEAD
"password":"G6l87F"       |必须|机场默认密码
"servers":\[\]            |必须|机场服务器数组
|                         |
"plugin":"simple-obfs"        |扩展|插件，[v2ray/simple-obfs/kcptun]，注：<br/>simple-obfs（已被上游已废弃）、<br/>kcptun（部分平台无法实现）不强制要求支持
"plugin_options":"obfs=tls..."|扩展|插件选项
|                             |
"traffic_used":0.1            |可选|（从机场看来）已消耗的流量，单位GB
"traffic_total":0.1           |可选|机场分配的总流量，单位GB，<br/>如果为-1则表示流量不限制
"expiry":"2019-01-01 00:00:00"|可选|[账户有效期/订阅链接有效期]，<br/>请勿使用0000-00-00等非法时间字符串
"url":"https://"              |可选|订阅链接


servers数组中的server可能包含以下字段：

字段                     |类型|说明
:-                       |:-  |:-
"server":"www.google.com"|必须|服务器地址
|                        |
"port"                   |扩展|覆盖机场默认属性，下同
"encryption"             |
"password"               |
"plugin"                 |
"plugin_options"         |
|                        |
"id":3                    |可选|服务器在机场中的唯一ID，从1开始。强烈建议分配id
"remarks":"\u7f8e\u56fd A"|可选|服务器备注，此处为简体中文“美国 A”
"ratio":1                 |可选|服务器流量费率