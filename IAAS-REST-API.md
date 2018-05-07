# IAAS 中后端测试验证 孙宏方


************
## 1.网络端口中后端验证

### 查询端口列表：<br/>
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/port?region=RegionOne<br />
二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    get<br/>
三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   无<br>
四，验证结果

```xml
{
    "data":[
        {
            "adminStateUp":true,
            "allowedAddressPairs":[

            ],
            "deviceId":"4b0d6721-e8cb-43f9-887c-1e71a12f4238",
            "deviceOwner":"network:router_gateway",
            "fixedIps":[
                {
                    "ipAddress":"172.168.1.41",
                    "subnetId":"33da7e2b-2df4-4297-b6fa-06d3983204a8"
                }
            ],
            "hostId":"os99",
            "id":"1ddbfd90-524c-4b43-962a-7015bf1e721d",
            "macAddress":"fa:16:3e:83:83:ce",
            "name":"",
            "networkId":"3086963b-177c-486c-8e2a-3a9cc711da91",
            "profile":{

            },
            "securityGroups":[

            ],
            "state":"ACTIVE",
            "tenantId":"",
            "vNicType":"normal",
            "vifDetails":{
                "port_filter":true
            },
            "vifType":"bridge"
        }
        ],
    "result":true,
    "message":""
	}
```

### 通过id查询端口：<br/>
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/port/1ddbfd90-524c-4b43-962a-7015bf1e721d?region=RegionOne<br />
二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    get<br/>
三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   无<br>
四，验证结果

```xml
{
    "data":[
        {
            "adminStateUp":true,
            "allowedAddressPairs":[

            ],
            "deviceId":"4b0d6721-e8cb-43f9-887c-1e71a12f4238",
            "deviceOwner":"network:router_gateway",
            "fixedIps":[
                {
                    "ipAddress":"172.168.1.41",
                    "subnetId":"33da7e2b-2df4-4297-b6fa-06d3983204a8"
                }
            ],
            "hostId":"os99",
            "id":"1ddbfd90-524c-4b43-962a-7015bf1e721d",
            "macAddress":"fa:16:3e:83:83:ce",
            "name":"11232111",
            "networkId":"3086963b-177c-486c-8e2a-3a9cc711da91",
            "profile":{

            },
            "securityGroups":[

            ],
            "state":"ACTIVE",
            "tenantId":"",
            "vNicType":"normal",
            "vifDetails":{
                "port_filter":true
            },
            "vifType":"bridge"
        }
    ],
    "result":true,
    "message":""
}
```
### 新增端口：<br/>
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/port<br />
二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    post<br/>
三，参数<br/>

```java   
{
    "portSecurityEnabled":true,
    "tenantId":"050688a31bd248a98cfea53e6d7f5c08",
    "name":"11232111",
    "networkId":"3086963b-177c-486c-8e2a-3a9cc711da91",
    "adminState":true,
    "region":"RegionOne"
}
```
<br>
四，验证结果

```xml
{
    "data":[
        {
            "adminStateUp":true,
            "allowedAddressPairs":[

            ],
            "deviceId":"4b0d6721-e8cb-43f9-887c-1e71a12f4238",
            "deviceOwner":"network:router_gateway",
            "fixedIps":[
                {
                    "ipAddress":"172.168.1.41",
                    "subnetId":"33da7e2b-2df4-4297-b6fa-06d3983204a8"
                }
            ],
            "hostId":"os99",
            "id":"1ddbfd90-524c-4b43-962a-7015bf1e721d",
            "macAddress":"fa:16:3e:83:83:ce",
            "name":"11232111",
            "networkId":"3086963b-177c-486c-8e2a-3a9cc711da91",
            "profile":{

            },
            "securityGroups":[

            ],
            "state":"ACTIVE",
            "tenantId":"",
            "vNicType":"normal",
            "vifDetails":{
                "port_filter":true
            },
            "vifType":"bridge"
        }
    ],
    "result":true,
    "message":""
}
```
### 根据id更新端口：<br/>
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/port/ba9fe29f-e5f6-491b-b0c8-d1d942be2f1c<br />
二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    put<br/>
三，参数<br/>

```xml   
{
    "name":"11232111",
    "region":"RegionOne"
}
```
<br>
四，验证结果

```xml
{
    "result":true,
    "message":"端口 id = ba9fe29f-e5f6-491b-b0c8-d1d942be2f1c修改成功"
}
```
************
## 2.用户中后端验证

### 用户新增
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/user<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    post<br/>
三，参数<br/>

```xml   
{
    "name":"tests",
    "description":"sunhongfang",
    "password":"123456",
    "email":"test@qq.com",
    "domainId":"default",
    "enabled":"true",
    "region":"RegionOne"
}    
```
<br>
四，验证结果

```xml
{
    "data":[
        {
            "id":"b2c6876c87514b2db69d451b98c166c8"
        }
    ],
    "result":true,
    "message":"资源添加成功"
}
```
### 用户列表更新
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/user<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    post<br/>
三，参数<br/>

```xml   
{
    "name":"tests111",
    "region":"RegionOne"
}   
```
<br>
四，验证结果

```xml
{
    {"result":true,"message":"资源修改成功"}
}
```
### 根据用户名查询用户
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/user/tests<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    get<br/>
三，参数<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
无
<br>
四，验证结果

```xml
{
    "data":[
        {
            "createTime":"2018-05-05 15:19:51",
            "description":"sunhongfang",
            "email":"test@qq.com",
            "enabled":true,
            "id":"b2c6876c87514b2db69d451b98c166c8",
            "isAdmin":false,
            "name":"tests",
            "password":"",
            "phone":"",
            "tableId":27,
            "tenantTableId":0,
            "updateTime":"2018-05-05 15:19:51"
        }
    ],
    "result":true,
    "message":""
}
```
### 查询用户列表
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/user<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    get<br/>
三，参数<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
无
<br>
四，验证结果

```xml
{
    "data":[
        {
            "createTime":"2018-03-23 09:57:33",
            "description":"admin",
            "email":"",
            "enabled":true,
            "id":"",
            "isAdmin":true,
            "name":"admin",
            "password":"EaR2bu2BbJ4=",
            "phone":"",
            "tableId":9,
            "tenantTableId":0,
            "updateTime":"2018-03-23 09:57:33"
        }
        ],
    "page_count":8,
    "total_count":8,
    "result":true,
    "message":""
}
```
************
## 3.租户中后端验证

### 租户新增
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/user<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    post<br/>
三，参数<br/>

```xml   
{
    "name":"tests",
    "description":"sunhongfang",
    "type":0,
    "personalInfo" : {"email" : "", "phone": ""},
    "enabled":"true",
    "region":"RegionOne"
}   
```
<br>
四，验证结果

```xml
{"data":[{"id":18}],"result":true,"message":"资源添加成功"}
```
### 租户更新
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/user<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    put<br/>
三，参数<br/>

```xml   
{
    "name":"tests111",
    "personalInfo" : {"email" : "", "phone": ""},
    "region":"RegionOne"
}   
```
<br>
四，验证结果

```xml
{"result":true,"message":"资源 id = 18修改成功"}
```
### 根据id查询租户
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  http://172.168.1.199:18082/api/v1/tenant/2<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    get<br/>
三，参数<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
无
<br>
四，验证结果

```xml
{
    "data":[
        {
            "createTime":"2018-04-26 17:46:22",
            "description":"",
            "enabled":true,
            "id":"",
            "name":"20180426",
            "personalInfo":{
                "email":"tydic@163.com",
                "phone":"010-88875411",
                "tenantId":2
            },
            "tableId":2,
            "type":0,
            "updateTime":"2018-04-26 17:46:22"
        }
    ],
    "result":true,
    "message":""
}
```
### 查询租户列表
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/tenant<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    get<br/>
三，参数<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
无
<br>
四，验证结果

```xml
{
    "data":[
        {
            "createTime":"2018-04-26 17:46:22",
            "description":"",
            "enabled":true,
            "name":"20180426",
            "tableId":2,
            "type":0,
            "updateTime":"2018-04-26 17:46:22"
        },
        {
            "createTime":"2018-04-26 17:59:12",
            "description":"",
            "enabled":true,
            "name":"2018042602",
            "tableId":5,
            "type":0,
            "updateTime":"2018-04-26 17:59:12"
        },
        {
            "createTime":"2018-04-26 18:15:35",
            "description":"",
            "enabled":true,
            "name":"2018042603",
            "tableId":6,
            "type":0,
            "updateTime":"2018-04-26 18:15:35"
        },
        {
            "createTime":"2018-04-26 18:37:52",
            "description":"",
            "enabled":true,
            "name":"2018042604",
            "tableId":7,
            "type":0,
            "updateTime":"2018-04-26 18:37:52"
        },
        {
            "createTime":"2018-04-27 12:15:57",
            "description":"",
            "enabled":true,
            "name":"2018042701",
            "tableId":8,
            "type":0,
            "updateTime":"2018-04-27 12:15:57"
        }
    ],
    "page_count":5,
    "total_count":5,
    "result":true,
    "message":""
}
```
