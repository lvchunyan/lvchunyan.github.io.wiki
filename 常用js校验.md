**电话号码：**
```
util.isPhoneNumber = (str) => {
    let reg = /^1(3[0-9]|4[567]|5[0-35-9]|7[01235678]|8[0-9]|9[89])\d{8}$/;
    return reg.test(str);
};

util.validatePhoneNumber = (rule, value, callback) => {
    let myreg = /^1(3[0-9]|4[567]|5[0-35-9]|7[01235678]|8[0-9]|9[89])\d{8}$/;
    if (!myreg.test(value)) {
        callback(new Error('请输入正确的电话号码'));
    } else {
        callback();
    }
};
```

**将时间戳转换成日期格式：**
```
function timestampToTime(timestamp) {
        var date = new Date(timestamp * 1000);//时间戳为10位需*1000，时间戳为13位的话不需乘1000
        Y = date.getFullYear() + '-';
        M = (date.getMonth()+1 < 10 ? '0'+(date.getMonth()+1) : date.getMonth()+1) + '-';
        D = date.getDate() + ' ';
        h = date.getHours() + ':';
        m = date.getMinutes() + ':';
        s = date.getSeconds();
        return Y+M+D+h+m+s;
    }
    timestampToTime(1403058804);
    console.log(timestampToTime(1403058804));//2014-06-18 10:33:24
```

**将日期格式转换成时间戳：**
```
var date = new Date('2014-04-23 18:55:49:123');
    // 有三种方式获取
    var time1 = date.getTime();
    var time2 = date.valueOf();
    var time3 = Date.parse(date);
    console.log(time1);//1398250549123
    console.log(time2);//1398250549123
    console.log(time3);//1398250549000
    第一、第二种：会精确到毫秒
　　第三种：只能精确到秒，毫秒用000替代
    注意：获取到的时间戳除以1000就可获得Unix时间戳，就可传值给后台得到。
```