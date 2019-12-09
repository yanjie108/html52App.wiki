
### 引用  
在页面逻辑js中引入  
`let apiobj=this.getApi();`

### 交互 

#### 显示消息提示框  
`apiobj.showToast(text)  `  
 
| 参数  	| 类型 	| 默认值 | 必填 	| 说明 	|  
|------	|------	|--------|------|------	|  
| text  | string| | 是 | 提示的内容    |   |  

`apiobj.showToast(Object options)  `  
 
| 参数  	| 类型 	| 默认值 | 必填 	| 说明 	|  
|------	|------	|--------|------|------	|  
| type  | string| | 是 | 图标类型 success,error,fail    |   |  
| text  | string| | 是 | 提示的内容    |   |  

#### alert 警告框
`apiobj.alert(msg,title,callback)  `  
  
| 参数 	| 类型 	| 默认值 | 必填 	| 说明 	|  
|------	|------	|--------|------	|------	|  
| text  | string|    | 是 |   | 提示的内容    |      |  
| title  | string|   | 否 |    | 提示的标题    |      |  
| callback  | function |  | 否     | 回调函数    | 用户点击确定后回调    |  

#### confirm 确认框
`apiobj.confirm(msg,title,callback)  `   

| 参数 	| 类型 	| 默认值 | 必填 	| 说明 	|  
|------	|------	|--------|------	|------	|  
| text  | string|    | 是 |   | 提示的内容    |      |  
| title  | string|   | 否 |    | 提示的标题    |      |  
| callback  | function  | | 否     | 回调函数    | 用户点击确定或取消后回调    |  

#### showLoading 等待框
`apiobj.showLoading(loadingtext)  `    

| 参数 	| 类型 	| 默认值 | 必填 	| 说明 	|  
|------	|------	|--------|------	|------	|  
| loadingtext  | string|    | 否 |   | 提示的内容    |      |   

`apiobj.hideLoading()  ` 关闭等待框
 
#### showActionSheet  
`apiobj.showActionSheet(groups,title,callback)`

| 参数 	| 类型 	| 默认值 | 必填 	| 说明 	|  
|------	|------	|--------|------	|------	|  
| groups  | Array.<string> |    | 是 |   | 操作菜单数组    |      |   
| title  | string |  null  | 否 |   | 菜单标题    |  没有标题可写null     |  
| groucallbackps  | function |    | 是 |   | 点击菜单回调    |      |  

举个栗子：   
````
var buttons1 = [
    {
      text: '清仓'
    },
    {
      text: '卖出',
      color: '#FF0000'
    },
    {
      text: '买入',
      dataset:{"action":"buy"}
    }
  ];
var buttons2 = [
    {
      text: '取消'
    }
  ];
var groups = [buttons1, buttons2];
apiobj.showActionSheet(groups,"请您选择要执行的操作。",function(result){
	console.log("actionsheet选择了>>>",JSON.stringify(result))
})

````

#### 模态视图
`apiobj.showModal(html) `    
  
| 参数 	| 类型 	| 默认值 | 必填 	| 说明 	|  
|------	|------	|--------|------|------	|  
| html  | string| | 是 | 模态布局html    |   |  


### 定时器  
`apiobj.setTimeout(function callback, number delay) `    
  
| 参数 	| 类型 	| 默认值 | 必填 	| 说明 	|  
|------	|------	|--------|------|------	|  
| callback  | function| | 是 | 回调函数    |   |  
| delay  | number| | 是 | 延迟的时间，函数的调用会在该延迟之后发生，单位 ms    |   |  

### 网络  
#### 发起请求  
`apiobj.request(settings) `     
`返回值 Promise 对象`  
参数settings 对象描述    

| 名称 	| 类型 	| 默认值 | 必填 	| 说明 	|  
|------	|------	|--------|------|------	|  
| url  | string| | 是 | 服务器接口地址    | 
| data  | string/object | | 否 | 请求的参数 | 
|header	| Object| |否 |	设置请求的 header|  
|method	|string	|GET |	否|	HTTP 请求方法(GET/POST)|	
|dataType|string|json |	否|	返回的数据格式(json/jsonp) |

### 数据存储  
`apiobj.setStorage(key,value)`  
将数据存储在本地指定的 key 中。会覆盖掉原来该 key 对应的内容。单个 key 允许存储的最大数据长度为 1MB，所有数据存储上限为 10MB。  

`apiobj.removeStorage(key)`   
从本地数据存储中移除指定 key

`apiobj.getStorage(key)`   
从本地数据存储中获取指定 key 的内容

`apiobj.clearStorage()`   
  清理本地数据存储




