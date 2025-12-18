# vue-rabbit

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VSCode](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur) + [TypeScript Vue Plugin (Volar)](https://marketplace.visualstudio.com/items?itemName=Vue.vscode-typescript-vue-plugin).

## Customize configuration

See [Vite Configuration Reference](https://vitejs.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```

### Lint with [ESLint](https://eslint.org/)

```sh
npm run lint
```

## 项目架构（按 HTTP API / Store / 页面层）

```text
main.js
	└─ App.vue
			 └─ router/index.js （负责路由跳转到各页面）

页面层（Views + Layout + Components）
	├─ views/Home/index.vue
	├─ views/Category/index.vue
	├─ views/SubCategory/index.vue
	├─ views/Detail/index.vue
	├─ views/CartList/index.vue
	├─ views/Checkout/index.vue
	├─ views/Pay/index.vue、views/Pay/PayBack.vue
	├─ views/Login/index.vue
	└─ views/Member/index.vue 及其子组件
			↑
			│ 通过组合式函数 / 直接调用 Store / API 获取数据
			│
状态管理层（Stores）
	├─ stores/userStore.js        （管理用户登录状态、用户信息）
	├─ stores/cartStore.js        （管理购物车数据）
	└─ stores/categoryStore.js    （管理分类、导航等数据）
			↑
			│ Store 内部调用对应 HTTP API 模块
			│
HTTP API 层（基于 utils/http.js 的业务接口）
	├─ apis/user.js       （登录、用户信息等）
	├─ apis/cart.js       （购物车增删改查）
	├─ apis/category.js   （分类、导航）
	├─ apis/home.js       （首页推荐、热门、新品等）
	├─ apis/detail.js     （商品详情、推荐）
	├─ apis/checkout.js   （结算、创建订单）
	├─ apis/order.js      （订单列表、订单详情）
	├─ apis/pay.js        （支付、支付结果）
	└─ apis/layout.js 等  （与整体布局相关的接口，如有）
			↑
			│ 所有业务 API 最终通过统一的 HTTP 封装发送请求
			│
基础 HTTP 封装
	└─ utils/http.js （Axios 实例、拦截器、token 处理、错误处理等）

整体调用链示意：

	页面组件（Views / Components）
				⇄ Stores（stores/*.js）
				⇄ HTTP API（apis/*.js）
				⇄ utils/http.js
				⇄ 后端 HTTP 服务（Swagger 接口文档对应的服务）
```
