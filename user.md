# 用户相关API

* [查询用户是否存在](user#exists)

## 查询用户是否存在(exists)

```
GET /v2/user/exists
```

输入参数

|phone_md5| 手机号的md5|
----|----

返回结果

```
{
    "code" : 200,
    "msg" : "ok",
    "result" : "true"
}
```

字段说明

|字段|说明|
----|----
|result|查询结果，true表示已注册，false表示未注册|
