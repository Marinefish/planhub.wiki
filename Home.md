# 客户端接口wiki
### 1.plan相关接口

- 1.1 [GET] {host}/v01/plan/collections 获取用户计划列表
- 1.2 [GET] {host}/v01/plan/details/{planId} 获取计划详情
- 1.3 [POST] {host}/v01/plan/creation/overview 新建计划概述
- 1.4 [POST] {host}/v01/plan/creation/planNode 新建计划节点
- 1.5 [PATCh] {host}/v01/plan/modification/overview 修改计划概述
- 1.6 [PATCh] {host}/v01/plan/modification/planNode 修改计划节点

### 2.task相关接口

- 1.1 [GET] {host}/v01/task/todo/collections 获取用户待做任务列表
- 1.2 [GET] {host}/v01/task/details/{takId} 获取任务详情
- 1.3 [GET] {host}/v01/task/done/collections 获取用户已完成的任务列表
- 1.4 [POST] {host}/v01/task/creation 新建任务
- 1.5 [POST] {host}/v01/trigger/task/done  用户完成任务触发
- 1.6 [PATCh] {host}/v01/task/modification 修改任务

### 3.user相关接口

- 1.1 [GET] {host}/v01/user/details/{uid} 获取用户信息详情
- 1.2 [POST] {host}/v01/user/register 注册新用户
- 1.3 [PATCh] {host}/v01/user/modification 修改用户信息 获取用户已完成的任务列表


> 1.1 [GET] {host}/plan/collections 获取用户计划列表        

```
header:{
Authon:tockenInfo,
Accept:json,
ContentType:,
version:xxx
}
请求成功返回：200 OK 
plans:[{
    
},
……
]
请求失败返回： 400 {error:xxx,describe:xxxx}
```


> 1.2[GET] {host}/plan/details/{planId} 获取计划详情


```
planId ：计划id

header:{
Authon:tockenInfo
Accept:json
ContentType:
version：xxx
}
请求成功返回：200 OK 
plan:{
}
请求失败返回： 400 {error:xxx,describe:xxxx}
```
