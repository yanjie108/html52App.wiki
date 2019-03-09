# 基础
## 基础
### 交互 

**显示消息提示框**  
`wx.showToast(text)  `  
参数  

| 属性 	| 类型 	| 默认值 	| 必填 	| 说明 	|  
|------	|------	|--------	|------	|------	|  
| 1    	| 2    	| 3      	| 4    	| 5    	|  
| a1   	| a2   	| a3     	| a4   	| a5   	|  
|      	|      	|        	|      	|      	|  


属性	类型	默认值	必填	说明	最低版本  
title	string		是	提示的内容	  
icon	string	'success'	否	图标	  
image	string		否	自定义图标的本地路径，image 的优先级高于 icon	1.1.0  
duration	number	1500	否	提示的延迟时间	  
mask	boolean	false	否	是否显示透明蒙层，防止触摸穿透	  
success	function		否	接口调用成功的回调函数	  
fail	function		否	接口调用失败的回调函数	  
complete	function		否	接口调用结束的回调函数（调用成功、失败都会执行）	  
