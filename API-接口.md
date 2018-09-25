# koa-mongoDB 接口文档

## 目录：

[1.创建文章](#1创建文章)<br/>
[2.文章列表](#2文章列表)<br/>
[3.用户列表](#3用户列表)<br/>
[4.创建评论](#4创建评论)<br/>
[5.创建标签](#5创建标签)<br/>
[6.更新文章](#6更新文章)<br/>
[7.更新标签](#7更新标签)<br/>

## 接口列表：

### 1.创建文章

示例接口
``` http://localhost:12345/api/createArticle```

#### 请求方式 ```POST```

#### 参数类型: param

|参数|是否必选|类型|说明|
|:-----|:-------:|:-----|:-----|
|content      |Y       |String   |内容 |
|title        |Y       |String   |标题 |
|oneNumber    |Y       |String   |查看人数 |
|file         |Y       |fromData |图片 |
|desc         |Y       |String   |描述 |
|tag          |Y        |Array    |标签 |
|userId       |Y        |string   |用户ID|

### 2.文章列表

示例接口
``` http://localhost:12345/api/articlelist```

#### 请求方式 ```GET```

#### 参数类型：param

|参数|是否必选|类型|说明|
|:-----|:-------:|:-----|:-----|
|userId      |N      |String   |用户ID|

### 3.用户列表

#### 请求方式 ```GET```

#### 参数类型：param

|参数|是否必选|类型|说明|
|:-----|:-------:|:-----|:-----|
|userId      |N      |String   |用户ID|

### 4.创建评论

#### 请求方式 ```POST```

#### 参数类型：param

|参数|是否必选|类型|说明|
|:-----|:-------:|:-----|:-----|
|articleId      |Y      |String   |文章ID|
|avatarURL      |N      |String   |头像|
|content        |Y      |String   |评论内容|

### 5.创建标签

#### 请求方式 ```POST```

#### 参数类型：param

|参数|是否必选|类型|说明|
|:-----|:-------:|:-----|:-----|
|content      |Y      |String   |评论内容|

### 6.更新文章

#### 请求方式 ```PUT```

#### 参数类型：param

|参数|是否必选|类型|说明|
|:-----|:-------:|:-----|:-----|
|content      |Y      |String   |文章内容|
|title      |Y      |String   |文章标题|
|file      |N      |fromData  |图片|
|desc      |Y      |String   |文章描述|
|tag       |Y      |String   |文章标签|


### 7.更新标签
