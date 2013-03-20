OAUTH2相关API
===============

* [请求用户授权Token](oauth2#authorize)
* [获取授权后的Access Token](oauth2#access-token)

## 请求用户授权(authorize)

```
GET /v2/oauth/authorize
```

参数

无

返回结果

```
{
}
```

## 获取授权后的Access Token

```
POST /v2/oauth/access_token
```

参数

|参数名|必选|类型|说明|
----|----|----|----
|client_id|yes|string|申请应用时分配的AppKey|
----|----|----|----
|client_secret|yes|string|申请应用时分配的AppSecret|
----|----|----|----
|grant_type|yes|string|请求类型，需要用户授权时填写authorization_code，不需要时填写client_credentials|

当grant_type为authorization_code时
|参数名|必选|类型|说明|
----|----|----|----
|code|yes|string|调用authorize接口获得的code值|
----|----|----|----
|redirect_url|yes|string|回调地址，需要与注册应用时的回调地址一致|


```
$params = array(                                                                  
    'client_id'=>'test',                                                          
    'client_secret'=>'test',                                                      
    'grant_type' => 'client_credentials',                                         
    //'code' => '3w4ePT7Pjnwh4WHJwCupiWqwWgPN2bBqOVM3qHEW',                       
    'redirect_uri' => 'http://zhengyun.yongche.org'                               
);
```

返回结果

```
{
    "access_token":"kxsxcMxFJXFTR5chUe8zOC7rytFd4YeiO2N3wOqC",
    "token_type":"bearer",
    "expires":1363751128,
    "expires_in":3600
}
```
