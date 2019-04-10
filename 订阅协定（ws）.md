通过ws维持的新一代订阅方式，

服务端可以主动向客户端推送消息与更新，

服务端有更新时会立即推送至客户端，

客户端不再需要通过主动轮询来更新流量等信息。

Still working on it!

通过ws链接与机场建立连接，ws链接类似于
```
ws://[...].com/subscription?key=v3jsx93j
```

成功建立连接后，机场会首先返回包含机场信息的JSON
```
{
    "airport":"SSPANEL",
    "port":1025,
    "encryption":"aes-128-gcm",
    "password":"G6l87F"
}
```

服务端后续可能会发送以下JSON：
```
新增节点：{
    "operation":"add",
    "nodes":
    [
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

更新节点：{
    "operation":"update",
    "nodesOld":[
        {"id":3}    //仅包含id
    ],
    "nodesNew":[
        //同上方新增节点
    ]
}

删除节点：{
    "operation":"remove",
    "nodes":[
        {"id":3}    仅包含id
    ]
}
```

ws订阅时，`id`字段类型为`必须`，其余字段的类型与http订阅类似。



