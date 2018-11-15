### vue 全局公用函数
如果你需要让一个工具函数在每个组件中可用，可以把方法挂载到 `Vue.prototype` 上
### 注册
`main.js` 中
`Vue.prototype.$method = function () {}`
一般建议函数名使用 `$` 前缀。像 `vue-router` 的 `$route` 和 `$router`。