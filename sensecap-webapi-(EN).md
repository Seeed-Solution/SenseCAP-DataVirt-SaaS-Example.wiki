# sensecap-webapi
The sensecap-webapi is a Java based project framework for managing and receiving state and data information of controllers and sensors
# Environment
* JDK1.8+
* Maven3+
* Mysql5.7+
# Quick start
1. Please download the source code of the project and extract it to obtain the SQL script for database initialization, and execute it to the database [SQL file](https://github.com/Seeed-Solution/SenseCAP-DataVirt-SaaS-Example/blob/master/sensecap_webapi/src/main/resources/dbSenscap4WebApi.sql)
2. Decompress the source code, import the IDE, and compile with Maven
3. Configure [application.properties](https://github.com/Seeed-Solution/SenseCAP-DataVirt-SaaS-Example/blob/master/sensecap_webapi/src/main/resources/application.properties)
```
server.port=9001

#database connection string
spring.datasource.url=jdbc:mysql://host:port/dbSenscap4WebApi?useUnicode=true&characterEncoding=utf8&useSSL=false

#database user name
spring.datasource.username=username

#database password
spring.datasource.password=pwd

#database driver
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver


#switches API address
spring.dev.url=https://cn-api.coolkit.cn:8080

#switches API apikey
spring.dev.apikey=0f575df2-e7b5-4db3-b7c8-2f83caf60e81

#switches API authentication
spring.dev.at=481998354c0649219f46f51f86e9f235710551f8


#sensor's API url
spring.sensor.url=https://sensecap-openapi.seeed.cc/1.0

#sensor's MQTT Sever host address
spring.sensor.host=tcp://openstream.api.sensecap.seeed.cc

#sensor's MQTT ClientId
#If you need to deploy two computers for the same organization,
# make sure that this value is different between the two computers,
# you can change it to any random string
#spring.sensor.ClientId=random123
spring.sensor.ClientId=random

#sensor's API user's Organization Id
#Please log in to https://sensecap.seeed.cc/ with your account and get it.
#spring.sensor.OrganizationId=1
spring.sensor.OrganizationId=

#sensor's Access API Keys -> API ID
#Please log in to https://sensecap.seeed.cc/ with your account and get it.
#spring.sensor.APIID= 12345DFxxxxxx
spring.sensor.APIID=

#sensor's Access API Keys -> API key
#Please log in to https://sensecap.seeed.cc/ with your account and get it.
#spring.sensor.APIKey=12345ASDFxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
spring.sensor.APIKey=
```
![API Key](https://github.com/Seeed-Solution/SenseCAP-DataVirt-SaaS-Example/blob/master/image/accesskey.jpeg)

4. If the above configuration is correct, the project can be compiled, packaged and deployed