# 服务治理
##### （Service governance）
## 简介
* 微服务架构模式就是将整个Web应用组织为一系列小的Web服务。这些小的Web服务可以独立地编译及部署，并通过各自暴露的API接口相互通讯。它们彼此相互协作，作为一个整体为用户提供功能，却可以独立地进行扩。

## 功能说明

#### 注册中心地址的创建
* 图示

	![](image/1.png)

* 说明

	* 此页面可在注册地址处指定注册中心的端口号及地址。
	* 在复选框中可选所属注册中心的类型。
	* 注册按钮处进行表单验证，检查是否输入地址。
	* 前台输入框输入内容与复选框内容运用axios技术可与后台交互。
	
* 实例

	```
	import { registeredCenter } from '../../api/service';
	```
	* 以`url，center1，center2`传参
	
		```let paramData = {
							url: 'http://'+this.numberValidateForm.url,
							center1: this.selectedOptions3[0],
							center2: this.selectedOptions3[1],
						}
		```
	* 以`let paramData`传参
	
		```registeredCenter(paramData).then(r => {
							console.log(paramData)
							alert(r.data.data)
						}).catch(() => {
							this.$message({
								message: '错误',
								type: 'error'
							});
						})；
		```
		
#### 框架注册中心
* 图示
	
	![](image/2.png)

* 说明
	* 此页面可指定框架名称，框架版本号，以及可添加框架描述信息。
	* 在单选框中可选该框架的版本号。
	* 在创建框架按钮加入表单验证功能，检查是否输入。
	* 前台输入框输入内容与单选框内容运用axios技术可与后台交互以及调用异常提示。
	
* 实例

	```
import { frameCenter } from '../../api/service';
	```
	
	* 以`name，region，desc`传参
	
		```let frameData = {
							name: this.ruleForm.name,
							region: this.ruleForm.region,
							desc: this.ruleForm.desc,
						}
		```
		
	* 以`let frameData`传递参数并用`r`接收参数
	
		```frameCenter(frameData).then(r=> {
							console.log(frameData)
							this.$message({
								message: '注册成功',
								type: 'success'
							});
						}).catch(() => {
							this.$message({
								message: '注册失败',
								type: 'error'
							});
						},)
		```
				
#### 微服务列表及服务详情信息
* 图示
	
	![](image/3.png)

	![](image/4.png)

* 说明
	* 微服务列表页可查看所有注册入系统中的微服务信息（微服务名称，所属应用，注册入注册中心的时间，所属注册中心等信息）。
	* 服务名称处可点击至服务详情页面，服务详情页可查看更为多的该微服务的信息。
	* 搜索条位置可根据微服务名称，应用名称，所属注册中心进行搜索服务。
	
* 实例

	```
	import { getList,getDetails,search } from '../../api/service';
	```
	
	* 搜索条位置以`input5，select`传参，以`r`接收参数
	
		```let searchData = {
				input5: this.input5,  
				select: this.select,
			}
		```

		```search(searchData).then(r => {
				console.log(r.data)
		}).catch(() => {
				this.$message({
				message: '错误',
				type: 'error'
			});
		})
		```
		
	* 列表页跳转详情页以`id`传递参数并用`r`接收参数
	
		```getDetails(this.id).then( r => {
					this.listLoading = false;
					this.service = r.data.data
					console.log(this.service)
				}).catch(() => {
					this.$message({
						message: '错误',
						type: 'error'
					});
				})
		```
	* 列表以`r`接收参数
	
		```getList('/getlist','').then( r => {
					this.users = r.data.data
					this.listLoading = false;
				}).catch(() => {
					this.$message({
						message: '获取用户数据列表失败，请稍后刷新尝试',
						type: 'error'
					});
				})
		```
		
#### 应用列表及添加应用
* 图示
	
	![](image/5.png)

	![](image/6.png)

* 说明
	* 应用列表页可查看所有注册入系统中的应用信息（应用名称，应用描述，应用属性，时间等信息）。
	* 添加按钮可调用添加页面的展示。
	* 搜索条位置可以根据应用名称进行搜索。
	* 前台数据与后台数据能够交互，很好的接收与回传。
	* 在应用添加页面提交按钮点击时进行表单验证处理。
	
* 实例

	```
    import {apprCenter,appList,queryOne} from '../../api/service';
	```
	
	* 搜索条位置以`filters.name`传参，以`r`接收参数
	
		```queryOne(this.filters.name).then( r=> {
					this.users = r.data.data
					this.listLoading = false;
				}).catch(() => {
					this.$message({
						message: '获取应用数据列表失败，请稍后刷新尝试',
						type: 'error'
					});
				})
		```
		
	* 列表页以`r`接收参数
	
		```getApplications() {
				this.listLoading = true;
				console.log(1)
				appList().then( r => {
					this.users = r.data.data;
					console.log(r.data);
					this.listLoading = false;
				}).catch(() => {
					this.$message({
						message: '获取应用数据列表失败，请稍后刷新尝试',
						type: 'error'
					});
				})
		```
	* 应用添加页面以`let para`进行传参
	
		```let para = Object.assign({applicationName,createDate:"" ,applicationDesc:"默认值"}, this.addForm);
		para.createDate = (!para.createDate || para.createDate == '') ? '' : util.formatDate.format(new Date(para.createDate), 'yyyy-MM-dd');
		```

		```apprCenter(para).then( r => {
								alert(r.data.data);
								this.addLoading = false;
								//NProgress.done();
								this.$message({
									message: '提交成功',
									type: 'success'
								});
								this.$refs['addForm'].resetFields();
								this.addFormVisible = false;
								this.getApplications();
							}).catch(() => {
								this.$message({
									message: '注册失败',
									type: 'error'
								});
							},)
						});
		```
		








### 限流

#### 限流策略

	
* 图示

![](image/7.png)

* 说明
	* 此界面是对目前所支持框架的限流策略进行介绍。
	* 目前支持的服务框架有SpringCloud、Dubbo
* 实例

	```
	 import {getCurrentList} from '../../api/service';
	```
	* 列表以`r`接收参数
	```
	 getCurrentList('/getCurrentList','').then( r => {
					this.currentList = r.data.data
					this.listLoading = false;
				}).catch(() => {
				})
	```

#### 参数配置


* 图示

![](image/8.png)

![](image/9.png)

* 说明
	* 参数配置页可查看所有配置的实例信息（限流策略，应用框架，配置参数）。
	* 一个限流策略和其一系列的参数信息组成一条实例
	* 删除实例可通过勾选复选框批量删除
	* 通过添加按钮进入添加界面，选择需要的限流策略，会根据限流策略动态的循环出配置参数
	* 配置参数信息，提交后则新添加一条参数实例
* 实例

	```
	 import { getList ,getParamList,insertExample,batchRemoveExam} from '../../api/service';
	```

	* 限流策略页以`page`传参并用`r`接收参数

		```
		let param = {
	         page: this.page
	       };
		this.listLoading = true;
	       getList('/getServicelist',param).then((res)=>{
	         this.total = res.data.total;
	         this.tableData3 = res.data.data;
	         this.listLoading = false;
	       }).catch(()=>{
	       })
		```	
	* 参数配置页以表单中循环出来的参数信息来进行传参并用`r`接收参数
			
		```let para = Object.assign({}, this.editForm);
             for (let i in this.parameterName) {
               para[this.parameterName[i].label] = this.parameterName[i].value
             }
		```

		``` insertExample('/insertExample', para).then(r => {
               if(r.data.result){
                 this.editLoading = false;
                 this.parameterName=[];
                 this.$refs['editForm'].resetFields();
                 this.editFormVisible = false;
               }
             }).catch(() => {
             })
		```

#### 服务限流

* 图示

![](image/10.png)

![](image/11.png)

* 说明
	* 服务限流页可查看所有服务的限流配置信息，如果未配置则显示为空。
	* 可通过按钮来设置服务是否启动
	* 可通过服务名称、应用框架、是否启用三个条件来对服务进行查询
	* 点击编辑可进入编辑界面
	* 编辑界面的服务名称默认为所选服务的名称，不能修改
	* 实例则通过框架类型自动加载出参数配置模块设置的实例
	* 选择是否启用后提交则配置成功
* 实例
	* 服务限流页和查询都是以`page	，name，frameId，isEnable`传参，以`r`接收参数

		```let param = {
                page: this.page,
                name:this.filters.name,
                frameId:this.filters.frame,
                isEnable:this.filters.isEnable
            };
		```

		```getList('/getlist2',param).then((res)=>{
                this.total = res.data.total;
                this.tableData3 = res.data.data;
                this.listLoading = false;
            }).catch(()=>{
            })
		```
	* 编辑传递`editForm`表单上的数据
                
		```let para = Object.assign({}, this.editForm);
			insertExample('/insert', para).then(r => {
	                    if(r.data.result){
	                        this.editLoading = false;
	                        this.$refs['editForm'].resetFields();
	                        this.editFormVisible = false;
	                    }
	                }).catch(() => {
	                })
			```

### 负载均衡

#### 负载均衡策略
* 图示

![](image/12.png)

* 说明
	* 负载均衡策略界面是对所有支持框架的负载均衡策略的展示(负载均衡策略、应用框架、描述)。
	
* 实例
	```
	 import {getLoadList} from '../../api/service';
	```
	* 列表以`r`接收参数
	```
	 getLoadList('/getLoadList','').then( r => {
					this.loadList = r.data.data
					this.listLoading = false;
				}).catch(() => {
				})
	```

#### 服务负载均衡
* 图示

![](image/13.png)

![](image/14.png)

* 说明
	* 服务负载均衡页可查看所有服务的负载均衡配置信息，如果未配置则显示为空。
	* 可通过按钮来设置服务是否启动
	* 可通过服务名称、应用框架、是否启用三个条件来对服务进行查询
	* 点击编辑可进入编辑界面
	* 编辑界面的服务名称默认为所选服务的名称，不能修改
	* 通过所选择的的框架自动加载出对应的负载均衡策略
	* 选择策略、是否启用后提交则配置成功
	
* 实例
	
	* 服务负载均衡页和查询与限流页相同都是以`page	，name，frameId，isEnable`传参，以`r`接收参数

		```let param = {
                page: this.page,
                name:this.filters.name,
                frameId:this.filters.frame,
                isEnable:this.filters.isEnable
            };
		```

		```getList('/getlist2',param).then((res)=>{
                this.total = res.data.total;
                this.tableData3 = res.data.data;
                this.listLoading = false;
            }).catch(()=>{
            })
		```
	* 编辑则传递表单上的数据
                
		```let para = Object.assign({}, this.editForm);
			insertExample('/insert', para).then(r => {
	                    if(r.data.result){
	                        this.editLoading = false;
	                        this.$refs['editForm'].resetFields();
	                        this.editFormVisible = false;
	                    }
	                }).catch(() => {
	                })
			```


未完待续

## 开发人员

- 房翼乔 
- 朱敏
