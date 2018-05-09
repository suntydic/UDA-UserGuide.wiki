# IAAS 中后端测试验证


************
## 1.网络端口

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
### 根据id删除端口：<br/>
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/port/ba9fe29f-e5f6-491b-b0c8-d1d942be2f1c<br />
二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    delete<br/>
三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
无
<br>
四，验证结果

```xml
{
    "result":true,
    "message":"端口id = 1ddbfd90-524c-4b43-962a-7015bf1e721d ，删除成功"
}
```
************
## 2.用户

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
            "createTime":"2018-04-02 15:41:33",
            "description":"junitRegistService",
            "email":"wcy@tydic.com",
            "enabled":true,
            "id":"406a84892b9e427ca670f7b2e137e0e8",
            "isAdmin":false,
            "name":"wcy1",
            "password":"PREGThtCtAg=",
            "phone":"1390000001",
            "tableId":21,
            "tenantTableId":28,
            "updateTime":"2018-04-02 15:41:33"
        }
        ],
    "page_count":8,
    "total_count":8,
    "result":true,
    "message":""
}
```
### 根据用户id删除用户
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/user/b2c6876c87514b2db69d451b98c166c8?region=RegionOne<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    delete<br/>
三，参数<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
无
<br>
四，验证结果

```xml
{
    "result":true,
    "message":"用户id = b2c6876c87514b2db69d451b98c166c8 ，删除成功"
}
```
************
## 3.租户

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
### 根据id删除租户
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  http://172.168.1.199:18082/api/v1/tenant/18<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   delete<br/>
三，参数<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
无
<br>
四，验证结果

```xml
{"result":true,"message":"资源 id = 18 ，删除成功"}
```
************
## 4.角色

### 角色-项目－用户绑定关联
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/role<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    post<br/>
三，参数<br/>

```xml   
{
    "projectId":"d297580288b14feb8fbb536af736ada5",
    "roleId":"889ab45c79c34dfead94174c388b6334",
    "userid":"80e6ea96c19b4b73bdfda52adcb3295b",
    "region":"RegionOne"
} 
```
<br>
四，验证结果

```xml
{
    "result":true,
    "message":"资源添加成功"
}
```
************
## 5.项目

### 项目新增
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/project<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    post<br/>
三，参数<br/>

```xml   
{
    "name":"tests",
    "description" : "suntest2ss",
    "domainId":"default",
    "enabled" : true,
    "region":"RegionOne"
} 
```
<br>
四，验证结果

```xml
{
    "data":[
        {
            "id":"d297580288b14feb8fbb536af736ada5"
        }
    ],
    "result":true,
    "message":"资源添加成功"
}
```
### 项目更新
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/project/d297580288b14feb8fbb536af736ada5 <br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    put<br/>
三，参数<br/>

```xml   
{
    "name":"tests12111",
    "description" : "suntest2ss",
    "domainId":"default",
    "enabled" : true,
    "region":"RegionOne"
} 
```
<br>
四，验证结果

```xml
{
    "result":true,
    "message":"资源 id = d297580288b14feb8fbb536af736ada5修改成功"
}
```
### 根据id查询项目
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  http://172.168.1.199:18082/api/v1/project/d297580288b14feb8fbb536af736ada5?region=RegionOne<br />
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
            "description":"suntest2ss",
            "domain":"",
            "domainId":"default",
            "enabled":true,
            "extra":{

            },
            "id":"d297580288b14feb8fbb536af736ada5",
            "links":{
                "self":"http://os99:5000/v3/projects/d297580288b14feb8fbb536af736ada5"
            },
            "name":"tests",
            "parentId":"default",
            "parents":"",
            "subtree":""
        }
    ],
    "result":true,
    "message":""
}
```
### 查询项目列表
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    http://172.168.1.199:18082/api/v1/project<br />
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
            "createTime":"2018-04-26 18:53:27",
            "description":"junitProjectDesc",
            "enabled":true,
            "id":"2a5d4ea96ace45b0992b784701ac488a",
            "name":"project-4a9725de608742c3a6183ea558af08e5",
            "region":"RegionOne",
            "tableId":21,
            "tenantTableId":7,
            "type":0,
            "updateTime":"2018-04-26 18:53:27"
        },
        {
            "createTime":"2018-04-27 12:20:19",
            "description":"junitProjectDesc",
            "enabled":true,
            "id":"8306b802affd4c4da6424db79631f5bb",
            "name":"project-c285de2045af4279a6d018ee79c47e88",
            "region":"RegionOne",
            "tableId":22,
            "tenantTableId":8,
            "type":0,
            "updateTime":"2018-04-27 12:20:19"
        }
    ],
    "page_count":2,
    "total_count":2,
    "result":true,
    "message":""
}


```

### 根据id删除项目
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  http://172.168.1.199:18082/api/v1/project/d297580288b14feb8fbb536af736ada5<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    delete<br/>
三，参数<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
无
<br>
四，验证结果

```xml
{
    "result":true,
    "message":"资源 id = d297580288b14feb8fbb536af736ada5 ，删除成功"
}
```
************
## 6.区域

### 区域新增
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://172.168.1.199:18082/api/v1/region<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    post<br/>
三，参数<br/>

```xml   
{
    "id":"12345",
    "name" : "suntest2ss111",
    "description":"sdfsfddd",
    "region":"RegionOne"
} 
```
<br>
四，验证结果

```xml
{"data":[{"id":"12345"}],"result":true,"message":"资源添加成功"}
```
### 区域更新
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  http://127.0.0.1:18082/api/v1/region/2222<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    put<br/>
三，参数<br/>

```xml   
{
    "name" : "sunhf-region13",
    "description":"sunhf-region"
} 
```
<br>
四，验证结果

```xml
{"result":true,"message":"资源修改成功"}
```
### 根据id查询区域
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  http://127.0.0.1:18082/api/v1/region/12345<br />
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
            "createTime":"2018-05-07 17:28:56",
            "description":"sdfsfddd",
            "enabled":true,
            "id":"12345",
            "isTenant":true,
            "name":"suntest2ss111",
            "tableId":3,
            "updateTime":"2018-05-07 17:28:56"
        }
    ],
    "result":true,
    "message":""
}
```
### 查询区域列表
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    http://172.168.1.199:18082/api/v1/region<br />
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
            "createTime":"2018-03-22 18:06:02",
            "description":"RegionOne",
            "enabled":true,
            "id":"RegionOne",
            "isTenant":true,
            "name":"RegionOne",
            "tableId":1,
            "updateTime":"2018-03-22 18:06:02"
        }
    ],
    "page_count":1,
    "total_count":1,
    "result":true,
    "message":""
}
```

### 根据id删除区域
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  http://127.0.0.1:18082/api/v1/region/12345<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    delete<br/>
三，参数<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
无
<br>
四，验证结果

```xml
{"result":true,"message":"区域id = 12345 ，删除成功"}
```
************
## 7.路由

### 路由新增
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://127.0.0.1:18082/api/v1/router<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    post<br/>
三，参数<br/>

```xml   
{
    "name":"testName",
    "externalGateway":"3086963b-177c-486c-8e2a-3a9cc711da91",
    "region":"RegionOne"
}
```
<br>
四，验证结果

```xml
{"result":true,"message":"资源添加成功"}
```
### 路由更新
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
 http://127.0.0.1:18082/api/v1/router/342e1f2b-d876-4d00-a167-61a2e70cc352<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    put<br/>
三，参数<br/>

```xml   
{
    "name":"testName1234",
    "region":"RegionOne"
}
```
<br>
四，验证结果

```xml
{"result":true,"message":"资源修改成功"}
```
### 根据id查询路由
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  http://127.0.0.1:18082/api/v1/router/342e1f2b-d876-4d00-a167-61a2e70cc352<br />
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
            "adminStateUp":true,
            "distributed":false,
            "externalGatewayInfo":{
                "enableSnat":true,
                "networkId":"3086963b-177c-486c-8e2a-3a9cc711da91"
            },
            "id":"342e1f2b-d876-4d00-a167-61a2e70cc352",
            "name":"testName",
            "routes":[

            ],
            "status":"ACTIVE",
            "tenantId":"050688a31bd248a98cfea53e6d7f5c08"
        }
    ],
    "result":true,
    "message":""
}
```
### 查询路由列表
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    http://127.0.0.1:18082/api/v1/router?region=RegionOne<br />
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
            "adminStateUp":true,
            "distributed":false,
            "externalGatewayInfo":{
                "enableSnat":true,
                "networkId":"3086963b-177c-486c-8e2a-3a9cc711da91"
            },
            "id":"12700ed2-f5c1-4c17-a735-f471a4f6c752",
            "name":"net_10.2",
            "routes":[

            ],
            "status":"ACTIVE",
            "tenantId":"050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "adminStateUp":true,
            "distributed":false,
            "externalGatewayInfo":{
                "enableSnat":true,
                "networkId":"3086963b-177c-486c-8e2a-3a9cc711da91"
            },
            "id":"342e1f2b-d876-4d00-a167-61a2e70cc352",
            "name":"testName",
            "routes":[

            ],
            "status":"ACTIVE",
            "tenantId":"050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "adminStateUp":true,
            "distributed":false,
            "externalGatewayInfo":{
                "enableSnat":true,
                "networkId":"3086963b-177c-486c-8e2a-3a9cc711da91"
            },
            "id":"4b0d6721-e8cb-43f9-887c-1e71a12f4238",
            "name":"router",
            "routes":[

            ],
            "status":"ACTIVE",
            "tenantId":"050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "adminStateUp":true,
            "distributed":false,
            "externalGatewayInfo":{
                "enableSnat":true,
                "networkId":"3086963b-177c-486c-8e2a-3a9cc711da91"
            },
            "id":"72220810-ac8b-4989-9b5e-f03dabd94307",
            "name":"net_10.3",
            "routes":[

            ],
            "status":"ACTIVE",
            "tenantId":"050688a31bd248a98cfea53e6d7f5c08"
        }
    ],
    "page_count":4,
    "total_count":4,
    "result":true,
    "message":""
}

```

### 根据id删除路由
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://127.0.0.1:18082/api/v1/router/342e1f2b-d876-4d00-a167-61a2e70cc352<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    delete<br/>
三，参数<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
无
<br>
四，验证结果

```xml
{"result":true,"message":"路由id = 342e1f2b-d876-4d00-a167-61a2e70cc352 ，删除成功"}
```

************
## 7.规格

### 规格新增
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://127.0.0.1:18082/api/v1/flavor<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    post<br/>
三，参数<br/>

```xml   
{
    "disk":1,
    "name":"1123211122ww",
    "ram":100,
    "vcpus":2,
    "region":"RegionOne"
}
```
<br>
四，验证结果

```xml		
{
    "data":[
        {
            "id":"ac486937-7509-4a70-86b3-48ba1e445180"
        }
    ],
    "result":true,
    "message":"规格添加成功"
}
```


### 根据id删除规格
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://127.0.0.1:18082/api/v1/flavor/ac486937-7509-4a70-86b3-48ba1e445180?region=RegionOne<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    delete<br/>
三，参数<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
无
<br>
四，验证结果

```xml
{
    "result":true,
    "message":"规格id = ac486937-7509-4a70-86b3-48ba1e445180 ，删除成功"
}
```