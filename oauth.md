
## OAuth2.0概述

一部分API的访问需要获得易到用户的授权方可访问，另一部分接口可利用AppId和AppSecret访问。

简单的说就是部分公共信息例如车型，服务价格的只读API，不需要用户的授权；涉及写操作的则无一例外需要获得用户的授权。

关于OAuth2.0协议授权流程查看[OAuth2.0授权流程](http://www.sinaimg.cn/blog/developer/wiki/oAuth2_01.gif)，其中

* Client: 指第三方应用
* Resource Owner指用户
* Authorization Server是我们的授权服务器
* Resource Server是API服务器

开发者可以先浏览OAuth2.0的接口文档，熟悉OAuth2的接口及参数的含义，然后我们根据应用场景各自说明如何使用OAuth2.0。

接口文档请参考[OAUTH2](oauth2)

## 应用场景

开发者需要根据各自的应用场景，选择适用的OAuth2.0授权流程：

### 需要用户授权时

1. 引导需要授权的用户到如下地址
```
https://open.yongche.com/v2/oauth/authorize?client_id=YOUR_CLIENT_ID&response_type=code&redirect_uri=YOUR_REGISTERED_REDIRECT_URI
```
1. 如果用户同意授权,页面跳转至 YOUR_REGISTERED_REDIRECT_URI/?code=CODE
1. 换取Access Token，调用[oauth/access_token接口](oauth2#access-token)，获得access_token
```
{ "access_token":"SlAV32hkKG", "remind_in ":3600, "expires_in":3600 }
```
1. 使用获得的OAuth2.0 Access Token调用API

### 不需要用户授权时

#### 服务器与服务器之间通讯或开发者调试时

1. 使用Basic Auth方式调用API即可，也就是把AppId和AppSecret放进去

__注意这种方式仅限于服务器与服务器之间通讯的场景，不要把AppSecret暴露给用户。__

#### 手机客户端或者javascript客户端

1. 换取Access Token，调用[oauth/access_token接口](oauth2#access-token)，获得access_token，注意grant_type为client_credentials
1. 使用获得的OAuth2.0 Access Token调用API

## 使用OAuth2.0调用API

使用OAuth2.0调用API接口的方式：

1. 直接使用参数传递参数名为 access_token https://open.yongche.com/v2/priceNew/bj?access_token=abcd

其它接口参数正常传递即可。

## 授权有效期

程序一定要具备足够的健壮性，调用接口时判断接口的返回值，如果用户的access_token失效，需要引导用户重新授权。失效原因有以下几个：

1. 用户取消了对应用的授权
1. access_token自然过期
1. 用户修改了密码，冻结了对应用的授权
1. 发现用户帐号被盗，冻结了用户对应用的授权

## OAuth2.0错误码

易到OAuth2.0实现中，授权服务器在接收到验证授权请求时，会按照OAuth2.0协议对本请求的请求头部、请求参数进行检验，若请求不合法或验证未通过，授权服务器会返回相应的错误信息，包含以下几个参数：

* error: 错误码
* error_code: 错误的内部编号
* error_description: 错误的描述信息
* error_url: 可读的网页URI，带有关于错误的信息，用于为终端用户提供与错误有关的额外信息。

例如:

```
{
"error":"unsupported_response_type",
"error_code":21329
"error_description":"不支持的 ResponseType."
}
```
