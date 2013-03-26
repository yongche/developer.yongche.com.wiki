# 获得订单列表

* [获得订单列表](order#order)
* [创建订单](order#order)
* [修改订单](order#order)
* [取消订单](order#order)
* [查询单一订单费用](order#calculate)
* [获得订单列表](order#order)

## 获得订单列表(order)

```
GET /v2/order
```
返回数据

```

{
    "code":200,
    "msg":"OK",
    "result":[
             {"order_id":200129059,
              "city":"北京",
              "total_amount":"80.00",
              "start_position":"总部基地",
              "end_position":"中关村",
              "msg":"",
              "status":2},
              ...
            ]
}


```