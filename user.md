## 用户相关API

* [查询用户是否存在](user#exists)

查询用户是否存在(exists)
==========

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

