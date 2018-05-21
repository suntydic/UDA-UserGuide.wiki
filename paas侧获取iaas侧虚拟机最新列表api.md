## 26.paas接口api
************
### paas虚拟机查询接口api
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://127.0.0.1:18082/api/v1/passInterface?region=RegionOne<br />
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
	"data": [{
		"coreCount": 1,
		"crtDate": "2018-05-18 19:03:05",
		"hostId": "823c7293-56c6-4432-8576-0a30c9abefba",
		"hostIp": "172.168.1.44",
		"hostName": "host-wcy01",
		"hostState": "deleted",
		"memSize": 256,
		"productId": "m1.nano",
		"sshPassword": "AYiK9Y7310Tkcc69TIR0SQ==",
		"sshPort": 22,
		"sshUser": "root",
		"storeSize": 3
	}],
	"total_count": 1
}
```