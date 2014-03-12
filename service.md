# 服务和车辆接口

* [可用服务](service#service)
* [服务价格](service#price-for-service)
* [查询车辆信息(暂不可用)](service#car)
* [查询单独一辆车的信息(暂不可用)](service#single-car)
* [获得电子围栏、空驶费](service#fence)
* [获得夜间服务费](service#nightfee)
* [获得机场信息](service#airport)


## 可用服务(service)

```
GET /v2/service
```

访问示例

http://sandbox.open.yongche.org/v2/service?access_token=


返回数据

```
{
    "code":200,
        "msg":"OK",
        "bj":{
            "short":"bj",
            "en":"beijing",
            "name":"北京",
            "product_list":{
                "7":"接机",
                "8":"送机",
                "1":"时租",
                "11":"半日租",
                "12":"日租"
            }
        }
}
```

## 服务价格(price for service)

```
GET /v2/price/:city
```

输入参数


|名称| 含义|说明|
----|----|---
|city| 城市|例如bj|
|type| 产品类型||
|aircode| 机场三字码|不传-取接送机里面价格最低的，传了-就按照实际的|

city城市简写可以从[/v2/service](service#service)接口获得

访问示例

http://sandbox.open.yongche.org/v2/price/bj?type=7&aircode=PEK&access_token=***


返回数据

```
{
    "code":200,
    "msg":"OK",
    "city":"bj",
    "product":"接机",
    "carType":{
        "1": {
            "car_type_id":1,
            "name":"经济车型",
            "brand":"伊兰特,速腾,科鲁兹,本田风范",
            "person_number":4,
            "pic": "http://i2.sandbox.yongche.org/images/app/car/car_2.jpg?1385238319",
            "min_response_time":1,
            "min_fee": 50,           
            "fee":168,
            "time_length":1,
            "distance":40,
            "fee_per_hour":30,
            "fee_per_kilometer":3
        }
        //...
    }
}
```

返回数据字段说明

时租产品：         		

|字段|说明|
----|----
|car_type_id |车型id|
|name|车型名字|
|brand|该车型的车辆类型|
|person_number|可乘人数|
|pic|车型图片|
|min_response_time|最小响应时长|
|min_time_length|最小起租时长(现在已经废弃，以min_fee为准，为兼容以前的接口，暂时保留|
|min_fee|最小起租费用（单位：元)|
|fee_per_kilometer|每公里钱数|
|fee_per_hour|每小时钱数|
		
定价产品：		

|字段|说明|
----|----
|car_type_id  |车型id|
|name|车型名字|
|brand|该车型的车辆类型|
|person_number|可乘人数|
|pic|车型图片|
|min_response_time|最小响应时长	|
|fee_per_kilometer|每公里钱数|
|fee_per_hour|每小时钱数|
|fee|固定价格产品固定费用|
|time_length|定价产品免费时长|
|distance|固定价格产品包含里程(单位：米)|

#### 数据说明

|code|状态| 200：正确返回  400：发生错误
----|----|----
|carType|数组，此种产品各种车型的价格| |

## 查询车辆信息(car)

```
GET /v2/car
```

返回数据

```
{}
```

## 查询单独一辆车的信息(single car)

```
GET /v2/car/:car_id
```

返回数据

```
{}
```

## 获得电子围栏、空驶费(fence)

```
GET /v2/fence
```

作用：根据用户输入的经纬度(longitude，latitude），判断该点的电子围栏，最近车辆，
     如果需要获得起点的空驶距离和空驶费,则传入start_longitude，start_latitude
     如果需要获得终点的空驶距离和空驶费,则传入start_longitude，start_latitude和end_longitude，end_latitude

输入参数

|名称| 含义|说明|
----|----|----
|car_type_id|车型id||
|city|城市| |
|type|产品类型||
|longitude|经度||
|latitude|纬度||
|start_longitude|起点经度|没有请不要传该字段，不要传0、null、空字符串，下同|
|start_latitude|起点纬度||
|end_longitude|终点经度||
|end_latitude|终点纬度||

访问示例

http://sandbox.open.yongche.org/v2/fence/?access_token=***&car_type_id=3&city=haikou&type=7&longitude=110.206449&latitude=20.063414&start_longitude=110.46220958847&start_latitude=19.940275943494&end_longitude=110.206449&end_latitude=20.063414


返回数据

```

{
code: 200,
msg: "OK",
result: {
flag: 2,
route_time: 5580,
start_deadhead_distance: 43.786,
start_deadhead_distance_fee: 175,
end_deadhead_distance: 12224.232,
end_deadhead_distance_fee: 48897
}
}

```

#### 数据说明

|字段|含义| 说明|
----|----|----
|code|状态| 200：正确返回  400：发生错误
|result|数组，返回信息| |
|flag|是否命中围栏| 0=>命中围栏,1=>取不到车辆,默认6小时,2=>取得车辆到达时间,3=>机场围栏|
|route_time|最近车辆到达时间|单位：秒|
|start_deadhead_distance|起点空驶距离|单位：公里|
|start_deadhead_distance_fee|起点空驶费|单位：元|
|end_deadhead_distance|终点空驶距离|单位：公里|
|end_deadhead_distance_fee|终点空驶费|单位：元|



## 获得夜间服务费(nightfee)

```
GET /v2/nightfee
```

作用：根据城市和车型获取夜间服务费
     
输入参数

|名称| 含义|说明|
----|----|----
|car_type_id|车型id||
|city|城市| |

访问示例

http://sandbox.open.yongche.org/v2/nightfee?access_token=***


返回数据

```

{
code: 200,
msg: "OK",
result: {
night_fee: 200
}
}

```

#### 数据说明

|字段|含义| 说明|
----|----|----
|code|状态| 200：正确返回  400：发生错误|
|msg|返回信息说明，正确为 OK, 错误为错误原因说明 |
|result|数组，返回信息| |
|night_fee|夜间服务费|单位：元|



## 获得机场信息(airport)

```
GET /v2/airport
```

作用：获得城市机场数据


访问示例

http://sandbox.open.yongche.org/v2/airport?access_token=***


返回数据

```
{
code: 200,
msg: "OK",
result: {
  bj: {
      short: "bj",
      en: "beijing",
      name: "北京",
      airport: {
         PEK: {
         name: "北京首都国际机场",
         lng: 116.59457397461,
         lat: 40.085968017578,
         terminal_list: "    [{"code":"T1","lng":116.59457397461,"lat":40.085968017578,"name":"\u5317\u4eac\u9996\u90fd\u673a\u573a1\u53f7\u822a\u7ad9\u697c"},{"code":"T2","lng":116.60007476807,"lat":40.085311889648,"name":"\u5317\u4eac\u9996\u90fd\u673a\u573a2\u53f7\u822a\u7ad9\u697c"},{"code":"T3","lng":116.62265014648,"lat":40.060562133789,"name":"\u5317\u4eac\u9996\u90fd\u673a\u573a3\u53f7\u822a\u7ad9\u697c"}]"
        }
    }
},
...
}
```

#### 数据说明

|字段|含义| 说明|
----|----|----
|code|状态| 200：正确返回  400：发生错误|
|msg|返回信息说明，正确为 OK, 错误为错误原因说明 |
|short|城市缩写| |
|en|城市英文名||
|name|城市中文名||
|airport|机场列表||
|airport-name|机场名||
|airport-lng|机场经度||
|airport-lat|机场纬度||
|terminal_list|航站楼信息||
|terminal_list-code|航站楼代码||
|terminal_list-name|航站楼名字||
|terminal_list-lng|航站楼经度||
|terminal_list-lat|航站楼纬度||