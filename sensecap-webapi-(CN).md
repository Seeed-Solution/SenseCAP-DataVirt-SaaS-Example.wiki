**Sensecap-webapi** 是基于Java开发的一个项目框架，用于管理和接收控制器及传感器的状态和数据信息

# 环境
*  JDK1.8+
*  Maven3+
*  Mysql5.7+

# 快速开始 
1. 请下载项目源码并解压,获取数据库初始化SQL脚本,执行即可
[数据库SQL文件](https://github.com/Seeed-Solution/SenseCAP-DataVirt-SaaS-Example/blob/master/sensecap_webapi/src/main/resources/dbSenscap4WebApi.sql)

2. 解压源码,导入IDE,使用maven进行编译即可
3. 配置[application.properties](https://github.com/Seeed-Solution/SenseCAP-DataVirt-SaaS-Example/blob/master/sensecap_webapi/src/main/resources/application.properties)
```
#默认端口
server.port=9001

#JDBC连接
spring.datasource.url=jdbc:mysql://host:port/dbSenscap4WebApi?useUnicode=true&characterEncoding=utf8&useSSL=false
spring.datasource.username=username
spring.datasource.password=pwd
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver


#switches API地址、apikey、authentication
spring.dev.url=https://cn-api.coolkit.cn:8080
spring.dev.apikey=0f575df2-e7b5-4db3-b7c8-2f83caf60e81
spring.dev.at=481998354c0649219f46f51f86e9f235710551f8


#sensor'sAPI 地址
spring.sensor.url=https://sensecap-openapi.seeed.cc/1.0


#MQTT登录信息，多客户端需保持ClientId唯一
spring.sensor.host=tcp://openstream.api.sensecap.seeed.cc
spring.sensor.ClientId=random

#登录https://sensecap.seeed.cc/ 获取组织ID、秘钥ID、API访问密钥
spring.sensor.OrganizationId=
spring.sensor.APIID=
spring.sensor.APIKey=

```

![秘钥获取](https://github.com/Seeed-Solution/SenseCAP-DataVirt-SaaS-Example/blob/master/image/accesskey.jpeg)

4. 如果已经正确进行上述配置，可将项目[编译打包](https://github.com/Seeed-Solution/SenseCAP-DataVirt-SaaS-Example/blob/master/sensecap_webapi/README.md)部署

## 接口说明
##### 请求地址
```
本地：http://127.0.0.1:9001
服务器：修改为自己部署地址 
```

##### 正常返回
```
{
    "code": 0,
    "msg": "success",
    "data": []
}
```

### 1. 获取控制器开关列表  GET
/dev/list

  
#### 请求参数
参数 |必选 |类型 |说明
--- |--- |--- |---
无 | 
#### 响应参数类型说明
参数 |类型 |说明
--- |--- |---
id	|int |
devId |string 
openOutlet |int |
closeOutlet |int |
name  |string  |
onOff  |int  |
online  |boolean  |是否在线
isuse  |boolean  |是否使用 
#### 响应数据
```json
{
    "code": 0,
    "msg": "success",
    "data": [
        {
            "id": 5,
            "devId": "10002dfebf",
            "openOutlet": 0,
            "closeOutlet": -1,
            "name": "灌溉水泵",
            "onOff": 0,
            "online": false,
            "isuse": true
        },
        {
            "id": 6,
            "devId": "10002dfebf",
            "openOutlet": 1,
            "closeOutlet": -1,
            "name": "通风风机",
            "onOff": 0,
            "online": false,
            "isuse": true
        },
        ...
    ]
}
```