## vue项目如何刷新当前页面
#### 1. 第一种方法
```javascript
location.reload()
```
#### 2. 第二种方法
```javascript
this.$router.go(0)
```
这两种都可以刷新当前页面的，缺点就是相当于按ctrl+F5 强制刷新那种，整个页面重新加载，会出现一个瞬间的空白页面，体验不好   

#### 3. 第三种方法
首先，要修改下你的app.vue
```javascript
<template>
  <div id="app">
    <router-view/>
  </div>
</template>

<script>
export default {
  name: 'App',
  //provide / inject 组合,刷新页面
  provide (){
    return {
      reload: this.reload
    }
  },
  data (){
    return {
      isRouterAlive: true
    }
  },
  methods: {
    reload (){
      this.isRouterAlive = false
      this.$nextTick(function(){
        this.isRouterAlive = true
      })
    }
  }
}
</script>
```
通过声明reload方法，控制router-view的显示或隐藏，从而控制页面的再次加载，这边定义了  
`isRouterAlive //true or false` 来控制   
然后在需要当前页面刷新的页面中注入App.vue组件提供（provide）的 reload 依赖，然后直接用this.reload来调用就行   
```javascript
export default {
  name: 'HelloWorld',
  inject: ['reload'], //注入依赖（刷新页面）
  data () {
    return {
      query: '',

...

this.reload()  //调用刷新页面
```