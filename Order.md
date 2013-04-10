# 获得订单列表

* [获得订单列表](order#order)
* [创建订单](order#order)
* [获得单一订单信息](order#order)
* [取消订单](order#order)
* [查询单一订单费用](order#calculate)

## 获得订单列表(order)

```
GET /v2/order
```

输入参数

|名称| 含义|说明|
----|----|----
|status| 订单状态| 默认全部 |
|page| 页数| 默认第一页|
|limit| 每页条数| 默认每页50条|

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

#### 数据说明

|字段|含义| 说明|
----|----|----
|code|状态| 200：正确返回  400：发生错误
|result|数组，该用户订单列表| |


## 创建订单(order)

```
POST /v2/order
```

输入参数


|名称| 含义| 说明|
----|----|----|
|city| 城市||
|type| 产品类型||
|aircode|机场三字码|接送机必填|
|flight_number|航班号||
|car_type_id| 车型||
|start_position|出发地点||
|expect_start_longitude|出发地点经度||
|expect_start_latitude|出发地点纬度||
|the_date|出发时间||
|the_hour|出发时间||
|the_minute|出发时间||
|rent_time|使用时长||
|end_position|目的地点||
|expect_end_longitude|目的地点经度||
|expect_end_latitude|目的地点纬度||
|passenger_name|乘车人姓名||
|passenger_phone|乘车人电话||
|corporate|结算的企业账户||
|invoice|是否需要发票||
|receipt_title|发票抬头||
|receipt_content|发票内容||
|address|发票邮寄地址||
|postcode|邮政编码||
|smsType|是否给乘车人短信|1：发短信  0：不发短信|


返回数据

```

{
    "code":200,
    "msg":"创建成功",

}

```

#### 数据说明

|字段|含义| 说明
----|----|----
|code|状态| 200：正确返回  400：发生错误


## 取消订单(order)

```
DELETE /v2/order/123
```

输入参数

|名称| 含义|
----|----|----
|reason_id| 取消理由id|
|other_reason| 其他理由|

返回数据

```

{
    "code":200,
    "msg":"OK",
    "result":{
               'info':'可以取消订单'
             }
}

```

#### 数据说明

|字段|含义| 说明|
----|----|----
|code|状态| 200：正确返回  400：发生错误
|result|info:是否收取取消费用| |

