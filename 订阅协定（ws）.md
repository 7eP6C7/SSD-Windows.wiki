通过ws维持的新一代订阅方式，

服务端可以主动向客户端推送消息与更新，

服务端有更新时会立即推送至客户端，

客户端不再需要通过主动轮询来更新流量等信息。

Still working on it!

通过ws链接与机场建立连接，ws链接类似于
```
ws://[...].com/subscription?key=v3jsx93j
```

成功建立连接后，机场会返回以下JSON：
```
更新机场信息：{
    "element":"airport",
    "name":"SkimShadow"
}

新增节点：{
    "element":"node",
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
    "element":"node",
    "operation":"update",
    "nodesOld":[
        {"id":3}    //仅包含id
    ],
    "nodesNew":[
        //同上方新增节点
    ]
}

删除节点：{
    "element":"node",
    "operation":"remove",
    "nodes":[
        {"id":3}    仅包含id
    ]
}

推送通知：{
    "element":"notice",
    "notices":[
        {
            "type":1,
            "title":"限时促销",
            "content":"以下商品八折balabala"
        }
    ]
}
type为从1开始的数字，有以下类型：
1：恒常性公告
2：维护消息
3：营销活动
4：业务调整
其他正整数均被归类为“其他”
```

注意：
- ws订阅中，不再存在“机场默认端口”等机场默认配置字段，每个node各自包含完整的配置。
- ws订阅时，`id`字段类型为`必须`，其余字段的类型与http订阅类似。
