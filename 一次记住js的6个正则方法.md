## 范围
js中有两个类可以让正则发挥作用 
![范围](http://varnull.cn/content/images/2018/02/WX20180211-182555@2x.png)
## 创建
方式一：正则表达字面量，这种直接是常量的表示用法可以让js解析器提高性能
```
const re = /ab+c/
```
方式二：构造函数，这种方式可以在runtime的时候动态确定正则是什么，更加灵活
```
const re = new RegExp('ab+c')
```
## 常用特殊字符
* 匹配量的：* + ? {n} {n,} {n,m}
* 匹配位置的：^ $
* 匹配并且需要支持分组的时候需要括号来包裹：(匹配的模式)
* 匹配条件的：|
* 匹配集合的：[]
* 匹配非集合的：[^]
还有大量的由\和字母组成的特殊含义的匹配模式，这些用到的时候查询
## 例子
例子是最好的老师。。。。 例子来源于MDN
### a. 得到匹配后的数组
```
const myRe = /d(b+)d/g;  
myRe.exec('cdbbdbsdbdbz') // ["dbbd", "bb", index: 1, input: "cdbbdbsdbdbz"]  
myRe.exec('cdbbdbsdbdbz') // ["dbd", "b", index: 7, input: "cdbbdbsdbdbz"]  
myRe.exec('cdbbdbsdbdbz') // null 
```
**注意:**
对于每个正则对象的exec每次调用都只返回一个匹配，如果需要拿到全部匹配就需要while循环获取，循环结束标志是返回值为null
```
'cdbbdbsdbdbz'.match(/d(b+)d/g) // ["dbbd", "dbd"]  
'cdbbdbsdbdbz'.match(/d(b+)d/) // ["dbbd", "bb", index: 1, input: "cdbbdbsdbdbz"]
```
string的match挺奇怪的，如果是global匹配则出所有匹配的数组，如果不是，则出第一个匹配的字符串，以及相应的捕获内容
### b. 得到是否匹配
```
const str = 'hello world!';  
const result = /^hello/.test(str); // true  
```
### c. 只想得到第一次匹配的位置
```
'cdbbdbsdbdbz'.search(/d(b+)d/) // 1  
'xxx'.search(/d(b+)d/) // -1 没有匹配  
```
### d. 按照匹配拆分字符串
```
const names = 'Harry Trump ;Fred Barney; Helen Rigby ; Bill Abel ;Chris Hand ';  
const re = /\s*;\s*/;  
const nameList = names.split(re);  
// [ "Harry Trump", "Fred Barney", "Helen Rigby", "Bill Abel", "Chris Hand " ]
```
### e. 按照匹配覆盖字符串
```
const re = /apples/gi;  
const str = 'Apples are round, and apples are juicy.';  
const newstr = str.replace(re, 'oranges');  
// // oranges are round, and oranges are juicy.
```