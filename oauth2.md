OAUTH2相关API
===============

* [请求用户授权Token](oauth2#authorize)
* [获取授权后的Access Token](oauth2#access-token)

## 请求用户授权(authorize)

```
GET /v2/oauth/authorize
```

参数

|参数名|必选|类型|说明|
----|----|----|----
|client_id|yes|string|申请应用时分配的AppKey|
|response_type|yes|string|请求类型，填写code|
|response_uri|yes|string|回调uri|

返回结果

```
{
}
```

## 获取授权后的Access Token

```
POST /v2/oauth/access_token
```

输入参数

|参数名|必选|类型|说明|
----|----|----|----
|client_id|yes|string|申请应用时分配的AppKey|
|client_secret|yes|string|申请应用时分配的AppSecret|
|grant_type|yes|string|请求类型，需要用户授权时填写authorization_code，不需要时填写client_credentials,刷新token填写refresh_token|

当grant_type为authorization_code时

|参数名|必选|类型|说明|
----|----|----|----
|code|yes|string|调用authorize接口获得的code值|
|redirect_uri|yes|string|回调地址，需要与注册应用时的回调地址一致|

以php的请求代码为例

```
$params = array(                                                                  
    "client_id"     => "test",
    "client_secret" => "test",
    "grant_type"    => "authorization_code",
    "code"          => "thisiscode",
    "redirect_uri"  => "http://redirect-uri",
);
```

返回结果

```
{
    "access_token":"kxsxcMxFJXFTR5chUe8zOC7rytFd4YeiO2N3wOqC",
    "refresh_token":"ssfsdfxsxcMxFJXFTR5chUe8zOC7rytFd4YeiO2",
    "token_type":"bearer",
    "expires":1363751128,
    "expires_in":3600
}
```

当grant_type为refresh_token时

|参数名|必选|类型|说明|
----|----|----|----
|refresh_token|yes|string|refresh_token|

以php的请求代码为例

```
$params = array(                                                                  
    "client_id"     => "test",
    "client_secret" => "test",
    "grant_type"    => "refresh_token",
    "refresh_token"          => "*****",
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