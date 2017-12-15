# JavaFramework接口文档

## 更新日志
|  版本   |  描述  |  作者  |     时间     |
| :---: | :--: | :--: | :--------: |
| 0.1.0 | 初始化  |  吴猛  | 2017-12-08 |

## 通用配置
- **实现协议**
> HTTP

- **接口地址**
> [http://tomcat-nas.wumeng.org:5005/jframe/api/](#)

- **请求体类型**
> GET请求：params名值对
> POST, PUT, PATCH, DELETE请求：JSON（请求头Content-Type设为application/json即可）

- **响应体类型**
> JSON

- **公共请求头**
|        名称        |  描述   |                    备注                    |
| :--------------: | :---: | :--------------------------------------: |
|  Authorization   |  令牌   |        String，格式形如Bearer {token}         |
| App-Version-Code | 应用版本号 |                   Int                    |
|     Platform     | 客户端平台 | Int，1为安卓，2为苹果，3为桌面web，4为移动web，5为windows桌面客户端 |
|   Client-Type    | 客户端类型 |              Int，1为后台，2为前台               |
|    Timestamp     | 请求时间  |                 UNIX时间戳                  |
|    Signature     |  签名   |      String，请求获取短信验证码等未鉴权接口时需要传此参数       |

- **公共响应头**
|      名称       |  描述  |        备注        |
| :-----------: | :--: | :--------------: |
| Authorization |  令牌  | 登录、注册接口返回此Header |

- **HTTP状态码**
| 状态码  |  描述  |
| :--: | :--: |
| 200  |  正常  |

## 接口描述
### 获取验证码
- **请求方式**
> POST

- **接口地址**
> [user/auth_code](#)

- **描述说明**
> 获取验证码

- **请求参数** 
| 参数名称  |  参数类型  | 是否必传 | 缺省值  | 描述说明 |
| :---: | :----: | :--: | :--: | :--: |
| phone | String |  Y   |      | 手机号码 |

- **响应参数**
|       参数名称        |   参数类型    | 描述说明  |
| :---------------: | :-------: | :---: |
|       code        |    Int    |  错误码  |
|        msg        |  String   | 错误信息  |
|       data        |  Object   | 响应数据  |
| data.auth_code_id |    Int    | 验证码ID |
|  data.auth_code   |    Int    |  验证码  |
|    data.phone     |  String   | 手机号码  |
|  data.valid_time  | Timestamp | 有效时间  |

- **请求示例**
```javascript
{
  "phone": "18777777777"
}
```

- **响应示例**
```javascript
{
  "code": 0,
  "msg": "Successful",
  "data": {
    "auth_code": 576864,
    "auth_code_id": 35,
    "phone": "18777777777",
    "valid_time": 1512715721
  }
}
```
### 注册
- **请求方式**
> POST

- **接口地址**
> [user/register](#)

- **描述说明**
> 注册

- **请求参数** 
|     参数名称     |  参数类型  |  是否必传  | 缺省值  | 描述说明  |
| :----------: | :----: | :----: | :--: | :---: |
| auth_code_id |  Int   |   Y    |      |  验证码  |
|  auth_code   |  Int   |   Y    |      | 验证码ID |
|  user_name   | String |   Y    |      |  用户名  |
|    phone     |  Int   | String |      | 手机号码  |
|  pass_word   |  Int   | String |      |  密码   |

- **响应参数**
|      参数名称      |   参数类型    | 描述说明 |
| :------------: | :-------: | :--: |
|      code      |    Int    | 错误码  |
|      msg       |  String   | 错误信息 |
|      data      |  Object   | 响应数据 |
|    data.id     |    Int    |  ID  |
| data.user_name |  String   | 用户名  |
|   data.phone   |  String   | 手机号码 |
|  data.avatar   |  String   |  头像  |
|  data.regtime  | Timestamp | 注册时间 |

- **请求示例**
```javascript
{
  "auth_code_id": 34,
  "auth_code": 498817,
  "user_name": "wumeng",
  "phone": "18777777777",
  "pass_word": "123456"
}
```

- **响应示例**
```javascript
{
  "code": 0,
  "msg": "Successful",
  "data": {
    "id": 9,
    "pass_word": "123456",
    "phone": "18777777777",
    "regtime": 1512701880,
    "user_name": "wumeng"
  }
}
```

- **备注**
> 令牌在响应头里返回
> 鉴权方式：无

### 登录
- **请求方式**
> POST

- **接口地址**
> [user/login](#)

- **描述说明**
> 登录

- **请求参数** 
|   参数名称    |  参数类型  | 是否必传 | 缺省值  | 描述说明 |
| :-------: | :----: | :--: | :--: | :--: |
| user_name | String |  Y   |      | 用户名  |
| pass_word | String |  Y   |      |  密码  |

- **响应参数**
|      参数名称      |   参数类型    | 描述说明 |
| :------------: | :-------: | :--: |
|      code      |    Int    | 错误码  |
|      msg       |  String   | 错误信息 |
|      data      |  Object   | 响应数据 |
|    data.id     |    Int    |  ID  |
| data.user_name |  String   | 用户名  |
|   data.phone   |  String   | 手机号码 |
|  data.avatar   |  String   |  头像  |
|  data.regtime  | Timestamp | 注册时间 |

- **请求示例**
```javascript
{
  "user_name": "wumeng",
  "pass_word": "123456"
}
```

- **响应示例**
```javascript
{
  "code": 0,
  "msg": "Successful",
  "data": {
    "id": 9,
    "pass_word": "123456",
    "phone": "18777777777",
    "regtime": 1512701880,
    "user_name": "wumeng"
  }
}
```

- **备注**
> 令牌在响应头里返回
> 鉴权方式：无

### 登出
- **请求方式**
> POST

- **接口地址**
> [user/logout](#)

- **描述说明**
> 登出

- **请求参数**
| 参数名称 | 参数类型 | 是否必传 | 缺省值  | 描述说明 |
| :--: | :--: | :--: | :--: | :--: |
|      |      |      |      |      |

- **响应参数**
| 参数名称 |  参数类型  | 描述说明 |
| :--: | :----: | :--: |
| code |  Int   | 错误码  |
| msg  | String | 错误信息 |
| data | Object | 响应数据 |

- **响应示例**
```javascript
{
    "code": 0,
    "msg": "Successful"
}
```

- **备注**
> 鉴权方式：令牌


### 发布帖子
- **请求方式**
> POST

- **接口地址**
> [posts/publish](#)

- **描述说明**
> 发布帖子

- **请求参数** 
|  参数名称   |  参数类型  | 是否必传 | 缺省值  | 描述说明 |
| :-----: | :----: | :--: | :--: | :--: |
|  title  | String |  Y   |      |  标题  |
| content | String |  Y   |      |  内容  |

- **响应参数**
|       参数名称        |   参数类型    | 描述说明  |
| :---------------: | :-------: | :---: |
|       code        |    Int    |  错误码  |
|        msg        |  String   | 错误信息  |
|       data        |  Object   | 响应数据  |
|      data.id      |    Int    | 帖子ID  |
|    data.title     |  String   | 帖子标题  |
|   data.content    |  String   | 帖子内容  |
| data.publish_time | Timestamp | 缩略图路径 |
|  data.publisher   |  Object   |  发布者  |

- **请求示例**
```javascript
{
  "title": "这是帖子标题 - 测试",
  "content": "这是帖子内容 - 测试"
}
```

- **响应示例**
```javascript
{
  "code": 0,
  "msg": "Successful",
  "data": {
    "content": "这是帖子内容 - 测试",
    "id": 6,
    "publish_time": 1512717133,
    "publisher": 9,
    "title": "这是帖子标题 - 测试"
  }
}
```

- **备注**
> 令牌在响应头里返回
> 鉴权方式：无


### 获取帖子列表
- **请求方式**
> GET

- **接口地址**
> [posts/list](#)

- **描述说明**
> 查询文件列表

- **请求参数**
|   参数名称    | 参数类型 | 是否必传 | 缺省值  | 描述说明 |
| :-------: | :--: | :--: | :--: | :--: |
| page_num  | Int  |  N   |  1   | 分页索引 |
| page_size | Int  |  N   | 100  | 分页容量 |

- **响应参数**
|          参数名称           |   参数类型    | 描述说明  |
| :---------------------: | :-------: | :---: |
|          code           |    Int    |  错误码  |
|           msg           |  String   | 错误信息  |
|          data           |  Object   | 响应数据  |
|       data.total        |    Int    | 记录总数  |
|       data.items        |   Array   | 记录数组  |
|      data.items.id      |    Int    | 帖子ID  |
|    data.items.title     |  String   | 帖子标题  |
|   data.items.content    |  String   | 帖子内容  |
| data.items.publish_time | Timestamp | 缩略图路径 |
|  data.items.publisher   |  Object   |  发布者  |

- **请求示例**
```javascript
api/posts/list?page_num=1&page_size=2
```

- **响应示例**
```javascript
{
  "code": 0,
  "msg": "Successful",
  "data": {
    "total": 5,
    "items": [
      {
        "content": "123456",
        "id": 1,
        "publish_time": 1512706883,
        "publisher": 9,
        "title": "wumeng"
      },
      {
        "content": "123456",
        "id": 2,
        "publish_time": 1512706961,
        "publisher": 9,
        "title": "wumeng"
      }
    ]
  }
}
```

- **备注**
> 鉴权方式：令牌

## 错误信息
| code | msg  |
| :--: | :--: |
|  0   | 请求成功 |