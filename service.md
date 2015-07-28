# 服务和车辆接口

* [可用服务](service#service)
* <s>[服务价格(已废弃)](service#price-for-service)</s>
* [新服务价格](service#new-price-for-service)
* <s>[获得电子围栏、空驶费(已废弃)](service#fence)</s>
* [获得夜间服务费](service#nightfee)
* [获得机场信息](service#airport)
* [获得火车站信息](service#train)
* [费用预估](service#estimated)
* [获得附近车辆数](service#nearbycarcount)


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
            "support_face_pay": 1,
            "is_oversea": 0,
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
返回数据字段说明

|字段|说明|
----|----
|short|城市中文拼音简称|
|en|城市英文简称|
|name|城市中文名称|
|support_face_pay|是否支持当面付|
|is_oversea|是否海外城市|
|product_list|当前城市支持的产品类型|

## 服务价格(price for service)<a name="price-for-service"></a>

```
GET /v2/price/:city
```

输入参数


|名称| 含义|说明|
----|----|---
|city| 城市|例如bj|
|type| 产品类型||
|aircode| 机场三字码|接送机必传|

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
|kongshi_distance|空驶距离，超过该公里数，加收空驶费（单位：公里）|
		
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
|distance|固定价格产品包含里程(单位：公里)|
|kongshi_distance|空驶距离，超过该公里数，加收空驶费（单位：公里）|

#### 数据说明

|code|状态| 200：正确返回  400：发生错误
----|----|----
|carType|数组，此种产品各种车型的价格| |


## 新服务价格(new price for service)<a name="new-price-for-service"></a>

```
GET /v2/priceNew/:city

```

输入参数


|名称| 含义|说明|
----|----|---
|city| 城市|例如bj|
|type| 产品类型||
|aircode| 机场三字码|接送机必传|

city城市简写可以从[/v2/service](service#service)接口获得

访问示例

http://sandbox.open.yongche.org/v2/priceNew/bj?type=7&aircode=PEK&access_token=***


返回数据

```
{
    "code":200,
    "msg":"OK",
    "result" {
      "city":"bj",
      "product":"接机",
      "carType":{
        "1": {
            "car_type_id":1,
            "name":"经济车型",
            "brand":"伊兰特,速腾,科鲁兹,本田风范",
            "person_number":4,
            "pic": "http://i2.sandbox.yongche.org/images/app/car/car_2.jpg?1385238319",
            "min_response_time":3600,
            "airport_service_fee":0
            "min_fee": 50000,           
            "fee":16800,
            "time_length":1,
            "distance":40000,
            "fee_per_minute":3000,
            "fee_per_kilometer":300,
            "granularity":60,
            "kongshi_distance":20000,
            "night_service_fee":50
        }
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
|min_response_time|最小响应时长（单位：秒）|
|min_time_length|最小起租时长(单位:秒)|
|min_fee|最小起租费用（单位：分)|
|fee_per_kilometer|每公里钱数（单位：分）|
|fee_per_minute|每分钟钱数（单位：分）|
|night_service_fee|夜间服务费（单位：分）|
|kongshi_distance|空驶距离，超过该距离，加收空驶费（单位：米）|
|airport_service_fee|机场服务费（单位：分）|
|granularity|计费粒度（单位：秒）|
|starting_fee|起步价（单位：分）
		
定价产品：		

|字段|说明|
----|----
|car_type_id  |车型id|
|name|车型名字|
|brand|该车型的车辆类型|
|person_number|可乘人数|
|pic|车型图片|
|min_response_time|最小响应时长(单位:秒)	|
|fee_per_kilometer|每公里钱数（单位：分）|
|fee_per_minute|每分钟钱数(单位：分)|
|fee|固定价格产品固定费用（单位:分）|
|time_length|定价产品免费时长（单位：秒）|
|distance|固定价格产品包含里程(单位：米)|
|kongshi_distance|空驶距离，超过该距离，加收长途行驶费（单位：米）|
|night_service_fee|夜间服务费（单位：分）|
|airport_service_fee|机场服务费（单位：分）|
|min_fee|最低消费金额（单位：分）|
|granularity|计费粒度（单位：秒）|


## <s>获得电子围栏、空驶费(fence)</s>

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
|type|产品类型| 不传默认1|

访问示例

http://sandbox.open.yongche.org/v2/nightfee?access_token=***&city=bj&car_type_id=1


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
|night_fee|夜间服务费|单位：元/分钟|
|night_fee_max|夜间服务费最大值|单位：元|



## 获得机场信息(airport)

```
GET /v2/airport
```

作用：获得城市机场数据

输入参数

|名称| 含义|说明|举例|
----|----|----|----
|map_type|地图类型 1-百度 2-火星 3-谷歌  默认 1-百度|*|2|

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

## 获得火车站信息(train)

```
GET /v2/train
```

作用：获得城市火车站数据

输入参数

|名称| 含义|说明|举例|
----|----|----|----
|map_type|地图类型 1-百度 2-火星 3-谷歌 默认 1-百度|*|2|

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
      "train": {
                "_BJP": {
                    "lat": 39.905066, 
                    "lng": 116.427174, 
                    "name": "北京火车站", 
                    "terminal_list": "[]"
                }, 
                "_BXP": {
                    "lat": 39.896071, 
                    "lng": 116.32116, 
                    "name": "北京西火车站", 
                    "terminal_list": "[]"
                }, 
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
|train|火车站列表||
|train-name|火车站名||
|train-lng|火车站经度||
|train-lat|火车站纬度||
|terminal_list|目前为空，与airport兼容||


## 预估费用(estimated)<a name="estimated"></a>

```
POST /v2/cost/estimated
```

作用：获得预估费用


输入参数

|名称| 含义| 说明(*必填)|举例| 
----|----|----|----| 
|city| 城市|*|bj| 
|type| 产品类型|*|7| 
|aircode|机场三字码，接送机必传，接机则传到达机场三字码、送机则传起飞机场三字码接送机必填||PEK| 
|car_type_id| 车型|*|2|
|expect_start_longitude|出发地点经度|*|116.458637| 
|expect_start_latitude|出发地点纬度|*|39.955538|
|expect_end_longitude|目的地点经度|*|116.373055| 
|expect_end_latitude|目的地点纬度|*|39.911093|  
|time|开始时间|*|2013-04-19 11:22:33| 
|rent_time|使用时长 单位：小时,时租必填||2|
|map_type|地图类型 1-百度 2-火星 3-谷歌 默认 1-百度|*|2|

#### 输入参数举例

```

    $params = array(
            'city'=>'bj',
            'type' => 7,
            'aircode'=>'PEK', //接送机必填
            'car_type_id' => 2,
            'expect_start_latitude' => '39.955538',
            'expect_start_longitude' => '116.458637',
            'expect_end_latitude' => '39.911093',
            'expect_end_longitude' => '116.373055',
            'time' => '2013-04-19 11:22:33',
            'rent_time' => 2,
            'map_type' => 2
            );  

```

访问示例

http://sandbox.open.yongche.org/v2/cost/estimated

返回数据

```


{
    "code":200,
    "msg":"OK",
    "result":{
            "time_length":2400,
            "distance":3200,
            "total_fee":166,
            "estimated_price_detail":{
                    "fixed_fee":158,
                    "extra_time_fee":0,
                    "extra_distance_fee":8,
                    "night_amount":0,
                    "kongshi_fee ":0,
                    "airport_service_fee":0
            }
    }
}


```
如果不传car_type_id时的返回结果
```
{
    "code": 200,
    "msg": "success",
    "result": [
        {
            "car_type_id": 1,
            "car_type": "经济车型",
            "description": "伊兰特(4人)速腾等同级车型(4人)",
            "time_length": 60,
            "distance": 26,
            "total_fee": 108,
            "estimated_price_detail": {
                "fixed_fee": 0,
                "time_fee": 30,
                "kilo_fee": 78,
                "extra_time_fee": 0,
                "extra_distance_fee": 0,
                "night_amount": 0,
                "kongshi_fee": 0,
                "airport_service_fee": 0
            }
        },
        {
            "car_type_id": 2,
            "car_type": "舒适车型",
            "description": "帕萨特(4人)雅阁(4人)凯美瑞等同级车型(4人)",
            "time_length": 60,
            "distance": 26,
            "total_fee": 144,
            "estimated_price_detail": {
                "fixed_fee": 0,
                "time_fee": 40,
                "kilo_fee": 104,
                "extra_time_fee": 0,
                "extra_distance_fee": 0,
                "night_amount": 0,
                "kongshi_fee": 0,
                "airport_service_fee": 0
            }
        }
        ... 
    ]
}
```

#### 数据说明

|字段|含义| 说明
----|----|----
|code|状态| 200：正确返回  400：发生错误
msg|提示信息
car_type_id|车型ID|不传car_type_id时存在
car_type|车型名称|不传car_type_id时存在
description|车型简介|不传car_type_id时存在
time_length|预估时间（秒）
distance|预估距离（公里）
total_fee|总费用
fixed_fee|固定产品价格
time_fee|时租总费用
kilo_fee|公里总费用
extra_time_fee|超小时总费用
extra_distance_fee|超公里费
night_amount|夜间服务费
kongshi_fee|空驶费
airport_service_fee|机场服务费



## 获得附近车辆数(nearbyCarCount)<a name="nearbycarcount"></a>

```
GET /v2/driver/nearbyCarCount
```
输入参数

|名称| 含义| 说明(*必填)|举例|校验规则
|----|----|----|----|----
|<s>type废弃</s>|车型，如果多个用豆号分隔|*|1,2,3
|<s>city废弃</s>| 城市简码|*|bj|请从服务接口取
|lng|出发地点经度|*|39.955538
|lat|出发地点纬度|*|116.458637
|<s>map_type废弃</s>|1：百度，2：火星坐标  3-谷歌 默认值：1||1


访问示例

http://sandbox.open.yongche.org/v2/driver/nearbyCarCount?access_token=


返回数据

```
{
    "code":200,
    "msg":"OK",
    "result":{
        "count":"89"
    }
}