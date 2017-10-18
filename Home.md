# 群密协议

[TOC]

## 错误码

```
ERROR_NONE                // 0- 无错误
ERROR_UNKNOWN             // 1- 未知错误
ERROR_SERVER_BUSY         // 2- 服务器繁忙
ERROR_CLIENT_BUG          // 3- 客户端请求数据包异常
ERROR_OUT_OF_REACH        // 4- 未能到达，权限不够
ERROR_TOUCH_TOP           // 5- 已到达最大值
ERROR_NO_DATA             // 6- 无可用数据返回
ERROR_TIMEOUT             // 7- 已过期
ERROR_OUT                 // 8- 要求离开
ERROR_ACCOUNT             // 9- 注册帐号已存在
ERROR_IN_BLACKLIST        // 10- 在黑名单
ERROR_NOT_WHITELIST       // 11- 不在白名单
ERR_CID                   // 12- 账号异常
ERR_PKG                   // 13- 包体错误

ErrCode_PASSWD      = 100  //密码和账号不匹配
ErrCode_NET         = 101  //网络错误
ErrCode_SYS         = 102  //系统错误
ErrCode_TIMEOUT     = 103  //处理超时
ERRCode_CID_EXIST   = 104  //账号以存在
ERRCode_INSUF       = 105  //余额不足
ERRCode_CID_NOEXIST = 106  //账号不存在
ERRCode_CMD_ERROR   = 107  //命令字错误
ERRCode_TEL_NOEXIST = 108  //手机号码已经注册
ERRCode_TEL_NOEXIST = 109  //手机验证码错误
ERRCode_TEL_NOEXIST = 110  //手机号码非法
ERRCode_TEL_NOEXIST = 111  //手机号码与密码不匹配
```

    
## 命令字
    CMD_GET_REG_CODE       = 10000 //获取注册短信验证码
    CMD_GET_USER_TEL       = 10026 //通过手机号码获取用户简单信息
    CMD_RESET_PASSWD       = 10027 //重置密码
    CMD_GET_FILE           = 10028 //获取头像文件    
    CMD_REG                = 10001 //注册
    CMD_LOGIN              = 10002 //登录
    CMD_GET_INFO           = 10003 //获取用户信息
    CMD_SET_INFO           = 10004 //设置用户信息
    CMD_GET_GROUPS         = 10005 //获取群列表
    CMD_CREAT_GROUPS       = 10006 //创建群
    CMD_GET_GROUPS_INFO    = 10007 //获取群的详细信息
    CMD_GET_GROUPS_MEMBERS = 10008 //获取群的成员列表
    CMD_GROUPS_CREATE_ACT  = 10009 //创建活动
    CMD_GROUPS_SECRRT      = 10010 //设置秘书
    CMD_GROUPS_REQU        = 10011 //申请入群
    CMD_GROUPS_AGREY       = 10012 //同意入群
    CMD_GROUPS_QUIT        = 10013   //退出群
    CMD_GROUPS_CANCLE      = 10014   //注销群 -- 不做
    CMD_GROUPS_FIRE        = 10015   //驱逐出群
    CMD_SUB_PUNCHCARD      = 10016   //提交打卡
    CMD_CHECK_PUNCHCARD    = 10019   //申请检阅
    CMD_MY_SERIAL          = 10020   //获取个人流水
    CMD_GROUP_SERIAL       = 10021   //获取群流水
    CMD_GROUP_PLAYL        = 10023   //打赏
    CMD_GROUP_COMMENT      = 10024   //评论
    CMD_GROUP_Stampede     = 10025   //踩
    
## 基础数据结构
### 用户信息
>     _UserInfo_
>     {
>        "uid":11111
>        "nickname":""
>        "sex":0
>        "head":"fileid"
>        "age":33
>        "desc":"个人描述"
>     }
字段 | 类型 | 描述
---|---|---
uid | Int | 用户ID
nickname | String | 昵称
sex | Int | 0-女 1-男
head | String | 头像文件ID
age | Int | 年龄
desc | String | 个人信息描述

### 活动信息
>     _ActivityInfo_
>     {
>        "act_id": 100   
>        "title":""   
>        "start":"Date"
>        "duration": weeks
>        "commission":100
>        "attendance": 3
>        "contract":"长跑 5 km"
>        "contract_gold":20
>     }

字段 | 类型 | 描述
---|---|---
act_id | Int | 活动 id
title | String | 活动目标
start | String | 起始时间 YYYY-MM-DD
duration | Int | 持续时间
commission | Int | 佣金
attendance | Int | 每周出勤天数
contract | String | 每日契约内容
contract_gold | Int | 每日契约金


### 群基础信息

```
    _GroupBaseInfo_
    {
       "group_id": 100   
       "gtype" : 1
       "title":""   
       "createtime": 1
       "creater": 145441
       "annual_fee":100 
       "logo":"fjwsuwwewcc" 
       
       //以下字段为扩展信息，创建时不用携带
       "num":35
       "active_name":"新活动"
       "last_chat":{
           "sender":"nick_name",
            "send_time": 1457845122
            "message":"hello"
       }
    }
```


字段 | 类型 | 描述
---|---|---
group_id | Int | 群 id
gtype | Int | 群类型0-普通群 1-高级群 2-企业群 
title | String | 群名称
createtime | String | 创建时间 YYYY-MM-DD
annual_fee|Int| 年费
logo | string | 群头像文件id
num|Int| 成员数
active_name|string|最新的活动名称
last_chat|json| 最后聊天信息
sender|string|最后发送者的昵称
send_time|Int|最后发送的时间
message|string|最后发送的文本内容

### 群完整信息

```
_GroupInfo_
     {
        "group_id": 100   
        "gtype" : 1
        "title":""   
        "createtime": 1
        "creater": 145441
        "admin": _UserInfo_
        "annual_fee":100 
        "logo":"fjwsuwwewcc" 
        "bkimg":"fjwsuwwewccjuyy56544gh" 
        "secretary": [_UserInfo_]
        "member":[uid1,uid2]
        "activs":[_ActivityInfo_]
     }
```


字段 | 类型 | 描述
---|---|---
group_id | Int | 群 id
gtype | Int | 群类型0-普通群 1-高级群 2-企业群 
title | String | 群名称
createtime | String | 创建时间 YYYY-MM-DD
creater|Int| 创建者ID
annual_fee|Int| 年费
logo | string | 群头像文件id
admin | _UserInfo_ | 管理员信息
secretary | Array(_UserInfo_) | 秘书列表
member | Array(Int) | 群成员列表ID
activs | Array(_ActivityInfo_) | 群正在进行的活动列表

-----
## HTTP包头
```
HTTP 包头携带以下3个自定义内容
X-CMD  请求对应的命令字
X-UID  注册返回的证书ID， 注册前的请求可以为0
X-SID  登录成功后返回的session 信息， 登录前的请求可以忽略

```
## 包体
包体都是Json，不同请求的包体不一样

### 1 基础协议
#### 1.1 获取注册手机验证码 
##### URI
###### /qm/v1/user
###### X-CMD  = 10000 
##### 请求

```
{
    "tel":"+8613000000000"
    "type": 1/2
}
```

字段 | 类型 | 描述
---|---|---
tel | String | 注册的手机号码
type | Int | 获取验证码的作用1-注册 2-重置密码

##### 响应

```
{
    "errcode": 111,
    "errmsg": "..."
}
```


字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息

* 随后会通过短信通道下发短信
------

#### 1.1.2 手机号码获取用户信息 
##### URI
###### /qm/v1/user
###### X-CMD  = 10026 
##### 请求

```
{
    "tel":"+8613000000000"
}
```

字段 | 类型 | 描述
---|---|---
tel | String | 注册的手机号码

##### 响应

```
{
    "errcode": 111,
    "errmsg": "..."
    "user": _UserInfo_
    
}
```


字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息
user | _UserInfo_ | 返回的用户信息

------


#### 1.1.3 通过手机号码修改密码
##### URI
###### /qm/v1/user
###### X-CMD  = 10027 
##### 请求

```
{

    "tel":"+8613000000000"

    "newpasswdmd5":"2312312321312" 

    "vercode":"UyFC01"

}
```


字段 | 类型 | 描述
---|---|---
tel | String | 注册的手机号码
newpasswdmd5 | String | 新密码的MD5
vercode | String | 短信验证码

##### 响应
{
    "errcode": 111,
    "errmsg": "..."
}

字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息


------


#### 1.1.4  获取文件
##### URI
###### /qm/v1/file
###### X-CMD = 10028 
##### 请求

> {
>    
>    "fileid":"adasadasdasd",
> }

字段 | 类型 | 描述
---|---|---
fileid | String | 文件ID

##### 响应
> {
> 
>    "errcode": 111,
>
>    "errmsg": "...",
>
>    "url":"http://*******"
>    
> }

字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息
url | string | 下载地址


#### 1.2 注册
##### URI
###### /qm/v1/user
###### X-CMD = 10001 
##### 请求
```
{
   
    "tel":"+8613000000000",
   "passwdmd5":"6125a5e1fd92aa2a9753881c8288b606",
   "vercode":"UyFC01"
    "nick_name":"heelo tree"
    "labels":["跑步","长跑"]
 }
```


字段 | 类型 | 描述
---|---|---
tel | String | 注册的手机号码
passwdmd5 | String | 密码，做一次md5，小写
vercode | String | 短信验证码
nick_name|string|昵称
labels|Array<string>|感兴趣的标签
##### 响应

```
{
   "errcode": 111,
   "errmsg": "...",
    "uid":1212121
 }
```


字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息
uid | Int | 用户ID， errcode=0 才有意义

------
#### 1.3 登录
##### URI
###### /qm/v1/user
###### X-CMD= 10002 
##### 请求

```
{

    "tel":"+8613000000000"

    "passwdmd5":"6125a5e1fd92aa2a9753881c8288b606"
 
}
```


字段 | 类型 | 描述
---|---|---
tel | string | 手机号码
passwdmd5 | String | 密码，做一次md5，小写

##### 响应

```
{

   "errcode": 111,

   "errmsg": "..."

   "sid":“YhsT123JHskYdw6”
   
   "uid”:1245785

 }
```

字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息
sid | String | SessionID,后续请求都要携带
uid | Int | 用户ID

#### 1.4 批量获取用户信息
##### URI
###### /qm/v1/user
###### X-CMD = 10003 
##### 请求

```
{
   
    "duids":[1245788,112121] 

}
```


字段 | 类型 | 描述
---|---|---
duids | Atay(Int) | 要获取的用户信息的用户ID列表

##### 响应


```
{
    
     "errcode": 111,
     "errmsg": "..."
     "user_infos":[_UserInfo_]
}
```

字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息
userinfo | Array[_UserInfo_] |查询结果

------

#### 1.5 设置用户信息
##### URI
###### /qm/v1/user
###### X-CMD =  10004
##### 请求

```
{
    
     "user_info":_UserInfo_ //只携带更改的字段
 }
```

字段 | 类型 | 描述
---|---|---
userinfo | _UserInfo_ | 要设置的信息，只需要修改的字段

##### 响应

```
{
    
     "errcode": 111,
     "errmsg": "..."
}
```


字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息
------

#### 1.6 创建群
##### URI
###### /qm/v1/group
###### X-CMD = 10006
##### 请求

```
{
   
    "group_info":_GroupBaseInfo_,
    "active_info":_ActivityInfo_

}
```


字段 | 类型 | 描述
---|---|---
groupinfo | _GroupInfo_ | 要创建的群信息

##### 响应


```
{
    
     "errcode": 111,
     "errmsg": "..."
     "group_id": 10222
     "active_id": 10222
}
```


字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息
group_id|Int|创建的群id



------
#### 1.6.1 获取我的和推荐的群列表
##### URI
###### /qm/v1/group/
###### X-CMD = 10029
##### 请求
> {
> 
> }

字段 | 类型 | 描述
---|---|---
groupinfo | _GroupInfo_ | 要创建的群信息

##### 响应


```
{
    
   "errcode": 111,
   "errmsg": "..."
   "my_groups":[_GroupBaseInfo_],
   "recomm_groups":[_GroupBaseInfo_],
}
```

字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息
my_groups|Array<GroupBaseInfo_>|我的群信息列表
recomm_groups|Array<GroupBaseInfo_>|推荐的群信息列表

-----
#### 1.6.2 查找群列表
##### URI
###### /qm/v1/group/
###### X-CMD = 10030
##### 请求

```
{
   
    "key_words":"跑步",
}
```

字段 | 类型 | 描述
---|---|---
key_words | string | 查找的关键字

##### 响应


```
{
    "errcode": 111,
    "errmsg": "..."
    "groups":[_GroupBaseInfo_],
}
```

字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息
groups|Array<GroupBaseInfo_>|推荐的群信息列表

-----
#### 1.7 获取群的详细信息
##### URI
###### /qm/v1/group/
###### X-CMD = 10007
##### 请求

```
{
    
     "group_id":100002,
 
 }
```

字段 | 类型 | 描述
---|---|---
group_id | Int | 要查询的群信息

##### 响应


```
{
    
     "errcode": 111,
     "errmsg": "..."
     "group_info": _GroupInfo_
}
```

字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息
group_id|_GroupInfo_|返回的群详细信息

-----
#### 1.8 获取群的成员列表
##### URI
###### /qm/v1/group/members
##### CMD
###### X-CMD = 10008
##### 请求

```
{
    
     "group_id":100002,
 
 }
```


字段 | 类型 | 描述
---|---|---
group_id | Int | 要查询的群信息

##### 响应


```
{
    
     "errcode": 111,
     "errmsg": "..."
     "members": [
         {"uid":1220122,"last_update":145214578,"role":10},
         {"uid":1220122,"last_update":145214578，"role":5},.....]
}
```


字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息
members||uid列表，和最后更新的时间戳
uid|Int|用户id
last_update|Int|用户信息最后更新的时间戳
role|Int|角色 10-管理员  9-秘书 5-普通成员 4-游客
-----

#### 1.9 创建活动
##### URI
###### /qm/v1/active/
###### X-CMD = 10009
##### 请求

```
{
    
     "group_id":100001,
     "active_info":_ActivityInfo_
 
 }
```

字段 | 类型 | 描述
---|---|---
group_id | Int | 活动的目标群
active_info | _ActivityInfo_ | 活动的信息

##### 响应

```
{
    
     "errcode": 111,
     "errmsg": "..."
     "group_id": 10222
     "active_id": 10222
}
```


字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息
group_id|Int|创建的群id

-----

#### 1.10 设置秘书
##### URI
###### /qm/v1/group/
###### X-CMD = 10010
##### 请求
```
{
    
     "uid":100001
 
 }
```


字段 | 类型 | 描述
---|---|---
uid | Int | 要设置的目标用户id


##### 响应
```
{
    
     "errcode": 111,
     "errmsg": "..."
}
```


字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息

-----
#### 1.11 申请加入群
##### URI
###### /qm/v1/group/
###### X-CMD = 10011
##### 请求

```
{
    
     "group_id":100001
 
 }
```

字段 | 类型 | 描述
---|---|---
group_id | Int | 要加入的的目标群id

##### 响应
```
{
    
     "errcode": 111,
     "errmsg": "..."
}
```


字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息

-----
#### 1.12 同意加入群
##### URI
###### /qm/v1/group/
###### X-CMD = 10012
##### 请求

```
{
    
     "group_id":100001
     "uid":100001102
 
 }
```


==* 必须是管理员或者秘book发起==


字段 | 类型 | 描述
---|---|---
group_id | Int | 要加入的的目标群id
uid | Int | 申请人ID

##### 响应
```
{
    
     "errcode": 111,
     "errmsg": "..."
}
```


字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息


----
#### 1.13 退出群
##### URI
###### /qm/v1/group/
###### X-CMD = 10013
##### 请求

```
{
    
     "group_id":100001
 
 }
```


字段 | 类型 | 描述
---|---|---
group_id | Int | 要退出的目标群id


##### 响应

```
{
    
     "errcode": 111,
     "errmsg": "..."
}
```


字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息



#### 1.14 注销群
##### URI
###### /qm/v1/group/
###### X-CMD = 10014
##### 请求
==* 必须是管理员发起==

```
{
    
     "group_id":100001
 
 }
```



字段 | 类型 | 描述
---|---|---
group_id | Int | 要退出的目标群id


##### 响应

```
{
    
     "errcode": 111,
     "errmsg": "..."
}
```

字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息




#### 1.15 驱逐出群
##### URI
###### /qm/v1/group/disbind

##### CMD
###### CMD_CREAT_GROUPS = 10015
##### 请求
==* 必须是管理员，秘书发起==
> {
>    
>     "group_id":100001
>     "uid":1000015875
> 
> }



字段 | 类型 | 描述
---|---|---
group_id | Int | 目标群id
uid | Int | 目标用户id

##### 响应

>{
>    
>     "errcode": 111,
>     "errmsg": "..."
>}

字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息


#### 1.16 提交打卡
##### URI
###### /qm/v1/active/punchcard

##### CMD
###### CMD_CREAT_GROUPS = 10016
##### 请求
> {
>    
>     "act_id":100001,
>     "data":{
>     }
>     
>     "msgdata":{
>         "fileid":"1231231232131232133123"   
>     }
> 
> }

字段 | 类型 | 描述
---|---|---
act_id | Int | 活动id
msgdata | obj | 打卡数据，根据活动类型来定,该数据或通过IM通道


##### 响应
>{
>    
>     "errcode": 111,
>     "errmsg": "..."
>}

字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息




#### 1.17 申请检阅
##### URI
###### /qm/v1/active/check

##### CMD
###### CMD_ACTIVE_CHECK = 10019
##### 请求
> {
>    
>     "act_id":100001
>     "result": 0-不ok 1-通过 
>     "comm":"very good"
> 
> }



字段 | 类型 | 描述
---|---|---
act_id | Int | 活动id
data | obj | 打卡数据，根据活动类型来定


##### 响应
>{
>    
>     "errcode": 111,
>     "errmsg": "..."
>}

字段 | 类型 | 描述
---|---|---
errcode | Int | 错误码 0-成功 other-失败
errmsg | String | 错误信息


### 消息相关
#### 单聊时序
```
    sequenceDiagram
participant A as  ClientA
participant B as  Chat Server
participant C as  ClientB
A->>B: 30101
Note right of A: 用户A向B发消息，消息发到server
B-->>A:  
Note right of A: server 给A 的回执
B->>C: 
Note right of B: server 转发给B
C-->>B: 
Note right of B: B 给 Sever 的回执
B->>C: 30201 收到回执
```
#### 群聊时序
```
    sequenceDiagram
participant A as  群成员A
participant B as  群 Server
participant C as  群成员B
A->>B: 30102
Note right of A: 用户A向群发消息，消息发到群server
B-->>A:  
Note right of A: 群server 给A 的回执
B->>C: 
Note right of B: 群server 转发给B
C-->>B: 
Note right of B: B 给 群Sever 的回执
B->>C:  收到回执
```


#### 系统消息时序
```
    sequenceDiagram

participant B as  Server
participant C as  用户B

B->>C: 
Note right of B: server 给BPUSH 一条群消息
C-->>B: 
Note right of B: B 给 群Sever 的回执
B->>C:  收到回执
```
