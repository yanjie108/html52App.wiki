
### 引用  
在页面逻辑js中引入  
`let apiobj=this.getApi();`

### 交互 

#### 显示消息提示框  
`apiobj.showToast(text)  `  
参数  
text  

| 属性 	| 类型 	| 默认值 | 必填 	| 说明 	|  
|------	|------	|--------|------|------	|  
| text  | string| | 是 | 提示的内容    |   |  

#### alert 警告框
`apiobj.alert(msg,title,callback)  `  
参数  

| 属性 	| 类型 	| 默认值 | 必填 	| 说明 	|  
|------	|------	|--------|------	|------	|  
| text  | string|    | 是 |   | 提示的内容    |      |  
| title  | string|   | 否 |    | 提示的标题    |      |  
| callback  | function |  | 否     | 回调函数    | 用户点击确定后回调    |  

#### comfirm 确认框
`apiobj.comfirm(msg,title,callback)  `  
参数  

| 属性 	| 类型 	| 默认值 | 必填 	| 说明 	|  
|------	|------	|--------|------	|------	|  
| text  | string|    | 是 |   | 提示的内容    |      |  
| title  | string|   | 否 |    | 提示的标题    |      |  
| callback  | function  | | 否     | 回调函数    | 用户点击确定或取消后回调    |  

#### showLoading 等待框
`apiobj.showLoading(loadingtext)  `  
参数  

| 属性 	| 类型 	| 默认值 | 必填 	| 说明 	|  
|------	|------	|--------|------	|------	|  
| loadingtext  | string|    | 否 |   | 提示的内容    |      |   

`apiobj.hideLoading()  `  

关闭等待框
 
