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

## 创建订单(order)

```
POST /v2/order
```

输入参数


|city| 城市|
|type| 产品类型|
|car_type_id| 车型|
|city| 城市|
|start_position| => |出发地点|, 
|expect_start_longitude| => |出发地点经度|,
|expect_start_latitude| => |出发地点纬度|,
|the_date| => |出发时间|, 
|the_hour| => |出发时间|, 
|the_minute| => |出发时间|, 
|rent_time| => 使用时长,
|end_position| => |目的地点|, 
|expect_end_longitude| => |目的地点经度|,
|expect_end_latitude| => |目的地点纬度|,
|passenger_name| => |乘车人姓名|,
|passenger_phone| => |乘车人电话|,
|corporate_flag| => 是否用企业账户结算, 
|corporate| => 企业账户id  
----|----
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

