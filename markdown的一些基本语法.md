### 标题
` #后面保持空格`
```
# h1
## h2
### h3
#### h4
##### h5
###### h6
```
# h1
## h2
### h3
#### h4
##### h5
###### h6

### 分割线
```
***
---
```
##### 演示
***
---


### 斜体，粗体，粗斜体，删除线
#### 代码
```
*斜体*  
**粗体**  
***粗斜体***  
~~删除线~~  
***~~粗斜体删除线~~***  

_斜体_  
__粗体__  
___粗斜体___  
```
#### 演示
*斜体*  
**粗体**  
***粗斜体***  
~~删除线~~  
***~~粗斜体删除线~~***  

_斜体_  
__粗体__  
___粗斜体___  

---
### 引用
`> hello world!  单行式`
#### 引用演示
> hello world!
#### 代码2（多行式）
```
> hello world!   这里写了2个空格+回车，做到了换行
> hello world!
> hello world!
```
或者
```
> hello world!  
hello world!  
hello world!  
```
#### 多行引用演示  
相同结果  
> hello world!  
> hello world!  
> hello world!  

#### 代码3（多层嵌套）
```
> aaaaaaaaa
>> bbbbbbbbb
>>> cccccccccc
```
#### 多层嵌套演示
> aaaaaaaaa
>> bbbbbbbbb
>>> cccccccccc
---
### 行内标记
注：用 ` 标记将**代码块变成一行**
#### 代码
```
标记之外`hello world`标记之外
```
#### 演示
标记之外`hello world`标记之外

### 代码块
注：用 ``` 生成代码块

```
<div>   
    <div></div>
    <div></div>
    <div></div>
</div>
```
#### 或者用 ```javascript 生成带语法颜色的代码块
根据不同的语言配置不同的代码着色
```javascript
var num = 0;
for (var i = 0; i < 5; i++) {
    num+=i;
}
console.log(num);
```
---
### 插入链接
##### 代码
```javascript
[百度1](http://www.baidu.com/ "百度一下")  
```
##### 演示
[百度1](http://www.baidu.com/ "百度一下")  

---
### 插入图片
基本格式
```
![](URL title)
![baidu](http://www.baidu.com/img/bdlogo.gif "百度logo")
```
![baidu](http://www.baidu.com/img/bdlogo.gif "百度logo")

---
### 图片带有链接
```
[![baidu](http://www.baidu.com/img/bdlogo.gif "百度logo")](http://www.baidu.com)
```
[![baidu](http://www.baidu.com/img/bdlogo.gif "百度logo")](http://www.baidu.com)

---
### 有序列表
注：序列 `.` 后保持空格
##### 代码
```
1. one
2. two
3. three
```
##### 演示
1. one
2. two
3. three

### 无序列表
##### 代码
```
* one
* two
* three
```
##### 演示
* one
* two
* three

#### 列表嵌套
##### 代码
```
1. one
    1. one-1
    2. one-2
2. two
    * two-1
    * two-2
```
##### 演示
1. one
    1. one-1
    2. one-2
2. two
    * two-1
    * two-2

---
### 任务列表
注： `-` 后面要有空格
##### 代码
```
- [x] 选项一  
- [ ] 选项二  
- [ ] 选项三  
```
##### 演示
- [x] 选项一  
- [ ] 选项二  
- [ ] 选项三  

---
### 表格
注： `:` 代表对齐方式 ,  `:` 与 `|` 之间不要有空格，否则对齐会有些不兼容
##### 代码
```
|    a    |       b       |      c     |
|:-------:|:------------- | ----------:|
|   居中  |     左对齐    |   右对齐   |
|=========|===============|============|
```
##### 演示
|    a    |       b       |      c     |
|:-------:|:------------- | ----------:|
|   居中  |     左对齐    |   右对齐   |
|=========|===============|============|