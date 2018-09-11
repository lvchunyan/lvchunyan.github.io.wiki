前端快速开发手册 [asoco书册](http://dashboard.asoco.com.cn/#/%E5%89%8D%E7%AB%AF/%E5%89%8D%E7%AB%AF%E5%BF%AB%E9%80%9F%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C)

前端项目模板地址 [模板地址](http://gitlab.asoco.com.cn/yaojiewei/vue-template)



### 1. vue A对象赋值给B对象，修改B属性会影响到A问题：
* 由于写惯了后台代码，对于前端中A对象赋值给B对象，修改B属性会影响到A问题开始以为会像后台代码一样重新创建一个引用对象。
* 实际在vue中  this.A = this.B,没有进行深层赋值，只是把this.A的地址指向了与this.B相同的地址，所有对于A的修改会影响到B。
* 解决相互影响的思路是在this.A必须是新建的一个对象，这样才能保证不被指向同一地址，属性修改不会相互影响。
解决方式:     **this.A=JSON.parse(JSON.stringify(this.B));**
* 将对象转成字符串剔除对象属性后,再转换成对象赋值，这样能解决指向相同地址修改会相互影响的问题。

* 通过 Object.assign() 这个属性来进行复制:this.A = Object.assign({}, this.B);

### 2.解决iView中时间控件选择的时间总是少一天的问题
获取时间的方式不对，用v-mode绑定获取的时间好像叫utc时间，如果要想获取正确的时间，需通过@on-change事件来绑定即可，(注意，用@on-change来获取时间的时候，就不能加v-model了，不然获取的时间还是老样子)，代码如下：
```
<DatePicker type="date" @on-change="getStartTime" placeholder="选择日期" style="width: 200px"></DatePicker>

getStartTime: function (starTime) {
 console.log(startTime)
},
```



### 3.vue路由的两种模式，hash与history
      对于Vue 这类渐进式前端开发框架，为了构建SPA（单页面应用），需要引入前端路由系统，这也就是Vue-router存在的意义。前端路由的核心，就在于——— 改变视图的同时不会向后端发出请求。
   一、为了达到这个目的，浏览器提供了以下两种支持：

       1、hash ——即地址栏URL中的#符号（此hsah 不是密码学里的散列运算）。

          比如这个URL：http://www.abc.com/#/hello, hash 的值为#/hello。它的特点在于：hash 虽然出现URL中，但不会被包含在HTTP请求中，对后端完全没有影响，因此改变hash不会重新加载页面。

       2、history ——利用了HTML5 History Interface 中新增的pushState() 和replaceState() 方法。（需要特定浏览器支持）

            这两个方法应用于浏览器的历史记录站，在当前已有的back、forward、go 的基础之上，它们提供了对历史记录进行修改的功能。只是当它们执行修改是，虽然改变了当前的URL，但你浏览器不会立即向后端发送请求。

           history模式，会出现404 的情况，需要后台配置。
``` 

window.history.pushState(state, title, url) 
// state：需要保存的数据，这个数据在触发popstate事件时，可以在event.state里获取
// title：标题，基本没用，一般传 null
// url：设定新的历史记录的 url。新的 url 与当前 url 的 origin 必须是一樣的，否则会抛出错误。url可以是绝对路径，也可以是相对路径。
//如 当前url是 https://www.baidu.com/a/,执行history.pushState(null, null, './qq/')，则变成 https://www.baidu.com/a/qq/，
//执行history.pushState(null, null, '/qq/')，则变成 https://www.baidu.com/qq/

window.history.replaceState(state, title, url)
// 与 pushState 基本相同，但她是修改当前历史记录，而 pushState 是创建新的历史记录

window.addEventListener("popstate", function() {
    // 监听浏览器前进后退事件，pushState 与 replaceState 方法不会触发              
});

window.history.back() // 后退
window.history.forward() // 前进
window.history.go(1) // 前进一步，-2为后退两步，window.history.lengthk可以查看当前历史堆栈中页面的数量

```

    二、404 错误

          1、hash模式下，仅hash符号之前的内容会被包含在请求中，如 http://www.abc.com, 因此对于后端来说，即使没有做到对路由的全覆盖，也不会返回404错误；

          2、history模式下，前端的url必须和实际向后端发起请求的url 一致，如http://www.abc.com/book/id 。如果后端缺少对/book/id 的路由处理，将返回404错误。 
