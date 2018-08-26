Welcome to the jquery.cascade wiki!  
  
#### 小结
1.如何将插件中的变量或方法返回出去（加回调函数）  
2.如何用js修改hover样式（$().hover()方法)  
3.如何防止事件委托触发多次（$().off().on()，先解绑事件再重新绑定）  
  
当需要在调用插件后进行链式调用jQuery API时，则需要将jQuery对象return出去  
```
$.fn.selector = function(opts){
     return this.each(function(){
          new Selector($(this), opts)
     })
}
```
不需要的话，则省略return this.each()，直接new即可  
```
$.fn.picker = function(opts){
      new Selector($(this), opts)
      // 想立即回调则在这里用 opts.callback(result)
     // 想在某次操作后再回调，例如我在getFullAddress()里执行回调，则在该方法内调用
  }
```