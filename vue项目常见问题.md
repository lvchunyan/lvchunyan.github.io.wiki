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
