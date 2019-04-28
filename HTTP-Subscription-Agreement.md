<details><summary>
Terminology
</summary>

en_US|zh_CN|
:-|:-|
[name/value pairs](https://www.json.org/)|字段
[root object](https://stackoverflow.com/questions/18411145/root-object-or-no-what-is-the-best-practice-for-api-responses)|主字段
subscription URL|订阅链接
server address|服务器地址
[client](https://en.wikipedia.org/wiki/Client_(computing))|客户端
"Airport"([Proxy service provider](https://www.google.com/search?q=proxy+service+provider))|机场

</details>

Translated from [the original version in Simplified Chinese](https://github.com/CGDF-Github/SSD-Windows/wiki/订阅协定（http）) by [Darren Wu](https://github.com/Un1Gfn).

[GET](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods) the subscription link provided by your "Airport"([Proxy service provider](https://www.google.com/search?q=proxy+service+provider)) and you will get a [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier). E.g.

```
ssd://eyJhaXJwb3J0IjoiU1NQQU5FTCIsInBvcnQiOjEwMjUsImVuY3J5cHRpb24iOiJhZXMtMTI4LWdjbSIsInBhc3N3b3JkIjoiRzZsODdGIiwic2VydmVycyI6W3siaWQiOjMsInNlcnZlciI6Ind3dy5nb29nbGUuY29tIiwicmVtYXJrcyI6Ilx1N2Y4ZVx1NTZmZCBBIiwicmF0aW8iOjF9LHsiaWQiOjQsInNlcnZlciI6Ind3dy5iYWlkdS5jb20iLCJyZW1hcmtzIjoiXHU0ZTJkXHU1NmZkQiIsInJhdGlvIjowLjV9XX0=
```

The `ssd://` in the beginning indicates it's a SSD(ShadowsocksD) [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier).

>There may be `ssd2://`, `ssd3://`, ... in the future in case of any uncompatible changes.

>The Base64 code may or may not end in one or more '='(s). If they appear, do not remove them becuase they should be an indispensable part of the Base64 code.

Clients should remove `ssd://`and decode the Base64 encoded string `eyJ...X0=` to get a JSON. E.g.

```json
{"airport":"SSPANEL","port":1025,"encryption":"aes-128-gcm","password":"G6l87F","servers":[{"id":3,"server":"www.google.com","remarks":"\u7f8e\u56fd A","ratio":1},{"id":4,"server":"www.baidu.com","remarks":"\u4e2d\u56fdB","ratio":0.5}]}
```

[Prettyprint](https://en.wikipedia.org/wiki/Prettyprint) it:

```json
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

There are 3 types of name/value pairs:

Type    |Explanation
:-      |:-
REQUIRED|Always exists. Clients must handle it.
EXTEND  |Not always exists. Clients must handle it if it exists.
OPTIONAL|Not always exists. Clients can ignore it even it exists.

>It may look strange that EXTEND is a verb while REQUIRED and OPTIONAL are adjective, but that's the fact.

The root object may contain the following name/value pairs:

Name/value pair (w/ sample values)|Type    |Description
:-                                |:-      |:-
"airport":"SSPANEL"               |REQUIRED|Name of your [Proxy service provider](https://www.google.com/search?q=proxy+service+provider).
"port":1025                       |REQUIRED|Default server port.
"encryption":"aes-128-gcm"        |REQUIRED|Default encryption method/cipher. [AEAD Ciphers](https://shadowsocks.org/en/spec/AEAD-Ciphers.html) support are REQUIRED. Support for other ciphers such as [Stream Ciphers](https://shadowsocks.org/en/spec/Stream-Ciphers.html) are OPTIONAL.
"password":"G6l87F"               |REQUIRED|Default password.
"servers":\[\]                    |REQUIRED|Array of servers provided by your "Airport".
"plugin":"simple-obfs"            |EXTEND  |Default [SIP003](https://github.com/shadowsocks/shadowsocks-org/issues/28) plugin to use. The value should be one of "[v2ray](https://github.com/shadowsocks/v2ray-plugin)", "[simple-obfs](https://github.com/shadowsocks/simple-obfs)" or "[kcptun](https://github.com/xtaci/kcptun)". Client support for [simple-obfs](https://github.com/shadowsocks/simple-obfs) and [kcptun](https://github.com/xtaci/kcptun) are not compulsory because [simple-obfs](https://github.com/shadowsocks/simple-obfs) is abandoned by upstream (preceded by [v2ray-plugin](https://github.com/shadowsocks/v2ray-plugin)) and [kcptun](https://github.com/xtaci/kcptun) is currently unavailable on some OS<sup color=red>citation needed</sup>.
"plugin_options":"obfs=tls..."    |EXTEND  |Default options for [SIP003](https://github.com/shadowsocks/shadowsocks-org/issues/28) plugin, if any.
"traffic_used":0.1                |OPTIONAL|Data usage (GB) **at the time when the subscription link is requested**:warning:
"traffic_total":0.1               |OPTIONAL|Your current data plan (GB). "-1" if you have an unlimited data plan. 
"expiry":"2019-01-01 00:00:00"    |OPTIONAL|When your account expires or when the subscription URL expires. Do not use  illegal time strings such as 0000-00-00.
"url":"https://"                  |OPTIONAL|The subscription URL.

Each value in the `servers` array may contain the following name/value pairs

Name/value pair (w/ sample values)|Type    |Description
:-                                |:-      |:-
"server":"www.google.com"         |REQUIRED|[Server’s hostname or IP](https://github.com/shadowsocks/shadowsocks-libev/blob/master/doc/ss-local.asciidoc#options).
"port"                            |EXTEND  |Overwrites default value in the root object.
"encryption"                      |EXTEND  |Overwrites default value in the root object.
"password"                        |EXTEND  |Overwrites default value in the root object.
"plugin"                          |EXTEND  |Overwrites default value in the root object.
"plugin_options"                  |EXTEND  |Overwrites default value in the root object.
"id":3                            |OPTIONAL|Unique ID of this server among all servers provided by your "Airport", and starts at 1. Assigning id is highly recommended.
"remarks":"\u7f8e\u56fd A"        |OPTIONAL|Remark/comment of the server. Usually it contains location information of the server. ["\u7f8e\u56fd" is a Unicode string of "美国"(The United States of America")](https://www.branah.com/unicode-converter).
"ratio":1                         |OPTIONAL|Traffic (data quota) deduction rate<sup color=red>poor translation</sup>. After using 1GB data, you'll get 0.5GB deducted from you total traffic if "ratio":0.5, or 2GB deducted from you total traffic if "ratio":2. Your "Airport" may introduce this rate to direct users to servers with lower load.

---

References:

* [Introducing JSON](https://www.json.org/) (official)
* [ss-local(1)](https://github.com/shadowsocks/shadowsocks-libev/blob/master/doc/ss-local.asciidoc) (official)
* [shadowsocks-libev(8)](https://github.com/shadowsocks/shadowsocks-libev/blob/master/doc/shadowsocks-libev.asciidoc) (official)
* [StackExchange - English Language & Usage](https://english.stackexchange.com/)
* [shadowsocks Quick Guide](https://shadowsocks.org/en/config/quick-guide.html) (official)
* [Google Dictionary](https://www.google.com/search?q=dictionary)

---

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)