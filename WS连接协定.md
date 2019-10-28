**本协定为[Skim Project](https://github.com/TheCGDF/SkimBook)的一部分**

```
（虽然一开始是打算在SSD上实现的）（小声逼逼）
（但是做着做着就直接开成新坑了）（小声逼逼）
（所以变成了Skim Project的一部分。。。）（小声逼逼）
（所以其实和SSD已经关系不大了。。。）（继续小声逼逼）
（所以这个页面目前只是暂时先继续放在SSD的Wiki中）
（等完善之后就搬到Skim Book中去）（理直气壮.jpg）
```

通过websocket连接的新一代订阅（？）方式，

服务端可以主动向客户端推送消息与更新，

服务端有更新时会立即推送至客户端，

客户端不再需要通过主动轮询来更新流量等信息。

Still working on it!

通过ws链接与机场建立连接，ws链接类似于
```
wss://[...].com/subscription?key=v3jsx93j
```

成功建立连接后，机场会返回以下JSON：
```
更新机场信息：{
    "element":"airport",
    "name":"Google"
}
```

客户端向机场获取shadowsocks节点：
```
{
    "element":"node",
    "type":"shadowsocks"
}
//为什么需要这看似多余的一步？Explain later...
```

机场推送节点情况更新
```
{
    "element":"node",
    "type":"shadowsocks",
    "removes":[    //需要移除的节点，可能为空
        {"id":3}    //仅包含id
    ],
    "updates":[    //新增或更新的节点，可能为空
        {
            "id":3,
            "address":"www.google.com",
            "remarks":"\u7f8e\u56fd A",
            "ratio":1
        },
        {
            "id":4,
            "address":"www.baidu.com",
            "remarks":"\u4e2d\u56fdB",
            "ratio":0.5
        }
    ]
}

推送通知：{
    "element":"notice",
    "removes":[
        {"id":2}
    ],
    "updates":[
        {
            "id":2,
            "type":1,
            "title":"限时促销",
            "content":"以下商品八折balabala"
        }
    ]
}
//type为从1开始的数字，有以下类型：
1：恒常性公告
2：维护消息
3：营销活动
4：业务调整
其他正整数均被归类为“其他”，机场自定义type建议大于100
```
客户端可以通过ws将一些数据推送至机场，由机场进行保存

比如`分应用代理`配置、`全局模式`还是`PAC模式`、最常用的服务器，等等

切换到其他设备时、卸载重装APP时，ws连接后可以读取之前保存的cache并尝试恢复配置
```
客户端上传缓存：{
    "element":"cache",
    "operation":"upload",
    "caches":[
        {
            "key":"appList",
            //建议key的名字长一点，最好以客户端的名字开头，比如“ssd-android-appList”什么的，防止和其他客户端冲突
            "value":"app1,app2,app4"
            //value总是一个字符串，由客户端自行编码与解码（为了防止上传的cache被其他客户端使用，甚至可以对value进行花式加密）
        }
    ]
}

客户端向机场申请查询缓存：{
    "element":"cache",
    "operation":"query",
    "keys":["appList","favouriteServer"]    //通过key数组查询value
}

机场返回查询结果：{
    "element":"cache",
    "operation":"result",
    "caches":[
        {
            "key":"appList",
            "value":"app1,app2,app4"
        }
        //虽然查询了favouriteServer，但是机场没有这个缓存，因此仅返回appList这个缓存
    ]
}
```

注意：
- ws连接中，不再存在“机场默认端口”等机场默认配置字段，每个node各自包含完整的配置。
- ws连接时，`id`字段类型为`必须`，其余字段的类型与http订阅类似。
