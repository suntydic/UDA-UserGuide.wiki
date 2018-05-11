## 1.开通服务
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/regist

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;post<br/>

三，参数<br/>

```xml
{
    "tenant": {
        "name": "2018042701",
        "description": "",
        "enabled": true,
        "type": 0,
        "personalInfo": {
            "email": "tydic@163.com",
            "phone": "010-88875411"
        }
    },
    "user": {
        "name": "2018042701",
        "description": "",
        "password": "12345678",
        "email": "aaa@163.com",
        "phone": "13911111111",
        "enabled": true
    },
    "region": "RegionOne"
}
```
四，验证结果

```xml
{
    "data": [
        {
            "id": 8
        }
    ],
    "result": true,
    "message": "资源添加成功"
}
```
************

## 2.密钥 增删查

### 增
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/keypair

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;post<br/>

三，参数<br/>

```xml
{
    "name": "mykey1",
    "region": "RegionOne"
}
```
四，验证结果

```xml
{
    "data": [
        {
            "fingerprint": "7d:65:16:4f:ce:26:5a:c7:0d:7c:f3:81:ed:1b:0f:20",
            "name": "mykey1",
            "privateKey": "-----BEGIN RSA PRIVATE KEY-----\nMIIEogIBAAKCAQEAu1kAsiWKbzCT/TYLSqioMlKgMJz/9+zph6asLWr3yjkSlR4I\nGFAjCbwRK4uD/LA5NKpXi6akjZrAdscLO7fapSIIX/hhfmFXP371Jba2oXAD8LSW\n4+pIsQQu/QGEpdWEudhtwfhlJ3wJNvM0Sx9HKmOMZh/jCPPAwsL1pPx058bRkoWO\nmZov/WsNwgjxwteT1P2I8SOgOVOBQX14T26uCDJYaRlbgYZ5EeDHF864dDMT/ssv\n4hPVOUpyOarzoVPkDuIo4kdNUsoUrjiPCrpL9p9JutepnqxaYLRFX+uK0uve67jt\n3k6XpwOmuABTMuyG9dgkbX8QOsIaGmpNfdxHQwIDAQABAoIBADx15rGXR+vGQ5wt\n+srnTxCeda/6mujJ/juW4G3v3XPXo1WYUYh3JDeaB/iDl97OiEekyYf6CZThYkdy\nyP9GwDsWlplSMTR1+ZA2SqsXIi1LVxoxTZjUHQ1zii6AdOyH0cOgQxucLBjoAJlJ\nN5Ee0PqvEbpLhBt5frXb8SaDir7Zb5nEh05GdiTt6xrONtbU8CAVL2gckgk4DeSZ\nH5kjWXIPOeGVVpNmPJXRn11yYt4pV2pOB+cjys6U7Cj4N8ABi3IYTYXQ3WAoCXJt\ntsPi/hCmoisf8wFNrnth2JCw6/X6aVbC1fXcHrq7P1+W/fmfRoyuemg7wmKowW+j\nLzLpBgECgYEA3941hEj47uCBomYGsZo1Lp5l0pDZPXJip9k8GW+j0Y0ved3HpeQT\nVYQCdRJMeXK6gY2z4ifUI2m8TCqq5vvbiAG/IAKRkSITqMADJQt0MCPLwu8cgzOx\nzQRpziVRr9aA1FhzNSQdJjnlG1zd8Z64VPXPVuj/twuuybtjHFWH1oECgYEA1jzk\nkVyj0LjujRKLrxds1encisMC357Z6SimBnaY1yM/uqJHIOubkQWyGikfLtoz+LmZ\nzoAIPA7vaFdtEt14zU0GYIFqN0BoEKLoWG1NZVkAwu532aOXz2lPkwNjgB9SVUqS\n0MHqHnqtFHwBH+Uj8xuxFXq9VnF9DbKQAXdwY8MCgYB4K+Q2eqWGNWXhMztsowbh\nW431FmRHI9vplic40ED0AAH4PSEq39+xDAf1qDj9CKUtXk+tmwu5Zsz5Zf4PuCsE\nO0vJdxeE/PHoqAoIHLnmDZEXtxtrIpjTIQda7ZWH+nF1i3VslVJAbtuZcKSDS1xP\n3xPJ55E9RTwydjChyRf+AQKBgA6soxdV2h6s3CIrmAfJOfo5B5M1olfA4Lo4v46H\nxxZNYssc3HRjzwcS9c0W7fzek1rBE8jyOh4rA7kI6/6zztd5JCuuEaFxNu+UyQdt\njTSY8RVpEiqFKxvY4ct3GvSmsJQJBJ9p+OhXjM1vZQBTSLAZQHrxKlDmeyNaDMUc\n8kTTAoGAYHZz1P9qj0sw5RFKccdr3doVVCdjunYHR1/LjeBLE3iHGv6jLZ2VSBjI\n5/l5SPr62xZchdCFc8c2Wu2sQvFrmXFry8+c0eN52lERPkGZe0PkIEOdFG40ag38\ncAgmdPTGbgCfZnz+GVJyWAa1vUZ4mAy45wFegMON2OGnkEAziLM=\n-----END RSA PRIVATE KEY-----\n",
            "publicKey": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC7WQCyJYpvMJP9NgtKqKgyUqAwnP/37OmHpqwtavfKORKVHggYUCMJvBEri4P8sDk0qleLpqSNmsB2xws7t9qlIghf+GF+YVc/fvUltrahcAPwtJbj6kixBC79AYSl1YS52G3B+GUnfAk28zRLH0cqY4xmH+MI88DCwvWk/HTnxtGShY6Zmi/9aw3CCPHC15PU/YjxI6A5U4FBfXhPbq4IMlhpGVuBhnkR4McXzrh0MxP+yy/iE9U5SnI5qvOhU+QO4ijiR01SyhSuOI8Kukv2n0m616merFpgtEVf64rS697ruO3eTpenA6a4AFMy7Ib12CRtfxA6whoaak193EdD Generated-by-Nova",
            "userId": "85f9bb4e1bf34d2fa980b38718a85251"
        }
    ],
    "result": true,
    "message": "资源添加成功"
}
```

### 查list
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/keypair?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无<br/>

四，验证结果

```xml
{
    "data": [
        {
            "createdAt": "",
            "deleted": false,
            "deletedAt": "",
            "fingerprint": "dd:55:7c:72:16:89:02:7f:29:19:23:7e:7f:0c:13:66",
            "id": 0,
            "name": "mykey",
            "privateKey": "",
            "publicKey": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDNu+3ntMh3S7z4zI10ArTukial3lCtoR/4gVZdtyCNdivRDCvW4pStNxJa0Weo1wUUqWRGHclKIDKtoQhz0e9qCfVBH45tCXFoIZ/7rscjVEeEsauyDsh5qKkxMAyTHwoVLxOYAhfd6navClBdy2sEgoKounFT2jiSb3Qj1iwrWDEisOpHSu9k+pPsnqVfxqeV28LTn9xNYpxVvLre28jUC6XEHhVYmA+d+RREImR6RBf7xR1iJPi1oW4WvbnKB2j1cgfwzk4HiAavDbOsXqoUy8I4fRvzDkJIUfR/6mfUkYi59yXHsStNhGQRuzhQNRYqUadszDNsxVICdKwfR3Ex Generated-by-Nova",
            "updatedAt": "",
            "userId": ""
        }
    ],
    "page_count": 1,
    "total_count": 1,
    "result": true,
    "message": ""
}
```

### 查
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/keypair/mykey1?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无<br/>

四，验证结果

```xml
{
    "data": [
        {
            "createdAt": "2018-05-04 15:29:29",
            "deleted": false,
            "deletedAt": "",
            "fingerprint": "e7:07:98:0d:12:86:f1:7f:fc:3f:7f:fc:ae:1b:14:65",
            "id": 2,
            "name": "mykey1",
            "privateKey": "",
            "publicKey": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDV7LbMC2+188IanNnbGRqSLNcL6gS8dbdOH202rfuk8wLz6/dAj3vJv6Zn+3nQj4ZAUZRPxUdO1EskqnJzUJBgF3OQvDOoOAyx7LPR3y4CYBbcY8t3AnStyy6gKDq6RxWDaxlCViACwbxGfgl0dfV1T5Dz19B2u2EOmIahBuOuDXOzAZ0HdRs1wakhF7TrHu4NLeTK2qPLNzGdcL1ydf8oezNq6dsBj7+pHCPOErR55lcaee7EEFNn6m8UfZm0HxaG1j8W3wdYHSzW3hVo/P+LJ/yy6dYk8NFv3zAw/T+OMAB13G1TsgrkU3GzuU4DMYtciem4qcgBXKBhd9U/epu5 Generated-by-Nova",
            "updatedAt": "",
            "userId": "b16bdf81f1954a5e9fbc7cc6ebc5f0de"
        }
    ],
    "result": true,
    "message": ""
}
```

### 删
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/keypair/mykey1?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;delete<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无<br/>

四，验证结果

```xml
{
    "result": true,
    "message": "秘钥对name = mykey1 ，删除成功"
}
```
************

## 3.安全组 增删改查

### 增
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/security-group

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;post<br/>

三，参数<br/>

```xml
{
    "name": "s1",
    "description": "my srcuity group1",
    "region": "RegionOne",
    "securityGroupRule": [
        {
            "direction": "ingress",
            "ethertype": "IPv4",
            "portRangeMin": 22,
            "portRangeMax": 22,
            "protocol": "TCP",
            "remoteIpPrefix": "0.0.0.0/0"
        }
    ]
}
```

四，验证结果

```xml
{
    "data": [
        {
            "description": "my srcuity group1",
            "id": "954b8681-65a4-4f7b-ac3a-62b595786db9",
            "name": "s1",
            "rules": [
                {
                    "direction": "egress",
                    "etherType": "IPv6",
                    "id": "40e1c00e-3ae0-4138-8b46-a549066681be",
                    "securityGroupId": "954b8681-65a4-4f7b-ac3a-62b595786db9",
                    "tenantId": "8306b802affd4c4da6424db79631f5bb"
                },
                {
                    "direction": "egress",
                    "etherType": "IPv4",
                    "id": "db0f7c2a-1ec0-46fd-9fba-f6e048c28076",
                    "securityGroupId": "954b8681-65a4-4f7b-ac3a-62b595786db9",
                    "tenantId": "8306b802affd4c4da6424db79631f5bb"
                }
            ],
            "tenantId": "8306b802affd4c4da6424db79631f5bb"
        }
    ],
    "result": true,
    "message": "资源添加成功"
}
```

### 查list
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/security-group?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "description": "Default security group",
            "id": "121d935f-2347-40d8-90c6-b25c707cde97",
            "name": "default",
            "rules": [
                {
                    "direction": "egress",
                    "etherType": "IPv4",
                    "id": "b2ba34dd-42d0-4a60-9033-d1d46ed3a0ab",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "",
                    "remoteIpPrefix": "",
                    "securityGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
                    "tenantId": ""
                },
                {
                    "direction": "ingress",
                    "etherType": "IPv4",
                    "id": "5a5c269b-742b-4a52-bd7c-981d20acf7fc",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
                    "remoteIpPrefix": "",
                    "securityGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
                    "tenantId": ""
                },
                {
                    "direction": "egress",
                    "etherType": "IPv6",
                    "id": "e193a7d1-a9de-478b-8b50-7a6270b67c03",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "",
                    "remoteIpPrefix": "",
                    "securityGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
                    "tenantId": ""
                },
                {
                    "direction": "ingress",
                    "etherType": "IPv6",
                    "id": "bb916885-ac94-4785-911d-4054c8ed032d",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
                    "remoteIpPrefix": "",
                    "securityGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
                    "tenantId": ""
                }
            ],
            "tenantId": ""
        },
        {
            "description": "my srcuity group1",
            "id": "3e1007b5-c083-4acd-bb15-78782899ac30",
            "name": "s1",
            "rules": [
                {
                    "direction": "ingress",
                    "etherType": "IPv4",
                    "id": "8f52ce07-fa2c-4a57-901f-cd92df43b920",
                    "portRangeMax": 22,
                    "portRangeMin": 22,
                    "protocol": "tcp",
                    "remoteGroupId": "",
                    "remoteIpPrefix": "0.0.0.0/0",
                    "securityGroupId": "3e1007b5-c083-4acd-bb15-78782899ac30",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                },
                {
                    "direction": "egress",
                    "etherType": "IPv4",
                    "id": "4347f961-0889-4db9-b180-2d54d17a5b82",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "",
                    "remoteIpPrefix": "",
                    "securityGroupId": "3e1007b5-c083-4acd-bb15-78782899ac30",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                },
                {
                    "direction": "egress",
                    "etherType": "IPv6",
                    "id": "8a8c47a9-270b-4ec7-a906-9299a4ff61ba",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "",
                    "remoteIpPrefix": "",
                    "securityGroupId": "3e1007b5-c083-4acd-bb15-78782899ac30",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                }
            ],
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "description": "Default security group",
            "id": "8ed57fbf-b688-4ede-90cc-211578aa934d",
            "name": "default",
            "rules": [
                {
                    "direction": "egress",
                    "etherType": "IPv6",
                    "id": "0ea8e6b0-d8ff-4d19-851e-7b77838c1de5",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "",
                    "remoteIpPrefix": "",
                    "securityGroupId": "8ed57fbf-b688-4ede-90cc-211578aa934d",
                    "tenantId": "72ae8521e8164a049edba095f2ce1026"
                },
                {
                    "direction": "ingress",
                    "etherType": "IPv6",
                    "id": "f6413799-2ef9-4547-8dd7-e4d41eb2b888",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "8ed57fbf-b688-4ede-90cc-211578aa934d",
                    "remoteIpPrefix": "",
                    "securityGroupId": "8ed57fbf-b688-4ede-90cc-211578aa934d",
                    "tenantId": "72ae8521e8164a049edba095f2ce1026"
                },
                {
                    "direction": "egress",
                    "etherType": "IPv4",
                    "id": "9032b978-f53f-42ba-a6bf-1ccfbe8f29a5",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "",
                    "remoteIpPrefix": "",
                    "securityGroupId": "8ed57fbf-b688-4ede-90cc-211578aa934d",
                    "tenantId": "72ae8521e8164a049edba095f2ce1026"
                },
                {
                    "direction": "ingress",
                    "etherType": "IPv4",
                    "id": "51b1da48-5712-47fa-958c-9e4168d88d3b",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "8ed57fbf-b688-4ede-90cc-211578aa934d",
                    "remoteIpPrefix": "",
                    "securityGroupId": "8ed57fbf-b688-4ede-90cc-211578aa934d",
                    "tenantId": "72ae8521e8164a049edba095f2ce1026"
                }
            ],
            "tenantId": "72ae8521e8164a049edba095f2ce1026"
        },
        {
            "description": "Default security group",
            "id": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
            "name": "default",
            "rules": [
                {
                    "direction": "ingress",
                    "etherType": "IPv4",
                    "id": "db8935f2-4520-473b-b336-65514c617708",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "icmp",
                    "remoteGroupId": "",
                    "remoteIpPrefix": "0.0.0.0/0",
                    "securityGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                },
                {
                    "direction": "ingress",
                    "etherType": "IPv4",
                    "id": "d199e64f-dae4-4610-92a8-f00be12b536c",
                    "portRangeMax": 22,
                    "portRangeMin": 22,
                    "protocol": "tcp",
                    "remoteGroupId": "",
                    "remoteIpPrefix": "0.0.0.0/0",
                    "securityGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                },
                {
                    "direction": "ingress",
                    "etherType": "IPv6",
                    "id": "2f473c19-51c3-4903-a244-2df0c7e3fd6a",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
                    "remoteIpPrefix": "",
                    "securityGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                },
                {
                    "direction": "ingress",
                    "etherType": "IPv4",
                    "id": "84489885-65e7-4cf5-a92d-ff5d91b865cc",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
                    "remoteIpPrefix": "",
                    "securityGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                },
                {
                    "direction": "egress",
                    "etherType": "IPv6",
                    "id": "291d599f-b975-4d64-8abe-fdd10d543583",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "",
                    "remoteIpPrefix": "",
                    "securityGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                },
                {
                    "direction": "egress",
                    "etherType": "IPv4",
                    "id": "7423416d-a318-40ba-9080-a54a2dfad727",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "",
                    "remoteIpPrefix": "",
                    "securityGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                }
            ],
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        }
    ],
    "page_count": 4,
    "total_count": 4,
    "result": true,
    "message": ""
}
```

### 查
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/security-group/121d935f-2347-40d8-90c6-b25c707cde97?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "description": "Default security group",
            "id": "121d935f-2347-40d8-90c6-b25c707cde97",
            "name": "default",
            "rules": [
                {
                    "direction": "ingress",
                    "etherType": "IPv4",
                    "id": "5a5c269b-742b-4a52-bd7c-981d20acf7fc",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
                    "remoteIpPrefix": "",
                    "securityGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
                    "tenantId": ""
                },
                {
                    "direction": "egress",
                    "etherType": "IPv4",
                    "id": "b2ba34dd-42d0-4a60-9033-d1d46ed3a0ab",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "",
                    "remoteIpPrefix": "",
                    "securityGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
                    "tenantId": ""
                },
                {
                    "direction": "ingress",
                    "etherType": "IPv6",
                    "id": "bb916885-ac94-4785-911d-4054c8ed032d",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
                    "remoteIpPrefix": "",
                    "securityGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
                    "tenantId": ""
                },
                {
                    "direction": "egress",
                    "etherType": "IPv6",
                    "id": "e193a7d1-a9de-478b-8b50-7a6270b67c03",
                    "portRangeMax": 0,
                    "portRangeMin": 0,
                    "protocol": "",
                    "remoteGroupId": "",
                    "remoteIpPrefix": "",
                    "securityGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
                    "tenantId": ""
                }
            ],
            "tenantId": ""
        }
    ],
    "result": true,
    "message": ""
}
```

### 改
不允许更新default安全组
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/security-group/3e1007b5-c083-4acd-bb15-78782899ac30

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;put<br/>

三，参数<br/>

```xml
{
    "name": "ttt",
    "description": "ccc",
    "region": "RegionOne"
}
```
四，验证结果

```xml
{
    "result": true,
    "message": "资源修改成功"
}
```

### 删
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/security-group/3e1007b5-c083-4acd-bb15-78782899ac30?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;delete<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "result": true,
    "message": "安全组id = 3e1007b5-c083-4acd-bb15-78782899ac30 ，删除成功"
}
```
************

## 4.安全组规则 增删改查

### 增
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/security-group-rule

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;post<br/>
三，参数<br/>

```xml
{
    "id": "7e8273ff-f52e-4d4a-b17b-9e82dc8fcff1",
    "region": "RegionOne",
    "securityGroupRule": [
        {
            "direction": "ingress",
            "ethertype": "IPv4",
            "portRangeMin": 8080,
            "portRangeMax": 8080,
            "protocol": "TCP",
            "remoteIpPrefix": "0.0.0.0/0"
        }
    ]
}
```

四，验证结果

```xml
{
    "data": [
        {
            "data": [
                {
                    "direction": "ingress",
                    "etherType": "IPv4",
                    "id": "836103ac-4e80-4b5e-8a45-ec1c553eda60",
                    "portRangeMax": 8080,
                    "portRangeMin": 8080,
                    "protocol": "tcp",
                    "remoteIpPrefix": "0.0.0.0/0",
                    "securityGroupId": "7e8273ff-f52e-4d4a-b17b-9e82dc8fcff1",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                }
            ]
        }
    ],
    "result": true,
    "message": "资源添加成功"
}
```

### 查list
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/security-group-rule?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "direction": "egress",
            "etherType": "IPv6",
            "id": "0ea8e6b0-d8ff-4d19-851e-7b77838c1de5",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "",
            "remoteIpPrefix": "",
            "securityGroupId": "8ed57fbf-b688-4ede-90cc-211578aa934d",
            "tenantId": "72ae8521e8164a049edba095f2ce1026"
        },
        {
            "direction": "ingress",
            "etherType": "IPv4",
            "id": "17f821f9-7aca-41dc-8c8a-70420ac85feb",
            "portRangeMax": 22,
            "portRangeMin": 22,
            "protocol": "tcp",
            "remoteGroupId": "",
            "remoteIpPrefix": "0.0.0.0/0",
            "securityGroupId": "7e8273ff-f52e-4d4a-b17b-9e82dc8fcff1",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "direction": "egress",
            "etherType": "IPv6",
            "id": "291d599f-b975-4d64-8abe-fdd10d543583",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "",
            "remoteIpPrefix": "",
            "securityGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "direction": "ingress",
            "etherType": "IPv6",
            "id": "2f473c19-51c3-4903-a244-2df0c7e3fd6a",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
            "remoteIpPrefix": "",
            "securityGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "direction": "egress",
            "etherType": "IPv4",
            "id": "3ffa0f09-e8ec-4ae2-8fb1-d6d87a955cda",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "",
            "remoteIpPrefix": "",
            "securityGroupId": "7e8273ff-f52e-4d4a-b17b-9e82dc8fcff1",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "direction": "ingress",
            "etherType": "IPv4",
            "id": "51b1da48-5712-47fa-958c-9e4168d88d3b",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "8ed57fbf-b688-4ede-90cc-211578aa934d",
            "remoteIpPrefix": "",
            "securityGroupId": "8ed57fbf-b688-4ede-90cc-211578aa934d",
            "tenantId": "72ae8521e8164a049edba095f2ce1026"
        },
        {
            "direction": "ingress",
            "etherType": "IPv4",
            "id": "5a5c269b-742b-4a52-bd7c-981d20acf7fc",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
            "remoteIpPrefix": "",
            "securityGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
            "tenantId": ""
        },
        {
            "direction": "egress",
            "etherType": "IPv4",
            "id": "7423416d-a318-40ba-9080-a54a2dfad727",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "",
            "remoteIpPrefix": "",
            "securityGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "direction": "ingress",
            "etherType": "IPv4",
            "id": "836103ac-4e80-4b5e-8a45-ec1c553eda60",
            "portRangeMax": 8080,
            "portRangeMin": 8080,
            "protocol": "tcp",
            "remoteGroupId": "",
            "remoteIpPrefix": "0.0.0.0/0",
            "securityGroupId": "7e8273ff-f52e-4d4a-b17b-9e82dc8fcff1",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "direction": "ingress",
            "etherType": "IPv4",
            "id": "84489885-65e7-4cf5-a92d-ff5d91b865cc",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
            "remoteIpPrefix": "",
            "securityGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "direction": "egress",
            "etherType": "IPv4",
            "id": "9032b978-f53f-42ba-a6bf-1ccfbe8f29a5",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "",
            "remoteIpPrefix": "",
            "securityGroupId": "8ed57fbf-b688-4ede-90cc-211578aa934d",
            "tenantId": "72ae8521e8164a049edba095f2ce1026"
        },
        {
            "direction": "egress",
            "etherType": "IPv4",
            "id": "b2ba34dd-42d0-4a60-9033-d1d46ed3a0ab",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "",
            "remoteIpPrefix": "",
            "securityGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
            "tenantId": ""
        },
        {
            "direction": "ingress",
            "etherType": "IPv6",
            "id": "bb916885-ac94-4785-911d-4054c8ed032d",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
            "remoteIpPrefix": "",
            "securityGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
            "tenantId": ""
        },
        {
            "direction": "egress",
            "etherType": "IPv6",
            "id": "c6ccd5bd-bc04-46fe-806b-d87174c7b35b",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "",
            "remoteIpPrefix": "",
            "securityGroupId": "7e8273ff-f52e-4d4a-b17b-9e82dc8fcff1",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "direction": "ingress",
            "etherType": "IPv4",
            "id": "d199e64f-dae4-4610-92a8-f00be12b536c",
            "portRangeMax": 22,
            "portRangeMin": 22,
            "protocol": "tcp",
            "remoteGroupId": "",
            "remoteIpPrefix": "0.0.0.0/0",
            "securityGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "direction": "ingress",
            "etherType": "IPv4",
            "id": "db8935f2-4520-473b-b336-65514c617708",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "icmp",
            "remoteGroupId": "",
            "remoteIpPrefix": "0.0.0.0/0",
            "securityGroupId": "99acda5b-53c0-4938-8d7d-2a59eda9aa72",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "direction": "egress",
            "etherType": "IPv6",
            "id": "e193a7d1-a9de-478b-8b50-7a6270b67c03",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "",
            "remoteIpPrefix": "",
            "securityGroupId": "121d935f-2347-40d8-90c6-b25c707cde97",
            "tenantId": ""
        },
        {
            "direction": "ingress",
            "etherType": "IPv6",
            "id": "f6413799-2ef9-4547-8dd7-e4d41eb2b888",
            "portRangeMax": 0,
            "portRangeMin": 0,
            "protocol": "",
            "remoteGroupId": "8ed57fbf-b688-4ede-90cc-211578aa934d",
            "remoteIpPrefix": "",
            "securityGroupId": "8ed57fbf-b688-4ede-90cc-211578aa934d",
            "tenantId": "72ae8521e8164a049edba095f2ce1026"
        }
    ],
    "page_count": 18,
    "total_count": 18,
    "result": true,
    "message": ""
}
```

### 查
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/security-group-rule/836103ac-4e80-4b5e-8a45-ec1c553eda60?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>
三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "direction": "ingress",
            "etherType": "IPv4",
            "id": "836103ac-4e80-4b5e-8a45-ec1c553eda60",
            "portRangeMax": 8080,
            "portRangeMin": 8080,
            "protocol": "tcp",
            "remoteGroupId": "",
            "remoteIpPrefix": "0.0.0.0/0",
            "securityGroupId": "7e8273ff-f52e-4d4a-b17b-9e82dc8fcff1",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        }
    ],
    "result": true,
    "message": ""
}
```

### 删
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/security-group-rule/836103ac-4e80-4b5e-8a45-ec1c553eda60?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;delete<br/>
三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "result": true,
    "message": "安全组规则id = 836103ac-4e80-4b5e-8a45-ec1c553eda60 ，删除成功"
}
```
************

## 5.实例 增删改查／监控查／启动／停止／重启／挂起／恢复／改密／挂载卷／卸载卷／查已挂载卷／关联浮动ip/解除关联浮动ip／热迁移／快照 ／备份恢复 定制安装 consolelog ／ vnc控制台


### 创建虚机
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/instance<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/instance?num=2 批量<br/>

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;post<br/>
三，参数<br/>

```xml
{
    "name": "1111",
    "description": "22222",
    "flavorId": "1",
    "imageId": "c74c1e93-7a20-4999-b53b-0bc208c54f45",
    "keyName": "mykey1",
    "securityGroup": "s1",
    "networkIds": "",
    "password": "12345678",
    "allocateProviderIp": true,
    "allocateFloatingIp": false,
    "availabilityZone": "通用型.信息中心机房",
    "userData": "",
    "region": "RegionOne",
    "volumes": [
        {
            "name": "vol01",
            "size": 2,
            "description": "我的磁盘1"
        },
        {
            "name": "vol02",
            "size": 1,
            "description": "我的磁盘2"
        }
    ]
}
```

userData -> base64编码<br/>
格式：从vrm_userdata取<br/>
第一行&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->#cloud-config<br/>
vrm_userdata.type&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->packages:<br/>
vrm_userdata.content(|分隔后每个一行)&nbsp;->&nbsp;-&nbsp;mariadb<br/>

四，验证结果

```xml
{
    "data": [
        {
            "id": "ae996f7a-234f-4a93-85bf-f483f25f07ae"
        }
    ],
    "result": true,
    "message": "资源添加成功"
}
```


### 查list
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/instance?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "availabilityZone": "计算型.信息中心机房",
            "bandWidth": 0,
            "createTime": "2018-05-07 14:11:18",
            "deleted": false,
            "deletedTime": "",
            "description": "",
            "disk": 2,
            "expiredTime": "",
            "flavorId": "2",
            "floatingIp": "",
            "host": "os99",
            "id": "0eed9268-370c-4cbe-b833-5e523f52ee98",
            "imageDesc": "centos",
            "imageId": "c74c1e93-7a20-4999-b53b-0bc208c54f45",
            "keyName": "",
            "name": "host",
            "networkIds": "1210560c-95b5-4a27-925c-cd02e6bf9f7b",
            "powerState": 1,
            "privateIp": "10.3.0.9",
            "projectId": "050688a31bd248a98cfea53e6d7f5c08",
            "publicIp": "",
            "ram": 256,
            "region": "RegionOne",
            "tableId": 53,
            "updateTime": "2018-05-08 10:43:52",
            "userData": "",
            "userId": "",
            "vcpus": 1,
            "vmState": "active"
        },
        {
            "availabilityZone": "计算型.信息中心机房",
            "bandWidth": 0,
            "createTime": "2018-05-07 11:55:03",
            "deleted": false,
            "deletedTime": "",
            "description": "",
            "disk": 2,
            "expiredTime": "",
            "flavorId": "2",
            "floatingIp": "",
            "host": "os100",
            "id": "0e2cfee2-9dcc-4b5a-a40d-373832161ca0",
            "imageDesc": "centos",
            "imageId": "c74c1e93-7a20-4999-b53b-0bc208c54f45",
            "keyName": "",
            "name": "host",
            "networkIds": "3086963b-177c-486c-8e2a-3a9cc711da91,2037b8e6-fb57-42c0-8312-f2148f805f6f",
            "powerState": 4,
            "privateIp": "",
            "projectId": "050688a31bd248a98cfea53e6d7f5c08",
            "publicIp": "",
            "ram": 256,
            "region": "RegionOne",
            "tableId": 52,
            "updateTime": "2018-05-07 14:08:24",
            "userData": "",
            "userId": "",
            "vcpus": 1,
            "vmState": "stopped"
        },
        {
            "availabilityZone": "通用型.信息中心机房",
            "bandWidth": 0,
            "createTime": "2018-04-27 13:25:04",
            "deleted": false,
            "deletedTime": "",
            "description": "22222",
            "disk": 3,
            "expiredTime": "",
            "flavorId": "1",
            "floatingIp": "",
            "host": "os99",
            "id": "ae996f7a-234f-4a93-85bf-f483f25f07ae",
            "imageDesc": "centos",
            "imageId": "c74c1e93-7a20-4999-b53b-0bc208c54f45",
            "keyName": "mykey1",
            "name": "1111",
            "networkIds": "3086963b-177c-486c-8e2a-3a9cc711da91,7309dc52-5b9b-444c-8ddc-83dd096b302e",
            "powerState": 4,
            "privateIp": "10.2.0.6",
            "projectId": "8306b802affd4c4da6424db79631f5bb",
            "publicIp": "172.168.1.45",
            "ram": 256,
            "region": "RegionOne",
            "tableId": 44,
            "updateTime": "2018-04-28 19:58:03",
            "userData": "",
            "userId": "85f9bb4e1bf34d2fa980b38718a85251",
            "vcpus": 1,
            "vmState": "stopped"
        },
        {
            "availabilityZone": "通用型.信息中心机房",
            "bandWidth": 0,
            "createTime": "2018-04-27 12:29:52",
            "deleted": false,
            "deletedTime": "",
            "description": "22222",
            "disk": 3,
            "expiredTime": "",
            "flavorId": "1",
            "floatingIp": "",
            "host": "os99",
            "id": "8a667f0e-9744-45de-910b-e7c380eaa57a",
            "imageDesc": "centos",
            "imageId": "c74c1e93-7a20-4999-b53b-0bc208c54f45",
            "keyName": "mykey1",
            "name": "1111",
            "networkIds": "13c5c38a-49f2-4f15-9fb0-84033fd11707,3086963b-177c-486c-8e2a-3a9cc711da91",
            "powerState": 0,
            "privateIp": "10.1.0.10",
            "projectId": "8306b802affd4c4da6424db79631f5bb",
            "publicIp": "172.168.1.40",
            "ram": 256,
            "region": "RegionOne",
            "tableId": 43,
            "updateTime": "2018-04-27 12:45:59",
            "userData": "",
            "userId": "85f9bb4e1bf34d2fa980b38718a85251",
            "vcpus": 1,
            "vmState": "error"
        },
        {
            "availabilityZone": "通用型.信息中心机房",
            "bandWidth": 0,
            "createTime": "2018-04-26 19:26:17",
            "deleted": false,
            "deletedTime": "",
            "description": "22222",
            "disk": 3,
            "expiredTime": "",
            "flavorId": "1",
            "floatingIp": "",
            "host": "os99",
            "id": "f8f0a51e-0974-4738-8af7-049229107f2d",
            "imageDesc": "centos",
            "imageId": "c74c1e93-7a20-4999-b53b-0bc208c54f45",
            "keyName": "mykey",
            "name": "1111",
            "networkIds": "3086963b-177c-486c-8e2a-3a9cc711da91,89f11574-7fd7-4970-b854-b9e4bf036597",
            "powerState": 0,
            "privateIp": "10.1.0.7",
            "projectId": "2a5d4ea96ace45b0992b784701ac488a",
            "publicIp": "172.168.1.43",
            "ram": 256,
            "region": "RegionOne",
            "tableId": 42,
            "updateTime": "2018-04-27 11:32:12",
            "userData": "",
            "userId": "e3bda58b0fc44f4ea89159beac6ce308",
            "vcpus": 1,
            "vmState": "error"
        }
    ],
    "page_count": 5,
    "total_count": 5,
    "result": true,
    "message": ""
}
```


### 查
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/instance/0eed9268-370c-4cbe-b833-5e523f52ee98?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "accessIPv4": "",
            "accessIPv6": "",
            "addresses": {
                "addresses": {
                    "net_10.3": [
                        {
                            "addr": "10.3.0.9",
                            "macAddr": "fa:16:3e:09:1a:17",
                            "type": "fixed",
                            "version": 4
                        }
                    ]
                }
            },
            "adminPass": "",
            "availabilityZone": "通用型.信息中心机房",
            "configDrive": "",
            "created": "2018-05-07 14:11:17",
            "diskConfig": "MANUAL",
            "fault": "",
            "flavor": {
                "disk": 2,
                "ephemeral": 0,
                "id": "2",
                "links": [
                    {
                        "href": "http://os99:8774/v2.1/flavors/2",
                        "rel": "self",
                        "type": ""
                    },
                    {
                        "href": "http://os99:8774/flavors/2",
                        "rel": "bookmark",
                        "type": ""
                    }
                ],
                "name": "sp.c1.large",
                "ram": 256,
                "rxtxCap": 0,
                "rxtxFactor": 1,
                "rxtxQuota": 0,
                "swap": 0,
                "vcpus": 1
            },
            "flavorId": "2",
            "host": "os99",
            "hostId": "dccc00a00ad0033a2430560d3b04665bbda6d52f0149ffc72bc44546",
            "hypervisorHostname": "os99",
            "id": "0eed9268-370c-4cbe-b833-5e523f52ee98",
            "image": {
                "created": "2018-03-27 18:46:29",
                "id": "c74c1e93-7a20-4999-b53b-0bc208c54f45",
                "links": [
                    {
                        "href": "http://os99:8774/v2.1/images/c74c1e93-7a20-4999-b53b-0bc208c54f45",
                        "rel": "self",
                        "type": ""
                    },
                    {
                        "href": "http://os99:8774/images/c74c1e93-7a20-4999-b53b-0bc208c54f45",
                        "rel": "bookmark",
                        "type": ""
                    },
                    {
                        "href": "http://os99:9292/images/c74c1e93-7a20-4999-b53b-0bc208c54f45",
                        "rel": "alternate",
                        "type": "application/vnd.openstack.image"
                    }
                ],
                "metaData": {
                    "hw_qemu_guest_agent": "yes",
                    "version": "7.2",
                    "description": "最受欢迎的操作系统"
                },
                "minDisk": 0,
                "minRam": 0,
                "name": "centos",
                "progress": 100,
                "size": 610776576,
                "snapshot": false,
                "status": "ACTIVE",
                "updated": "2018-03-27 18:50:21"
            },
            "imageId": "c74c1e93-7a20-4999-b53b-0bc208c54f45",
            "instanceName": "instance-00000025",
            "keyName": "",
            "launchedAt": "2018-05-07 14:12:50",
            "links": [
                {
                    "href": "http://os99:8774/v2.1/servers/0eed9268-370c-4cbe-b833-5e523f52ee98",
                    "rel": "self",
                    "type": ""
                },
                {
                    "href": "http://os99:8774/servers/0eed9268-370c-4cbe-b833-5e523f52ee98",
                    "rel": "bookmark",
                    "type": ""
                }
            ],
            "metadata": {},
            "name": "host",
            "osExtendedVolumesAttached": [],
            "powerState": "1",
            "progress": 0,
            "securityGroups": [
                {
                    "name": "s1"
                }
            ],
            "status": "ACTIVE",
            "taskState": "",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08",
            "terminatedAt": "",
            "updated": "2018-05-08 11:06:26",
            "userId": "b16bdf81f1954a5e9fbc7cc6ebc5f0de",
            "uuid": "",
            "vmState": "active"
        }
    ],
    "result": true,
    "message": ""
}
```

### 改
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/instance/0eed9268-370c-4cbe-b833-5e523f52ee98

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;put<br/>
三，参数<br/>

```xml
{
    "name": "张唤星",
    "region": "RegionOne"
}
```
四，验证结果

```xml
{
    "result": true,
    "message": "资源修改成功"
}
```

### 删除虚机
一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/instance/0bd01d76-c854-4723-8634-dafd150306eb?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; delete <br/>
三，参数<br/>

```xml
{
    "deleteFloatingIp": true,
    "deleteVolume": true
}
```
四，验证结果

```xml

```

### 查已挂载卷

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/instance/0eed9268-370c-4cbe-b833-5e523f52ee98/attachedvolumes?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "device": "/dev/vdb",
            "id": "8026089c-e8f1-461d-9b68-a3c68838c46f",
            "name": "",
            "size": 3
        }
    ],
    "result": true,
    "message": ""
}
```

### 虚机动作

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/instance/{id}/action/{action}?region=RegionOne

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;action=start, stop, reboot, suspend, resume, chpasswd, attachvolume, dettachvolume, associatefloatingip, disassociatefloatingip, livemigrate

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;put<br/>

三，参数<br/>

```xml
chpasswd  -> {"adminPass" : "12345678"}
attachvolume/detachvolume  -> {"volumeId" : ""}
livemigrate -> {"host" : "os100", "diskOverCommit" : false} 
associatefloatingip  -> {"fixedIpAddress" : "10.1.1.2", "floatIp" : "172.168.1.40"}
disassociatefloatingip  -> {"floatIp" : "172.168.1.40"}
```

四，验证结果

```xml
{
    "result": true,
    "message": "资源状态修改成功"
}
```
************

# 6.块存储 增删查 改状态 扩展卷 可用卷列表 快照 备份／恢复


### 增

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/block-volume

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;post<br/>

三，参数<br/>

```xml
{
    "name": "1111",
    "description": "55",
    "size": 1,
    "region": "RegionOne"
}
```

四，验证结果

```xml
{
    "data": [
        {
            "id": "86b3491f-afe3-4385-a6b9-66138f36f5bf"
        }
    ],
    "result": true,
    "message": "资源添加成功"
}
```


### 查list

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/block-volume?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "attachments": [],
            "created": "2018-05-03 17:28:17",
            "description": "",
            "displayDescription": "",
            "displayName": "",
            "id": "8026089c-e8f1-461d-9b68-a3c68838c46f",
            "imageRef": "ba02fde0-fc2f-4f45-9ba1-0724be074598",
            "metaData": {},
            "migrateStatus": "NONE",
            "name": "",
            "size": 3,
            "snapshotId": "",
            "sourceVolid": "",
            "status": "AVAILABLE",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08",
            "volumeType": "",
            "zone": "nova"
        },
        {
            "attachments": [
                {
                    "device": "/dev/vdc",
                    "hostname": "",
                    "id": "a886dbc5-2ad2-40d4-900c-a3de63f20674",
                    "serverId": "a1967cf0-f917-40ad-b40f-f62c97c9e4e1",
                    "volumeId": "a886dbc5-2ad2-40d4-900c-a3de63f20674"
                }
            ],
            "created": "2018-02-27 15:45:55",
            "description": "",
            "displayDescription": "",
            "displayName": "",
            "id": "a886dbc5-2ad2-40d4-900c-a3de63f20674",
            "imageRef": "",
            "metaData": {
                "attached_mode": "rw"
            },
            "migrateStatus": "NONE",
            "name": "nfs01",
            "size": 1,
            "snapshotId": "",
            "sourceVolid": "",
            "status": "IN_USE",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08",
            "volumeType": "nfs",
            "zone": "nova"
        },
        {
            "attachments": [
                {
                    "device": "/dev/vdb",
                    "hostname": "",
                    "id": "6ed02bba-98c8-4876-b552-699871fcdefd",
                    "serverId": "a1967cf0-f917-40ad-b40f-f62c97c9e4e1",
                    "volumeId": "6ed02bba-98c8-4876-b552-699871fcdefd"
                }
            ],
            "created": "2018-02-27 15:28:53",
            "description": "",
            "displayDescription": "",
            "displayName": "",
            "id": "6ed02bba-98c8-4876-b552-699871fcdefd",
            "imageRef": "",
            "metaData": {
                "attached_mode": "rw"
            },
            "migrateStatus": "NONE",
            "name": "lvm01",
            "size": 1,
            "snapshotId": "",
            "sourceVolid": "",
            "status": "IN_USE",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08",
            "volumeType": "lvm",
            "zone": "nova"
        }
    ],
    "page_count": 3,
    "total_count": 3,
    "result": true,
    "message": ""
}
```

### 查

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/block-volume/8026089c-e8f1-461d-9b68-a3c68838c46f?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "attachments": [],
            "created": "2018-05-03 17:28:17",
            "description": "",
            "displayDescription": "",
            "displayName": "",
            "id": "8026089c-e8f1-461d-9b68-a3c68838c46f",
            "imageRef": "ba02fde0-fc2f-4f45-9ba1-0724be074598",
            "metaData": {},
            "migrateStatus": "NONE",
            "name": "",
            "size": 3,
            "snapshotId": "",
            "sourceVolid": "",
            "status": "AVAILABLE",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08",
            "volumeType": "",
            "zone": "nova"
        }
    ],
    "result": true,
    "message": ""
}
```

### 查可用卷列表

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/block-volume?status=available&region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "attachments": [],
            "created": "2018-05-03 17:28:17",
            "description": "",
            "displayDescription": "",
            "displayName": "",
            "id": "8026089c-e8f1-461d-9b68-a3c68838c46f",
            "imageRef": "ba02fde0-fc2f-4f45-9ba1-0724be074598",
            "metaData": {},
            "migrateStatus": "NONE",
            "name": "",
            "size": 3,
            "snapshotId": "",
            "sourceVolid": "",
            "status": "AVAILABLE",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08",
            "volumeType": "",
            "zone": "nova"
        }
    ],
    "page_count": 1,
    "total_count": 1,
    "result": true,
    "message": ""
}
```

### 改 状态

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/block-volume/8026089c-e8f1-461d-9b68-a3c68838c46f/reset-state

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;put<br/>

三，参数<br/>

```xml
{
    "state": "available",
    "region": "RegionOne"
}
```
state=available, attaching, backing_up, creating, deleting, downloading, uploading, error, error_deleting, error_restoring, in_use, restoring_backup, detaching

四，验证结果

```xml
{
    "result": true,
    "message": "资源修改成功"
}
```

### 扩展卷 必须比现有的大

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/block-volume/8026089c-e8f1-461d-9b68-a3c68838c46f/extend

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;put<br/>

三，参数<br/>

```xml
{
    "newSize": 4,
    "region": "RegionOne"
}
```

四，验证结果

```xml
{
    "result": true,
    "message": "资源修改成功"
}
```

### 删

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/block-volume/86b3491f-afe3-4385-a6b9-66138f36f5bf?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;delete<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "result": true,
    "message": "卷id = 86b3491f-afe3-4385-a6b9-66138f36f5bf ，删除成功"
}
```
************

# 7.规格 增删查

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

### 查list

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/flavor?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "type": "通用型",
            "data": [
                {
                    "availabilityZone": "通用型.信息中心机房",
                    "createTime": "2018-03-23 16:00:21",
                    "description": "通用型 g5",
                    "disk": 3,
                    "enabled": true,
                    "flavorType": 1,
                    "flavorTypeName": "通用型",
                    "id": "1",
                    "isTenant": true,
                    "name": "m1.nano",
                    "ram": 256,
                    "region": "RegionOne",
                    "tableId": 1,
                    "updateTime": "2018-03-23 16:00:21",
                    "vcpus": 1
                }
            ]
        },
        {
            "type": "计算型",
            "data": [
                {
                    "availabilityZone": "计算型.信息中心机房",
                    "createTime": "2018-03-23 16:00:21",
                    "description": "计算型 c1",
                    "disk": 2,
                    "enabled": true,
                    "flavorType": 2,
                    "flavorTypeName": "计算型",
                    "id": "2",
                    "isTenant": true,
                    "name": "sp.c1.large",
                    "ram": 256,
                    "region": "RegionOne",
                    "tableId": 2,
                    "updateTime": "2018-03-23 16:00:21",
                    "vcpus": 1
                }
            ]
        }
    ],
    "result": true,
    "message": ""
}
```

### 查

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/flavor/1?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "disk": 3,
            "ephemeral": 0,
            "id": "1",
            "links": [
                {
                    "href": "http://os99:8774/v2.1/flavors/1",
                    "rel": "self",
                    "type": ""
                },
                {
                    "href": "http://os99:8774/flavors/1",
                    "rel": "bookmark",
                    "type": ""
                }
            ],
            "name": "m1.nano",
            "ram": 256,
            "rxtxCap": 0,
            "rxtxFactor": 1,
            "rxtxQuota": 0,
            "swap": 0,
            "vcpus": 1
        }
    ],
    "result": true,
    "message": ""
}
```

************

# 8.规格类型 增删改查

### 增

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/flavor-type

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;post<br/>

三，参数<br/>

```xml
{
    "name": "存储型",
    "description": "22222",
    "enabled": true,
    "region": "RegionOne"
}
```

四，验证结果

```xml
{
    "data": [
        {
            "id": 3
        }
    ],
    "result": true,
    "message": "规格类型添加成功"
}
```

### 查list

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/flavor-type?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "createTime": "2018-04-23 14:26:34",
            "description": "",
            "enabled": true,
            "name": "通用型",
            "region": "RegionOne",
            "tableId": 1,
            "updateTime": "2018-04-23 14:26:34"
        },
        {
            "createTime": "2018-04-23 14:26:56",
            "description": "",
            "enabled": true,
            "name": "计算型",
            "region": "RegionOne",
            "tableId": 2,
            "updateTime": "2018-04-23 14:26:56"
        },
        {
            "createTime": "",
            "description": "22222",
            "enabled": true,
            "name": "存储型",
            "region": "RegionOne",
            "tableId": 4,
            "updateTime": ""
        }
    ],
    "page_count": 3,
    "total_count": 3,
    "result": true,
    "message": ""
}
```

### 查

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/flavor-type/1?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "createTime": "2018-04-23 14:26:34",
            "description": "",
            "enabled": true,
            "name": "通用型",
            "region": "RegionOne",
            "tableId": 1,
            "updateTime": "2018-04-23 14:26:34"
        }
    ],
    "result": true,
    "message": ""
}
```

### 改

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/flavor-type/8

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;put<br/>

三，参数<br/>

```xml
{
    "name": "存储型1",
    "description": "5555",
    "enabled": false,
    "region": "RegionOne"
}
```

四，验证结果

```xml
{
    "result": true,
    "message": "规格类型 id = 8修改成功"
}
```

### 删

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/flavor-type/5?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;delete<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "result": true,
    "message": "规格类型 id = 5 ，删除成功"
}
```
************

# 9.浮动ip 增删查／关联虚机／解除关联 查可用

### 增

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/floating-ip

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;post<br/>

三，参数<br/>

```xml
{
    "poolName": "",
    "region": "RegionOne"
}
```

四，验证结果

```xml
{
    "data": [
        {
            "fixedIpAddress": "",
            "floatingIpAddress": "172.168.1.37",
            "id": "48fb2a9e-e659-4c64-ab66-53e5992b9872",
            "instanceId": "",
            "pool": "provider"
        }
    ],
    "result": true,
    "message": "资源添加成功"
}
```

### 查list

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/floating-ip?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "fixedIpAddress": "",
            "floatingIpAddress": "172.168.1.37",
            "id": "48fb2a9e-e659-4c64-ab66-53e5992b9872",
            "instanceId": "",
            "pool": "provider"
        },
        {
            "fixedIpAddress": "10.1.1.10",
            "floatingIpAddress": "172.168.1.45",
            "id": "fe30aea7-12f5-4f09-b12a-dac7e7510269",
            "instanceId": "a1967cf0-f917-40ad-b40f-f62c97c9e4e1",
            "pool": "provider"
        }
    ],
    "page_count": 2,
    "total_count": 2,
    "result": true,
    "message": ""
}
```


### 查list可用

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/floating-ip/avaliable?region=RegionOne


二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "fixedIpAddress": "",
            "floatingIpAddress": "172.168.1.39",
            "floatingNetworkId": "3086963b-177c-486c-8e2a-3a9cc711da91",
            "id": "548097d2-ac53-4566-ab93-1c37766f826c",
            "portId": "",
            "routerId": "",
            "status": "DOWN",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "fixedIpAddress": "",
            "floatingIpAddress": "172.168.1.40",
            "floatingNetworkId": "3086963b-177c-486c-8e2a-3a9cc711da91",
            "id": "b69864e4-f675-4609-a916-505585f7da04",
            "portId": "",
            "routerId": "",
            "status": "DOWN",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        }
    ],
    "page_count": 2,
    "total_count": 2,
    "result": true,
    "message": ""
}
```

### 查
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无


### 删

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/floating-ip/48fb2a9e-e659-4c64-ab66-53e5992b9872?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;delete<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "result": true,
    "message": "浮动ip id = 48fb2a9e-e659-4c64-ab66-53e5992b9872 ，删除成功"
}
```
************

# 10.统计信息 查

### 查list

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/hypervisor?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "CPUInfo": {
                "arch": "x86_64",
                "features": [
                    "pge",
                    "avx",
                    "clflush",
                    "sep",
                    "syscall",
                    "tsc_adjust",
                    "tsc-deadline",
                    "msr",
                    "fsgsbase",
                    "xsave",
                    "erms",
                    "cmov",
                    "smep",
                    "fpu",
                    "pat",
                    "arat",
                    "lm",
                    "tsc",
                    "nx",
                    "fxsr",
                    "sse4.1",
                    "pae",
                    "sse4.2",
                    "pclmuldq",
                    "pcid",
                    "vme",
                    "mmx",
                    "osxsave",
                    "cx8",
                    "mce",
                    "de",
                    "aes",
                    "mca",
                    "pse",
                    "lahf_lm",
                    "popcnt",
                    "apic",
                    "sse",
                    "f16c",
                    "ds",
                    "invtsc",
                    "pni",
                    "rdtscp",
                    "sse2",
                    "ss",
                    "hypervisor",
                    "ssse3",
                    "cx16",
                    "pse36",
                    "mtrr",
                    "rdrand",
                    "x2apic"
                ],
                "model": [
                    "IvyBridge"
                ],
                "topology": {
                    "cores": 1,
                    "sockets": 8,
                    "threads": 1
                },
                "vendor": [
                    "Intel"
                ]
            },
            "currentWorkload": 0,
            "freeDisk": 50,
            "freeRam": 8959,
            "hostIP": "172.168.1.99",
            "hypervisorHostname": "os99",
            "id": "1",
            "leastDiskAvailable": 44,
            "localDisk": 59,
            "localDiskUsed": 9,
            "localMemory": 10239,
            "localMemoryUsed": 1280,
            "runningVM": 3,
            "service": {
                "host": "os99",
                "id": "8"
            },
            "state": "up",
            "status": "enabled",
            "type": "QEMU",
            "version": 0,
            "virtualCPU": 8,
            "virtualUsedCPU": 3
        },
        {
            "CPUInfo": {
                "arch": "x86_64",
                "features": [
                    "pge",
                    "avx",
                    "clflush",
                    "sep",
                    "syscall",
                    "tsc_adjust",
                    "tsc-deadline",
                    "msr",
                    "fsgsbase",
                    "xsave",
                    "erms",
                    "cmov",
                    "smep",
                    "fpu",
                    "pat",
                    "arat",
                    "lm",
                    "tsc",
                    "nx",
                    "fxsr",
                    "sse4.1",
                    "pae",
                    "sse4.2",
                    "pclmuldq",
                    "pcid",
                    "vme",
                    "mmx",
                    "osxsave",
                    "cx8",
                    "mce",
                    "de",
                    "aes",
                    "mca",
                    "pse",
                    "lahf_lm",
                    "popcnt",
                    "apic",
                    "sse",
                    "f16c",
                    "ds",
                    "invtsc",
                    "pni",
                    "rdtscp",
                    "sse2",
                    "ss",
                    "hypervisor",
                    "ssse3",
                    "cx16",
                    "pse36",
                    "mtrr",
                    "rdrand",
                    "x2apic"
                ],
                "model": [
                    "IvyBridge"
                ],
                "topology": {
                    "cores": 1,
                    "sockets": 4,
                    "threads": 1
                },
                "vendor": [
                    "Intel"
                ]
            },
            "currentWorkload": 0,
            "freeDisk": 55,
            "freeRam": -1,
            "hostIP": "172.168.1.100",
            "hypervisorHostname": "os100",
            "id": "2",
            "leastDiskAvailable": 47,
            "localDisk": 59,
            "localDiskUsed": 4,
            "localMemory": 1023,
            "localMemoryUsed": 1024,
            "runningVM": 2,
            "service": {
                "host": "os100",
                "id": "9"
            },
            "state": "up",
            "status": "enabled",
            "type": "QEMU",
            "version": 0,
            "virtualCPU": 4,
            "virtualUsedCPU": 2
        }
    ],
    "page_count": 2,
    "total_count": 2,
    "result": true,
    "message": ""
}
```

### 查

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/hypervisor/1?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "CPUInfo": "",
            "currentWorkload": 0,
            "freeDisk": 0,
            "freeRam": 0,
            "hostIP": "",
            "hypervisorHostname": "",
            "id": "",
            "leastDiskAvailable": 0,
            "localDisk": 0,
            "localDiskUsed": 0,
            "localMemory": 0,
            "localMemoryUsed": 0,
            "runningVM": 0,
            "service": "",
            "state": "",
            "status": "",
            "type": "",
            "version": 0,
            "virtualCPU": 0,
            "virtualUsedCPU": 0
        }
    ],
    "result": true,
    "message": ""
}
```
************

# 11.镜像 查删

### 查list

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/image?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "additionalProperties": {
                "owner_user_name": "admin",
                "base_image_ref": "",
                "root_device_name": "/dev/vda",
                "boot_roles": "admin",
                "owner_project_name": "admin",
                "bdm_v2": "True"
            },
            "architecture": "",
            "checksum": "d41d8cd98f00b204e9800998ecf8427e",
            "containerFormat": "BARE",
            "createdAt": "2018-05-03 20:19:24",
            "directUrl": "",
            "diskFormat": "QCOW2",
            "file": "/v2/images/fc40eacd-1cbf-4330-bcea-2e95ca12800e/file",
            "id": "fc40eacd-1cbf-4330-bcea-2e95ca12800e",
            "instanceUuid": "",
            "isProtected": false,
            "kernelId": "",
            "locations": [],
            "minDisk": 3,
            "minRam": 0,
            "name": "qqq",
            "osDistro": "",
            "osVersion": "",
            "owner": "050688a31bd248a98cfea53e6d7f5c08",
            "ramdiskId": "",
            "schema": "/v2/schemas/image",
            "self": "/v2/images/fc40eacd-1cbf-4330-bcea-2e95ca12800e",
            "size": 0,
            "status": "ACTIVE",
            "tags": [],
            "updatedAt": "2018-05-03 20:19:25",
            "virtualSize": 0,
            "visibility": "PRIVATE"
        },
        {
            "additionalProperties": {
                "description": "最小的操作系统",
                "version": "3.2"
            },
            "architecture": "",
            "checksum": "f8ab98ff5e73ebab884d80c9dc9c7290",
            "containerFormat": "BARE",
            "createdAt": "2018-04-28 15:56:24",
            "directUrl": "",
            "diskFormat": "QCOW2",
            "file": "/v2/images/ba02fde0-fc2f-4f45-9ba1-0724be074598/file",
            "id": "ba02fde0-fc2f-4f45-9ba1-0724be074598",
            "instanceUuid": "",
            "isProtected": false,
            "kernelId": "",
            "locations": [],
            "minDisk": 0,
            "minRam": 0,
            "name": "cirros",
            "osDistro": "",
            "osVersion": "",
            "owner": "050688a31bd248a98cfea53e6d7f5c08",
            "ramdiskId": "",
            "schema": "/v2/schemas/image",
            "self": "/v2/images/ba02fde0-fc2f-4f45-9ba1-0724be074598",
            "size": 13267968,
            "status": "ACTIVE",
            "tags": [],
            "updatedAt": "2018-05-04 16:36:18",
            "virtualSize": 0,
            "visibility": "PUBLIC"
        },
        {
            "additionalProperties": {
                "description": "最受欢迎的操作系统",
                "version": "7.2",
                "hw_qemu_guest_agent": "yes"
            },
            "architecture": "",
            "checksum": "bf603532002cb4d60b8a3d6c35330716",
            "containerFormat": "BARE",
            "createdAt": "2018-03-27 18:46:29",
            "directUrl": "",
            "diskFormat": "QCOW2",
            "file": "/v2/images/c74c1e93-7a20-4999-b53b-0bc208c54f45/file",
            "id": "c74c1e93-7a20-4999-b53b-0bc208c54f45",
            "instanceUuid": "",
            "isProtected": false,
            "kernelId": "",
            "locations": [],
            "minDisk": 0,
            "minRam": 0,
            "name": "centos",
            "osDistro": "",
            "osVersion": "",
            "owner": "050688a31bd248a98cfea53e6d7f5c08",
            "ramdiskId": "",
            "schema": "/v2/schemas/image",
            "self": "/v2/images/c74c1e93-7a20-4999-b53b-0bc208c54f45",
            "size": 610776576,
            "status": "ACTIVE",
            "tags": [],
            "updatedAt": "2018-03-27 18:50:21",
            "virtualSize": 0,
            "visibility": "PUBLIC"
        }
    ],
    "page_count": 3,
    "total_count": 3,
    "result": true,
    "message": ""
}
```

### 查

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/image/c74c1e93-7a20-4999-b53b-0bc208c54f45?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "additionalProperties": {
                "description": "最受欢迎的操作系统",
                "version": "7.2",
                "hw_qemu_guest_agent": "yes"
            },
            "architecture": "",
            "checksum": "bf603532002cb4d60b8a3d6c35330716",
            "containerFormat": "BARE",
            "createdAt": "2018-03-27 18:46:29",
            "directUrl": "",
            "diskFormat": "QCOW2",
            "file": "/v2/images/c74c1e93-7a20-4999-b53b-0bc208c54f45/file",
            "id": "c74c1e93-7a20-4999-b53b-0bc208c54f45",
            "instanceUuid": "",
            "isProtected": false,
            "kernelId": "",
            "locations": [],
            "minDisk": 0,
            "minRam": 0,
            "name": "centos",
            "osDistro": "",
            "osVersion": "",
            "owner": "050688a31bd248a98cfea53e6d7f5c08",
            "ramdiskId": "",
            "schema": "/v2/schemas/image",
            "self": "/v2/images/c74c1e93-7a20-4999-b53b-0bc208c54f45",
            "size": 610776576,
            "status": "ACTIVE",
            "tags": [],
            "updatedAt": "2018-03-27 18:50:21",
            "virtualSize": 0,
            "visibility": "PUBLIC"
        }
    ],
    "result": true,
    "message": ""
}
```

### 删

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/image/04d7a1d3-78d8-4a8a-af44-1826a45f92eb?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;delete<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "result": true,
    "message": "镜像id = 04d7a1d3-78d8-4a8a-af44-1826a45f92eb ，删除成功"
}
```
************

# 12.网络 增删改查

### 增

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/network

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;post<br/>

三，参数<br/>

```xml
{
    "name": "net111",
    "projectId": "050688a31bd248a98cfea53e6d7f5c08",
    "region": "RegionOne"
}
```

四，验证结果

```xml
{
    "result": true,
    "message": "资源添加成功"
}
```

### 查list

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/network?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "MTU": 1450,
            "adminStateUp": true,
            "availabilityZoneHints": [],
            "availabilityZones": [
                "nova"
            ],
            "id": "1210560c-95b5-4a27-925c-cd02e6bf9f7b",
            "name": "net_10.3",
            "networkType": "VXLAN",
            "neutronSubnets": [
                {
                    "DHCPEnabled": true,
                    "allocationPools": [
                        {
                            "end": "10.3.255.254",
                            "start": "10.3.0.2"
                        }
                    ],
                    "cidr": "10.3.0.0/16",
                    "dnsNames": [
                        "202.106.0.20"
                    ],
                    "gateway": "10.3.0.1",
                    "hostRoutes": [],
                    "id": "3253e26e-f5a7-4e71-be38-d02a44d0c1e5",
                    "ipVersion": "V4",
                    "ipv6AddressMode": "",
                    "ipv6RaMode": "",
                    "name": "net_10.3",
                    "networkId": "1210560c-95b5-4a27-925c-cd02e6bf9f7b",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                }
            ],
            "providerPhyNet": "",
            "providerSegID": "75",
            "routerExternal": false,
            "shared": false,
            "status": "ACTIVE",
            "subnets": [
                "3253e26e-f5a7-4e71-be38-d02a44d0c1e5"
            ],
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "MTU": 1450,
            "adminStateUp": true,
            "availabilityZoneHints": [],
            "availabilityZones": [
                "nova"
            ],
            "id": "2037b8e6-fb57-42c0-8312-f2148f805f6f",
            "name": "net_10.2",
            "networkType": "VXLAN",
            "neutronSubnets": [
                {
                    "DHCPEnabled": true,
                    "allocationPools": [
                        {
                            "end": "10.2.255.254",
                            "start": "10.2.0.2"
                        }
                    ],
                    "cidr": "10.2.0.0/16",
                    "dnsNames": [
                        "202.106.0.20"
                    ],
                    "gateway": "10.2.0.1",
                    "hostRoutes": [],
                    "id": "47d1b384-9b29-49a6-8c15-239bc3809b94",
                    "ipVersion": "V4",
                    "ipv6AddressMode": "",
                    "ipv6RaMode": "",
                    "name": "net_10.2",
                    "networkId": "2037b8e6-fb57-42c0-8312-f2148f805f6f",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                }
            ],
            "providerPhyNet": "",
            "providerSegID": "69",
            "routerExternal": false,
            "shared": false,
            "status": "ACTIVE",
            "subnets": [
                "47d1b384-9b29-49a6-8c15-239bc3809b94"
            ],
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "MTU": 1500,
            "adminStateUp": true,
            "availabilityZoneHints": [],
            "availabilityZones": [
                "nova"
            ],
            "id": "3086963b-177c-486c-8e2a-3a9cc711da91",
            "name": "provider",
            "networkType": "FLAT",
            "neutronSubnets": [
                {
                    "DHCPEnabled": true,
                    "allocationPools": [
                        {
                            "end": "172.168.1.45",
                            "start": "172.168.1.36"
                        }
                    ],
                    "cidr": "172.168.1.0/24",
                    "dnsNames": [
                        "202.106.0.20"
                    ],
                    "gateway": "172.168.1.1",
                    "hostRoutes": [],
                    "id": "33da7e2b-2df4-4297-b6fa-06d3983204a8",
                    "ipVersion": "V4",
                    "ipv6AddressMode": "",
                    "ipv6RaMode": "",
                    "name": "subnet_172.168",
                    "networkId": "3086963b-177c-486c-8e2a-3a9cc711da91",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                }
            ],
            "providerPhyNet": "provider",
            "providerSegID": "",
            "routerExternal": true,
            "shared": true,
            "status": "ACTIVE",
            "subnets": [
                "33da7e2b-2df4-4297-b6fa-06d3983204a8"
            ],
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "MTU": 1450,
            "adminStateUp": true,
            "availabilityZoneHints": [],
            "availabilityZones": [
                "nova"
            ],
            "id": "b891cc25-e4bd-4caa-95de-eebaa21b7d96",
            "name": "selfservice",
            "networkType": "VXLAN",
            "neutronSubnets": [
                {
                    "DHCPEnabled": true,
                    "allocationPools": [
                        {
                            "end": "10.1.1.254",
                            "start": "10.1.1.2"
                        }
                    ],
                    "cidr": "10.1.1.0/24",
                    "dnsNames": [
                        "202.106.0.20"
                    ],
                    "gateway": "10.1.1.1",
                    "hostRoutes": [],
                    "id": "da4d0ea7-a8f1-426f-8f95-d193dc7dd70e",
                    "ipVersion": "V4",
                    "ipv6AddressMode": "",
                    "ipv6RaMode": "",
                    "name": "subnet_10.1.1",
                    "networkId": "b891cc25-e4bd-4caa-95de-eebaa21b7d96",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                }
            ],
            "providerPhyNet": "",
            "providerSegID": "56",
            "routerExternal": false,
            "shared": false,
            "status": "ACTIVE",
            "subnets": [
                "da4d0ea7-a8f1-426f-8f95-d193dc7dd70e"
            ],
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "MTU": 1450,
            "adminStateUp": true,
            "availabilityZoneHints": [],
            "availabilityZones": [],
            "id": "c0fd47e8-60f1-48dc-a000-6e2aa4d64dde",
            "name": "net111",
            "networkType": "VXLAN",
            "neutronSubnets": [],
            "providerPhyNet": "",
            "providerSegID": "78",
            "routerExternal": false,
            "shared": false,
            "status": "ACTIVE",
            "subnets": [],
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        }
    ],
    "page_count": 5,
    "total_count": 5,
    "result": true,
    "message": ""
}
```

### 查

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/network/1210560c-95b5-4a27-925c-cd02e6bf9f7b?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "MTU": 1450,
            "adminStateUp": true,
            "availabilityZoneHints": [],
            "availabilityZones": [
                "nova"
            ],
            "id": "1210560c-95b5-4a27-925c-cd02e6bf9f7b",
            "name": "net_10.3",
            "networkType": "VXLAN",
            "neutronSubnets": [
                {
                    "DHCPEnabled": true,
                    "allocationPools": [
                        {
                            "end": "10.3.255.254",
                            "start": "10.3.0.2"
                        }
                    ],
                    "cidr": "10.3.0.0/16",
                    "dnsNames": [
                        "202.106.0.20"
                    ],
                    "gateway": "10.3.0.1",
                    "hostRoutes": [],
                    "id": "3253e26e-f5a7-4e71-be38-d02a44d0c1e5",
                    "ipVersion": "V4",
                    "ipv6AddressMode": "",
                    "ipv6RaMode": "",
                    "name": "net_10.3",
                    "networkId": "1210560c-95b5-4a27-925c-cd02e6bf9f7b",
                    "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
                }
            ],
            "providerPhyNet": "",
            "providerSegID": "75",
            "routerExternal": false,
            "shared": false,
            "status": "ACTIVE",
            "subnets": [
                "3253e26e-f5a7-4e71-be38-d02a44d0c1e5"
            ],
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        }
    ],
    "result": true,
    "message": ""
}
```

### 改

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/network/c0fd47e8-60f1-48dc-a000-6e2aa4d64dde

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;put<br/>

三，参数<br/>

```xml
{
    "name": "网1",
    "adminStateUp": false,
    "region": "RegionOne"
}
```

四，验证结果

```xml
{
    "result": true,
    "message": "资源修改成功"
}
```

### 删

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/network/c0fd47e8-60f1-48dc-a000-6e2aa4d64dde?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;delete<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "result": true,
    "message": "网络id = c0fd47e8-60f1-48dc-a000-6e2aa4d64dde ，删除成功"
}
```
************

# 13.子网 增删改查

### 增

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/subnet

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;post<br/>

三，参数<br/>

```xml
{
    "name": "sub192",
    "projectId": "050688a31bd248a98cfea53e6d7f5c08",
    "networkId": "b9802db7-efea-465b-9830-3e121226ae43",
    "cidr": "192.168.128.0/24",
    "poolStart": "",
    "poolEnd": "",
    "gateway": "",
    "dnsNames": "202.106.0.20",
    "region": "RegionOne"
}
```

gateway:""自动制定网关 gateway:"none"禁用网关

四，验证结果

```xml
{
    "result": true,
    "message": "资源添加成功"
}
```

### 查list

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/subnet?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "DHCPEnabled": true,
            "allocationPools": [
                {
                    "end": "10.3.255.254",
                    "start": "10.3.0.2"
                }
            ],
            "cidr": "10.3.0.0/16",
            "dnsNames": [
                "202.106.0.20"
            ],
            "gateway": "10.3.0.1",
            "hostRoutes": [],
            "id": "3253e26e-f5a7-4e71-be38-d02a44d0c1e5",
            "ipVersion": "V4",
            "ipv6AddressMode": "",
            "ipv6RaMode": "",
            "name": "net_10.3",
            "networkId": "1210560c-95b5-4a27-925c-cd02e6bf9f7b",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "DHCPEnabled": true,
            "allocationPools": [
                {
                    "end": "172.168.1.45",
                    "start": "172.168.1.36"
                }
            ],
            "cidr": "172.168.1.0/24",
            "dnsNames": [
                "202.106.0.20"
            ],
            "gateway": "172.168.1.1",
            "hostRoutes": [],
            "id": "33da7e2b-2df4-4297-b6fa-06d3983204a8",
            "ipVersion": "V4",
            "ipv6AddressMode": "",
            "ipv6RaMode": "",
            "name": "subnet_172.168",
            "networkId": "3086963b-177c-486c-8e2a-3a9cc711da91",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "DHCPEnabled": true,
            "allocationPools": [
                {
                    "end": "10.2.255.254",
                    "start": "10.2.0.2"
                }
            ],
            "cidr": "10.2.0.0/16",
            "dnsNames": [
                "202.106.0.20"
            ],
            "gateway": "10.2.0.1",
            "hostRoutes": [],
            "id": "47d1b384-9b29-49a6-8c15-239bc3809b94",
            "ipVersion": "V4",
            "ipv6AddressMode": "",
            "ipv6RaMode": "",
            "name": "net_10.2",
            "networkId": "2037b8e6-fb57-42c0-8312-f2148f805f6f",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "DHCPEnabled": true,
            "allocationPools": [
                {
                    "end": "192.168.128.254",
                    "start": "192.168.128.2"
                }
            ],
            "cidr": "192.168.128.0/24",
            "dnsNames": [
                "202.106.0.20"
            ],
            "gateway": "192.168.128.1",
            "hostRoutes": [],
            "id": "89c52276-f75e-4d9b-a949-f41d5b0f6b95",
            "ipVersion": "V4",
            "ipv6AddressMode": "",
            "ipv6RaMode": "",
            "name": "",
            "networkId": "b9802db7-efea-465b-9830-3e121226ae43",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        },
        {
            "DHCPEnabled": true,
            "allocationPools": [
                {
                    "end": "10.1.1.254",
                    "start": "10.1.1.2"
                }
            ],
            "cidr": "10.1.1.0/24",
            "dnsNames": [
                "202.106.0.20"
            ],
            "gateway": "10.1.1.1",
            "hostRoutes": [],
            "id": "da4d0ea7-a8f1-426f-8f95-d193dc7dd70e",
            "ipVersion": "V4",
            "ipv6AddressMode": "",
            "ipv6RaMode": "",
            "name": "subnet_10.1.1",
            "networkId": "b891cc25-e4bd-4caa-95de-eebaa21b7d96",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        }
    ],
    "page_count": 5,
    "total_count": 5,
    "result": true,
    "message": ""
}
```

### 查

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/subnet/3253e26e-f5a7-4e71-be38-d02a44d0c1e5?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "DHCPEnabled": true,
            "allocationPools": [
                {
                    "end": "10.3.255.254",
                    "start": "10.3.0.2"
                }
            ],
            "cidr": "10.3.0.0/16",
            "dnsNames": [
                "202.106.0.20"
            ],
            "gateway": "10.3.0.1",
            "hostRoutes": [],
            "id": "3253e26e-f5a7-4e71-be38-d02a44d0c1e5",
            "ipVersion": "V4",
            "ipv6AddressMode": "",
            "ipv6RaMode": "",
            "name": "net_10.3",
            "networkId": "1210560c-95b5-4a27-925c-cd02e6bf9f7b",
            "tenantId": "050688a31bd248a98cfea53e6d7f5c08"
        }
    ],
    "result": true,
    "message": ""
}
```


### 改

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/subnet/89c52276-f75e-4d9b-a949-f41d5b0f6b95

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;put<br/>

三，参数<br/>

```xml
{
    "name": "sub19",
    "poolStart": "",
    "poolEnd": "",
    "gateway": "",
    "dnsNames": "202.106.0.20",
    "region": "RegionOne"
}
```
```xml
{
    "name": "sub19",
    "poolStart": "192.168.128.3",
    "poolEnd": "192.168.128.254",
    "gateway": "192.168.128.2",
    "dnsNames": "202.106.0.20",
    "region": "RegionOne"
}
```
修改时禁用网关不生效?

四，验证结果

```xml
{
    "result": true,
    "message": "资源修改成功"
}
```

### 删

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/subnet/89c52276-f75e-4d9b-a949-f41d5b0f6b95?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;delete<br/>

三，参数<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "result": true,
    "message": "子网id = 89c52276-f75e-4d9b-a949-f41d5b0f6b95 ，删除成功"
}
```
************

## 14.路由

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

## 15.端口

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

## 16.项目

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
## 17.区域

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
## 18.角色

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
# 19.定制安装 userdata 增删改查

************
# 20.主机 列表

### 查list

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/host?region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "binary": "nova-consoleauth",
            "disabledReason": "",
            "dorcedDown": "",
            "host": "os99",
            "id": "1",
            "state": "UP",
            "status": "ENABLED",
            "updatedAt": "2018-05-04 14:22:09",
            "zone": "internal"
        },
        {
            "binary": "nova-conductor",
            "disabledReason": "",
            "dorcedDown": "",
            "host": "os99",
            "id": "2",
            "state": "UP",
            "status": "ENABLED",
            "updatedAt": "2018-05-04 14:22:10",
            "zone": "internal"
        },
        {
            "binary": "nova-scheduler",
            "disabledReason": "",
            "dorcedDown": "",
            "host": "os99",
            "id": "4",
            "state": "UP",
            "status": "ENABLED",
            "updatedAt": "2018-05-04 14:22:12",
            "zone": "internal"
        },
        {
            "binary": "nova-compute",
            "disabledReason": "",
            "dorcedDown": "",
            "host": "os99",
            "id": "8",
            "state": "UP",
            "status": "ENABLED",
            "updatedAt": "2018-05-04 14:22:12",
            "zone": "通用型.信息中心机房"
        },
        {
            "binary": "nova-compute",
            "disabledReason": "",
            "dorcedDown": "",
            "host": "os100",
            "id": "9",
            "state": "UP",
            "status": "ENABLED",
            "updatedAt": "2018-05-04 14:22:07",
            "zone": "计算型.信息中心机房"
        }
    ],
    "page_count": 5,
    "total_count": 5,
    "result": true,
    "message": ""
}
```

### 查list计算节点

一，输入验证地址 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://172.168.1.199:18082/api/v1/host?type=nova-compute&region=RegionOne

二，选择请求方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get<br/>

三，参数<br/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;无

四，验证结果

```xml
{
    "data": [
        {
            "binary": "nova-compute",
            "disabledReason": "",
            "dorcedDown": "",
            "host": "os99",
            "id": "8",
            "state": "UP",
            "status": "ENABLED",
            "updatedAt": "2018-05-07 16:57:59",
            "zone": "通用型.信息中心机房"
        },
        {
            "binary": "nova-compute",
            "disabledReason": "",
            "dorcedDown": "",
            "host": "os100",
            "id": "9",
            "state": "UP",
            "status": "ENABLED",
            "updatedAt": "2018-05-07 16:57:58",
            "zone": "计算型.信息中心机房"
        }
    ],
    "page_count": 2,
    "total_count": 2,
    "result": true,
    "message": ""
}
```
************
## 21.租户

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
## 22.用户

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
# 23.审批任务 增删改查 审核
************
# 24.操作日志 增删改查

************
## 25.图表新需求／控制台／控制台日志

************
### 按照虚拟机状态查询虚拟机数量
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   http://127.0.0.1:18082/api/v1/instance/vrmCountByStatus?region=RegionOne<br />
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
            "active":3
        }
    ],
    "total":3,
    "result":true,
    "message":""
}
```
### 获取指定虚拟机的控制台
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  http://127.0.0.1:18082/api/v1/instance/console/3887e417-0af0-46e9-a2f7-d116eec834cc?region=RegionOne<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    get<br/>
三，参数<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
	serverid ：3887e417-0af0-46e9-a2f7-d116eec834cc
<br>
四，验证结果

```xml
{
    "URL":"http://172.168.1.99:6080/vnc_auto.html?token=349f344b-e3af-4766-b019-dd1b926c5ec9",
    "type":"NOVNC",
    "result":true,
    "message":""
}
```
### 获取指定虚拟机的控制台日志
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  http://127.0.0.1:18082/api/v1/instance/logout/3887e417-0af0-46e9-a2f7-d116eec834cc?region=RegionOne&lineNum=20<br />
二，选择请求方式<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    get<br/>
三，参数<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
	serverid ：3887e417-0af0-46e9-a2f7-d116eec834cc<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
	lineNum ：20
<br>
四，验证结果

```xml
{
    "data":" sunfangfang login: [ 331.538977] cloud-init[1022]: Cloud-init v. 0.7.9 running 'modules:config' at Fri, 11 May 2018 03:00:56 +0000. Up 322.70 seconds. [ 368.320012] cloud-init[1536]: Cloud-init v. 0.7.9 running 'modules:final' at Fri, 11 May 2018 03:01:35 +0000. Up 361.57 seconds. ci-info: no authorized ssh keys fingerprints found for user centos. [ 369.914008] cloud-init[1536]: ci-info: no authorized ssh keys fingerprints found for user centos. ec2:  ec2: ############################################################# ec2: -----BEGIN SSH HOST KEY FINGERPRINTS----- ec2: 256 67:fa:8b:9f:0b:d9:7a:25:de:8e:10:8b:a0:6d:ae:d0 (ECDSA) ec2: 256 45:94:f2:39:65:77:0c:31:52:4d:d4:26:e5:35:80:89 (ED25519) ec2: 2048 de:7d:0b:bd:ec:f5:52:05:37:e8:0d:6c:a4:31:be:a6 (RSA) ec2: -----END SSH HOST KEY FINGERPRINTS----- ec2: ############################################################# -----BEGIN SSH HOST KEY KEYS----- ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBCcpgKhZHrUQeLReMwHMWg2kQGUGgaJVvt2gdMRednV1UyBADcQt+KSB608K5YaSBGcx/XnA2CyypN86OTHmKpU=  ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDctoixqvxob7FSzoloxOqwjUVRKQ1pQ7mvt/kRBbHD5  ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDIaS5VRYoMwFgSb8EpEg6AmDap9BMNk2rONCungvAWecgIeQZNsOUHgW59yHHieeibBKoS4k/JF/ZAX2c+NIgtn1QWHk1t9qTg/zV7HgG0Z7Boan0uaFPzVNk4c7j7RE6SfYnIDfi2leyOEKduMlUK+4OFk4BjLFzYNw0JraQDbfBjD4xFbEMjz53Be9B8YEW70B0NltqTWz22cSHYSc9I/Z92Ao8f04CCY0OFAoNd1J7Lq8a46e6d/F5bF0ekwMzOmSKovdDavFkfzbgD9i/ikxMKS3BoSHZv7OuiyOgiitMR6hQXTRmF4+R/1/sGjRniNbmK/qKHHR6IkCi0eVnd  -----END SSH HOST KEY KEYS----- [ 373.059264] cloud-init[1536]: Cloud-init v. 0.7.9 finished at Fri, 11 May 2018 03:01:45 +0000. Datasource DataSourceOpenStack [net,ver=2]. Up 372.49 seconds ",
    "result":true,
    "message":""
}
```

### 获取节点信息
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  http://127.0.0.1:18082/api/v1/host/hostInfo?region=RegionOne<br />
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
            "DOWN":0,
            "UP":5,
            "UNRECOGNIZED":0
        }
    ],
    "total":5,
    "result":true,
    "message":""
}
```
### 获取物理机资源信息
一，输入验证地址 <br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  http://127.0.0.1:18082/api/v1/host/statistics?region=RegionOne<br />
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
            "count":2,
            "currentWorkload":0,
            "freeDisk":106,
            "freeRam":9214,
            "leastAvailableDisk":91,
            "local":118,
            "localUsed":12,
            "memory":11262,
            "memoryUsed":2048,
            "runningVM":4,
            "virtualCPU":12,
            "virtualUsedCPU":4
        }
    ],
    "result":true,
    "message":""
}
```