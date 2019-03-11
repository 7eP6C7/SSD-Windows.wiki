<!--

Terminology:

|en_US|zh_CN|
|:-|:-|
|[name/value pairs](https://www.json.org/)|字段|
|[root object](https://stackoverflow.com/questions/18411145/root-object-or-no-what-is-the-best-practice-for-api-responses)|主字段|
|subscription URL|订阅链接|
|server address|服务器地址|
|[client](https://en.wikipedia.org/wiki/Client_(computing))|客户端|
|[SOCKS5 service provider](https://www.google.com/search?q=socks5+service+provider)|机场|

-->

# ShadowsocksD/SSD subscription specification

翻译自[原始简体中文版本](https://github.com/CGDF-Github/SSD-Windows/wiki/%E8%AE%A2%E9%98%85%E9%93%BE%E6%8E%A5%E5%8D%8F%E5%AE%9A)/Translated from [the original version in Simplified Chinese](https://github.com/CGDF-Github/SSD-Windows/wiki/%E8%AE%A2%E9%98%85%E9%93%BE%E6%8E%A5%E5%8D%8F%E5%AE%9A)

Download the subscription link provided by your favorite airport and you will get a plain text file containing a [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier). E.g.

```
ssd://eyJhaXJwb3J0IjoiU1NQQU5FTCIsInBvcnQiOjEwMjUsImVuY3J5cHRpb24iOiJhZXMtMTI4LWdjbSIsInBhc3N3b3JkIjoiRzZsODdGIiwic2VydmVycyI6W3siaWQiOjMsInNlcnZlciI6Ind3dy5nb29nbGUuY29tIiwicmVtYXJrcyI6Ilx1N2Y4ZVx1NTZmZCBBIiwicmF0aW8iOjF9LHsiaWQiOjQsInNlcnZlciI6Ind3dy5iYWlkdS5jb20iLCJyZW1hcmtzIjoiXHU0ZTJkXHU1NmZkQiIsInJhdGlvIjowLjV9XX0=
```

`ssd://` in the beginning indicates it's a ShadowsocksD/SSD [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier).

>There may be `ssd2://`, `ssd3://`, ... in the future in case of any uncompatible changes.

>The Base64 code may or may not end in one or more '='(s). If they appear, do not remove them becuase they should be an indispensable part of the Base64 code.

Clients should remove `ssd://`, decode the Base64 encoded string `eyJ...X0=` and get a JSON. E.g.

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

We divide name/value pairs into 3 types:

Type    |Explanation
:-      |:-
REQUIRED|Always appear. Clients must process them.
ADDON   |May or may not appear. Clients must process them if they appear.
OPTIONAL|May or may not appear. It's up to clients whether to process them or ignore them if they appear.

The root object may contain the following name/value pairs:

Name/value pair (w/ sample values)|Type    |Description
:-                                |:-      |:-
"airport":"SSPANEL"               |REQUIRED|Title of your [SOCKS5 service provider](https://www.google.com/search?q=socks5+service+provider).
"port":1025                       |REQUIRED|Default server port.
"encryption":"aes-128-gcm"        |REQUIRED|Default encryption method/cipher. [AEAD Ciphers](https://shadowsocks.org/en/spec/AEAD-Ciphers.html) support are REQUIRED. Support for other ciphers such as [Stream Ciphers](https://shadowsocks.org/en/spec/Stream-Ciphers.html) are OPTIONAL.
"password":"G6l87F"               |REQUIRED|Default password.
"servers":                        |REQUIRED|Array of servers provided by your [SOCKS5 service provider](https://www.google.com/search?q=socks5+service+provider).
"plugin":"simple-obfs"            |ADDON   |Default [SIP003](https://github.com/shadowsocks/shadowsocks-org/issues/28) plugin to use. Value should be one of "[v2ray](https://github.com/shadowsocks/v2ray-plugin)", "[simple-obfs](https://github.com/shadowsocks/simple-obfs)" or "[kcptun](https://github.com/xtaci/kcptun)". [simple-obfs](https://github.com/shadowsocks/simple-obfs) is abandoned upstream (preceded by [v2ray-plugin](https://github.com/shadowsocks/v2ray-plugin)) while [kcptun](https://github.com/xtaci/kcptun) is currently unavailable on some OS<sup color=red>citation needed</sup>. Client support for [simple-obfs](https://github.com/shadowsocks/simple-obfs) and [kcptun](https://github.com/xtaci/kcptun) are OPTIONAL.
"plugin_options":"obfs=tls..."    |ADDON   |Default options for [SIP003](https://github.com/shadowsocks/shadowsocks-org/issues/28) plugin, if any.
"traffic_used":0.1                |OPTIONAL|Data usage (GB) **at the time when you download the subscription link**:warning:
"traffic_total":0.1               |OPTIONAL|Your current data plan (GB). "-1" if you have an unlimited data plan. 
"expiry":"2019-01-01 00:00:00"    |OPTIONAL|When your account expires or when the subscription URL expires.
"url":"https://"                  |OPTIONAL|The subscription URL.

Each value in the `servers` array may contain the following name/value pairs

Name/value pair (w/ sample values)|Type    |Description
:-                                |:-      |:-
"server":"www.google.com"         |REQUIRED|[Server’s hostname or IP](https://github.com/shadowsocks/shadowsocks-libev/blob/master/doc/ss-local.asciidoc#options)
"port"                            |ADDON   |Overwrites default value in the root object
"encryption"                      |ADDON   |Overwrites default value in the root object
"password"                        |ADDON   |Overwrites default value in the root object
"plugin"                          |ADDON   |Overwrites default value in the root object
"plugin_options"                  |ADDON   |Overwrites default value in the root object
"id":3                            |OPTIONAL|Unique ID of this server among all servers provided by your [SOCKS5 service provider](https://www.google.com/search?q=socks5+service+provider). 
"remarks":"\u7f8e\u56fd A"        |OPTIONAL|Remark/comment of the server. Usually it contains location information of the server. ["\u7f8e\u56fd" is UTF-16 code of "美国 A"](https://www.branah.com/unicode-converter). 美国/The United States of America"
"ratio":1                         |OPTIONAL|Data quota deduction rate<sup color=red>poor translation</sup>. After using 1GB data, you'll get 0.5GB deducted from you data quota if "ratio":0.5, or 2GB deducted from you data quota if "ratio":2. [SOCKS5 service providers](https://www.google.com/search?q=socks5+service+provider) may introduce this rate to direct users to servers with lower load.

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