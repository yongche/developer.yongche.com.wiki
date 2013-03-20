# 服务和车辆接口

* [可用服务](service#service)
* [服务价格](service#price-for-service)
* [查询车辆信息](service#car)
* [查询单独一辆车的信息](service#single-car)

## 可用服务(service)

```
GET /v2/service
```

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
GET /v2/price/city
```

输入参数

|type| 产品类型|
----|----

返回数据

```
{
       "code":200,
       "msg":"OK",
       "city":"bj",
       "product":"接机",
       "carType":{"1":
                     {
                            "car_type_id":1,
                            "name":"经济车型",
                            "brand":"伊兰特,速腾,科鲁兹,本田风范",
                            "person_number":"4"
                            "min_response_time":1,
                            "fee":168,
                            "time_length":1,
                            "distance":40,
                            "fee_per_hour":30,
                            "fee_per_kilometer":3
                   },
                   ...
                  }

}
```

返回数据字段说明

```
时租产品：         		
car_type_id  	车型id	
name	车型名字	
brand	该车型的车辆类型	
person_number	可乘人数	
min_response_time	最小响应时长	
min_time_length	最小起租时长	
fee_per_kilometer	每公里钱数	
fee_per_hour	每小时钱数	
		
定价产品：		
car_type_id  	车型id	
name	车型名字	
Brand	该车型的车辆类型	
person_number	可乘人数	
min_response_time	最小响应时长		
fee_per_kilometer	每公里钱数	
fee_per_hour	每小时钱数	
fee	固定价格产品固定费用	
time_length	定价产品免费时长	
distance	固定价格产品包含里程(单位：米)	
```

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
