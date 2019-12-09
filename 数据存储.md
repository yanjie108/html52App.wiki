
### 引用  
在页面逻辑js中引入  
`let apiobj=this.getApi();`


### 数据存储  
`apiobj.setStorage(key,value)`  
将数据存储在本地指定的 key 中。会覆盖掉原来该 key 对应的内容。单个 key 允许存储的最大数据长度为 1MB，所有数据存储上限为 10MB。  

`apiobj.removeStorage(key)`   
从本地数据存储中移除指定 key

`apiobj.getStorage(key)`   
从本地数据存储中获取指定 key 的内容

`apiobj.clearStorage()`   
  清理本地数据存储
