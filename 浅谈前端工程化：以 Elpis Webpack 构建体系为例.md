# **浅谈前端工程化：以 Elpis Webpack 构建体系为例**

先建立一个核心认识：

**前端工程化，就是把开发者编写的源代码，通过一套标准化、自动化的工具链，转换成浏览器可以运行、可以部署、可以维护的前端应用。**

我们平时写 Vue、React，关注的是组件、页面、交互和业务逻辑。但一个真正的前端项目，还要解决很多问题：

- 如何组织项目目录和代码？
- 如何管理第三方依赖？
- 如何处理 Vue、Less、图片、字体等浏览器不能直接识别或不能直接使用的资源？
- 如何自动编译、打包、压缩？
- 如何实现多页面构建、公共代码抽取？
- 如何在开发时保存代码就看到变化？
- 如何生成适合生产环境部署的资源？

这些问题都属于前端工程化的范畴。

而 **Elpis 的 Webpack 构建体系**，正好是一个比较适合学习的案例：它不是简单地配置几个 Webpack 插件，而是围绕多页面应用，建立了一套从源码发现、编译、资源处理、代码分割，到开发热更新和生产构建的完整流程。

下面以文档中介绍的 Elpis（Vue 3 + Webpack 5 + Koa）为例。

[image](https://www.google.com/s2/favicons?domain=https://docs.aklry.com\&sz=32)

源空间+1



## **一、先理解：前端工程化到底在做什么？**

假设我们正在开发一个后台管理系统。

我们编写的源代码可能是这样的：

```
src/
├── pages/
│   ├── user/
│   │   ├── index.vue
│   │   └── entry.js
│   └── order/
│       ├── index.vue
│       └── entry.js
├── components/
├── store/
└── assets/
    ├── logo.png
    └── style.less
```

浏览器并不能直接把这些源文件全部当成最终页面运行。

例如：

- `.vue` 是 Vue 单文件组件，需要经过编译。
- `.less` 需要转换成 CSS。
- ES6+ 代码可能需要转换，以适配目标浏览器。
- 图片、字体需要处理路径、复制或转换。
- 多个模块之间存在依赖关系，需要分析和打包。
- 最终还要生成 HTML、JS、CSS 等浏览器可加载的文件。

因此需要一个构建工具。

**前端工程化的基本流水线**

**业务源代码**

Vue / JavaScript / Less / 图片 / 字体

**构建工具 Webpack**

依赖分析、模块转换、资源处理、代码分割、优化

**HTML**

页面模板

**JavaScript**

业务与依赖

**CSS 等资源**

样式与静态文件

**服务器部署**

浏览器请求资源，运行前端应用

所以，Webpack 的核心职责可以概括为：

**读取入口 → 分析依赖 → 转换模块 → 处理资源 → 优化代码 → 输出产物。**

注意，Webpack 并不等于前端工程化。工程化还包含依赖管理、代码规范、测试、自动化部署等内容。Webpack 主要承担其中的模块构建与资源处理工作。

## **二、为什么 Elpis 选择 Webpack？**

Elpis 是一套面向后台管理系统的全栈框架。其前端使用 Vue，服务端使用 Koa，Webpack 负责将前端源码构建成可以交付给浏览器的资源。

它选择 Webpack 的主要原因包括：

1. 文档和学习资料相对完善。
2. Loader、Plugin 生态成熟。
3. 能够灵活处理复杂的资源依赖。
4. 支持多入口、多页面、代码分割和各种构建优化。

其中有一个特别值得关注的设计：**Elpis 采用多入口（Multi-entry）构建模式。**

[image](https://www.google.com/s2/favicons?domain=https://docs.aklry.com\&sz=32)

源空间+1



### **1. 为什么需要多入口？**

先对比两种常见应用结构。

**单页应用 SPA：**

```
一个 HTML 入口
      │
      ▼
   main.js
      │
      ▼
  Vue / React
      │
      ▼
  前端路由分发
      │
  ┌───┼────┐
  ▼   ▼    ▼
首页 用户页 订单页
```

一个项目通常只有一个主要入口，页面之间通过 Vue Router 或 React Router 切换。

**多页应用 MPA：**

```
                 Webpack
                   │
          ┌────────┼────────┐
          ▼        ▼        ▼
       页面入口1  页面入口2  页面入口3
          │        │        │
          ▼        ▼        ▼
       页面模板1 页面模板2 页面模板3
          │        │        │
          ▼        ▼        ▼
       用户系统 订单系统 数据看板
```

每个页面可以有自己的 HTML 模板、JS 入口和业务代码。

Elpis 为什么采用多入口？

假设我们需要开发多个相对独立的业务系统：

- 商品管理系统
- 订单管理系统
- 供应链管理系统
- 财务管理系统

这些系统可能都需要 Header、Sidebar、表格组件、表单组件、权限模块等公共能力。

但每个系统又有自己的业务逻辑。

如果把所有系统都塞进一个越来越庞大的 SPA，就可能产生入口越来越复杂、模块之间耦合、独立部署困难等问题。

Elpis 采用多入口的思路是：

**每个业务页面独立构建，共同使用一套基础组件和公共依赖。**

这样既可以复用公共代码，又能保留业务页面的独立性。

## **三、Elpis Webpack 的整体架构**

先看看它的目录组织方式：

```
app/
├── pages/                      # 前端业务代码
│   ├── page1/
│   │   ├── entry.page1.js      # 页面1入口
│   │   └── page1.vue
│   ├── page2/
│   │   ├── entry.page2.js      # 页面2入口
│   │   └── page2.vue
│   ├── common/                 # 公共工具
│   ├── widgets/                # 公共组件
│   └── store/                  # 状态管理
│
├── view/
│   └── entry.tpl               # HTML模板
│
├── webpack/
│   ├── config/
│   │   ├── webpack.base.js     # 基础配置
│   │   ├── webpack.dev.js      # 开发环境
│   │   └── webpack.prod.js     # 生产环境
│   │
│   ├── dev.js                  # 开发构建启动入口
│   └── prod.js                 # 生产构建启动入口
│
└── public/
    └── dist/                   # 最终构建产物
```

这套目录体现了比较典型的工程化设计思想：

**业务代码与构建代码分离，公共配置与环境配置分离。**

它主要由三层组成：

| 配置              | 核心职责                   |
| --------------- | ---------------------- |
| webpack.base.js | 公共配置、入口、Loader、插件、路径解析 |
| webpack.dev.js  | 开发模式、HMR、Source Map    |
| webpack.prod.js | 生产模式、压缩、代码分割、缓存        |

这种分层的好处是：

公共规则只需要维护一次，开发和生产环境只需要在基础配置上进行扩展。

例如：

```
// webpack.dev.js
const merge = require('webpack-merge')
const baseConfig = require('./webpack.base')

module.exports = merge(baseConfig, {
  mode: 'development',

  devtool: 'eval-cheap-module-source-map',

  // 开发环境专用配置
})
```

```
// webpack.prod.js
const merge = require('webpack-merge')
const baseConfig = require('./webpack.base')

module.exports = merge(baseConfig, {
  mode: 'production',

  // 生产环境专用配置
})
```

这里的 `merge` 就是配置合并工具。

这也是阅读大型 Webpack 项目时，首先需要掌握的一个思路：不要把所有配置放在一个文件里面，而是按照职责拆分。

## **四、核心一：Webpack 如何自动发现页面入口？**

这是 Elpis 比较有意思的设计。

原来的方式可能是手动配置：

```
module.exports = {
  entry: {
    page1: './pages/page1/entry.js',
    page2: './pages/page2/entry.js',
    page3: './pages/page3/entry.js'
  }
}
```

如果有几十个页面，就需要维护几十条配置。

Elpis 使用 `glob` 自动扫描目录。

核心代码：

```
const glob = require('glob')
const path = require('path')
const HtmlWebpackPlugin = require('html-webpack-plugin')

const pageEntries = {}
const htmlWebpackPlugins = []

// 自动扫描所有页面入口
const entryList = path.resolve(
  process.cwd(),
  './app/pages/**/entry.*.js'
)

glob.sync(entryList).forEach(file => {
  const filename = path.basename(file, '.js')

  // 注册页面入口
  pageEntries[filename] = file

  // 为每一个入口生成独立模板
  htmlWebpackPlugins.push(
    new HtmlWebpackPlugin({
      filename: path.resolve(
        process.cwd(),
        './app/public/dist/',
        `${filename}.tpl`
      ),
      template: path.resolve(
        process.cwd(),
        './app/view/entry.tpl'
      ),
      chunks: [filename]
    })
  )
})

module.exports = {
  pageEntries,
  htmlWebpackPlugins
}
```

这段代码值得认真理解。

**第一步：扫描文件。**

```
glob.sync(
  './app/pages/**/entry.*.js'
)
```

其中：

- `**`：匹配多层目录。
- `entry.*.js`：匹配符合约定的入口文件。

例如：

```
pages/
├── user/
│   └── entry.user.js
├── order/
│   └── entry.order.js
└── dashboard/
    └── entry.dashboard.js
```

**第二步：动态生成入口配置。**

```
pageEntries[filename] = file
```

最终相当于：

```
{
  'entry.user': '/项目路径/pages/user/entry.user.js',
  'entry.order': '/项目路径/pages/order/entry.order.js',
  'entry.dashboard': '/项目路径/pages/dashboard/entry.dashboard.js'
}
```

**第三步：为每个入口生成对应的 HTML 模板。**

借助 `HtmlWebpackPlugin`：

```
new HtmlWebpackPlugin({
  filename: 'entry.user.tpl',
  template: './app/view/entry.tpl',
  chunks: ['entry.user']
})
```

每个页面都有独立模板，并自动注入对应的构建资源。

**入口自动发现的实际效果**

`pages/**/entry.*.js`

glob 自动扫描

**Webpack 自动注册多个入口**

分别构建

用户页面

独立模板

订单页面

独立模板

数据看板

独立模板

这里实际上体现了一个很重要的工程化思想：

**约定优于配置（Convention over Configuration）。**

只要开发者遵循入口文件命名规范，构建工具就能够自动发现和处理，不需要每次新增页面都手动修改 Webpack 配置。

这种思想在 Next.js、Nuxt、Vite 项目中也经常能够见到。

## **五、核心二：Loader —— 如何处理不同类型的资源？**

这是 Webpack 最重要的概念之一。

Webpack 本质上是一个模块打包工具，它需要知道如何处理项目中的不同文件。

例如：

```
import App from './App.vue'
import './style.less'
import logo from './logo.png'
```

这些文件的处理方式不一样。

这就需要 Loader。

### **1. Loader 是什么？**

可以把 Loader 理解成一个文件转换器。

| Loader       | 职责                 |
| ------------ | ------------------ |
| babel-loader | 转换 JavaScript 代码   |
| vue-loader   | 处理 Vue 单文件组件       |
| css-loader   | 解析 CSS 依赖、资源引用     |
| style-loader | 把 CSS 注入页面         |
| less-loader  | 把 Less 转换成 CSS     |
| file-loader  | 将文件输出到构建目录         |
| url-loader   | 将小文件转换成 Data URI 等 |

Elpis 的基础配置中包含类似规则：

```
module: {
  rules: [
    {
      test: /\.js$/,
      use: 'babel-loader'
    },
    {
      test: /\.vue$/,
      use: 'vue-loader'
    },
    {
      test: /\.css$/,
      use: [
        'style-loader',
        'css-loader'
      ]
    },
    {
      test: /\.less$/,
      use: [
        'style-loader',
        'css-loader',
        'less-loader'
      ]
    }
  ]
}
```

这里必须理解一个重要细节：

**多个 Loader 从右往左执行。**

例如：

```
use: [
  'style-loader',
  'css-loader',
  'less-loader'
]
```

执行过程实际上是：

```
Less 文件
   │
   ▼
less-loader
   │
   ▼
CSS
   │
   ▼
css-loader
   │
   ▼
解析 CSS 及其依赖
   │
   ▼
style-loader
   │
   ▼
注入浏览器 DOM
```

为什么这样设计？

因为每个 Loader 只负责一个相对独立的任务，多个 Loader 可以组合成完整的转换流程。

### **2. Vue 文件如何被处理？**

例如：

```
<template>
  <div class="hello">
    Hello Elpis
  </div>
</template>

<script>
export default {
  name: 'Hello'
}
</script>

<style lang="less">
.hello {
  color: red;
}
</style>
```

`.vue` 文件并不是普通 JavaScript 文件。

Vue 单文件组件包含三个部分：

- template：组件模板。
- script：组件逻辑。
- style：组件样式。

`vue-loader` 负责解析 Vue 单文件组件，并结合其他 Loader 处理各个部分。

因此，Webpack 最终可以将这个 Vue 文件转换为浏览器能够执行的模块代码。

### **3. Alias 路径别名**

Elpis 还定义了路径别名：

```
resolve: {
  extensions: [
    '.js',
    '.vue',
    '.less',
    '.css'
  ],

  alias: {
    $pages: path.resolve(
      process.cwd(),
      './app/pages'
    ),

    $common: path.resolve(
      process.cwd(),
      './app/pages/common'
    ),

    $widgets: path.resolve(
      process.cwd(),
      './app/pages/widgets'
    ),

    $store: path.resolve(
      process.cwd(),
      './app/pages/store'
    )
  }
}
```

这样就可以写：

```
import request from '$common/request'
import Header from '$widgets/Header.vue'
import store from '$store/index'
```

而不需要：

```
import request from '../../../common/request'
```

这是工程化中非常实用的一项配置。

## **六、核心三：Plugin —— 构建过程中如何完成额外任务？**

Loader 和 Plugin 容易混淆。

可以用一句话区分：

- Loader：主要负责模块内容转换。
- Plugin：通过 Webpack 的扩展机制，参与构建生命周期，处理更广泛的构建任务。

Elpis 中比较重要的插件有以下几个。

| 插件                   | 作用                      |
| -------------------- | ----------------------- |
| VueLoaderPlugin      | 配合 vue-loader 处理 Vue 文件 |
| HtmlWebpackPlugin    | 自动生成 HTML 模板            |
| DefinePlugin         | 编译时定义全局常量               |
| ProvidePlugin        | 自动注入指定模块的依赖             |
| MiniCssExtractPlugin | 将 CSS 提取为独立文件           |
| TerserPlugin         | 压缩 JavaScript           |
| CssMinimizerPlugin   | 压缩 CSS                  |

重点看三个。

**1. DefinePlugin**

```
new webpack.DefinePlugin({
  __VUE_OPTIONS_API__: 'true',
  __VUE_PROD_DEVTOOLS__: 'false'
})
```

它是在编译过程中替换指定的代码标识符。

例如：

```
if (__VUE_OPTIONS_API__) {
  // 相关逻辑
}
```

如果编译时配置为 `false`，相关条件判断就有机会在后续压缩过程中被消除。

注意它并不是在浏览器运行时创建普通全局变量，而是编译时替换表达式。

**2. ProvidePlugin**

```
new webpack.ProvidePlugin({
  Vue: 'vue',
  axios: 'axios',
  _: 'lodash'
})
```

它可以在模块中使用相应标识符时，自动注入对应模块。

例如：

```
const result = _.cloneDeep(data)
```

即使没有显式写：

```
import _ from 'lodash'
```

Webpack 也会根据配置自动注入依赖。

注意：这不等于把 Vue、axios、lodash 直接挂载到浏览器的 `window` 上。它主要是编译时的自动依赖注入。

**3. HtmlWebpackPlugin**

前面已经接触过它。

它负责生成 HTML 模板，并把构建产生的 JS、CSS 资源注入进去。

在 Elpis 中，它承担着连接 Webpack 构建产物与 Koa 模板渲染的重要职责。

## **七、核心四：代码分割与生产优化**

这是前端工程化中非常值得深入研究的一部分。

假设一个项目有三个页面：

```
用户页面
订单页面
数据看板
```

它们都依赖：

```
Vue
Element Plus
Axios
Lodash
```

如果每个页面都把这些依赖完整打包，那么就会产生重复资源。

例如：

**未抽取公共依赖**

**用户页面**

Vue

Element Plus

业务代码

**订单页面**

Vue

Element Plus

业务代码

**数据看板**

Vue

Element Plus

业务代码

相同第三方依赖在多个页面中重复构建。

**抽取公共依赖之后**

**vendor.js**

Vue、Element Plus、Axios 等第三方库

**common.js**

多个页面共用的业务模块

用户业务

独立 JS

订单业务

独立 JS

看板业务

独立 JS

这样就可以减少重复下载，并且提高浏览器缓存利用率。

### **1. splitChunks 代码分割**

Elpis 的代码大致如下：

```
optimization: {
  splitChunks: {
    chunks: 'all',

    maxAsyncRequests: 10,
    maxInitialRequests: 10,

    cacheGroups: {
      // 第三方依赖
      vendor: {
        test: /[\\/]node_modules[\\/]/,
        name: 'vendor',
        priority: 20,
        enforce: true,
        reuseExistingChunk: true
      },

      // 公共业务模块
      common: {
        name: 'common',
        minChunks: 2,
        minSize: 1,
        priority: 10,
        reuseExistingChunk: true
      }
    }
  }
}
```

重点关注两个配置。

**vendor：**

```
test: /[\\/]node_modules[\\/]/
```

匹配第三方依赖。

例如：

```
node_modules/vue
node_modules/axios
node_modules/lodash
```

这些第三方模块被统一规划到公共依赖分组。

**common：**

```
minChunks: 2
```

表示模块至少被两个地方引用，才符合这个公共模块分组的提取条件。

这样就可以将多个页面重复使用的业务模块抽取出来。

### **2. 为什么要拆分 JS？**

核心是浏览器缓存。

假设有三个文件：

```
vendor.js     第三方依赖
common.js     公共业务代码
page.js       当前页面业务代码
```

现在修改了一个页面的业务代码：

```
vendor.js     不变
common.js     不变
page.js       变化
```

由于构建文件使用内容相关的哈希命名：

```
vendor_abc123.js
common_def456.js
page_ghi789.js
```

那么没有变化的文件就能够继续利用浏览器缓存。

当然，实际是否命中缓存，还取决于资源 URL、缓存响应头等配置。

这就是代码分割与长期缓存结合的价值。

### **3. runtimeChunk**

Elpis 还配置了：

```
optimization: {
  runtimeChunk: true
}
```

Webpack Runtime 可以理解为模块加载和管理的运行时代码。

它负责模块 ID、模块加载、模块依赖关系等运行时工作。

将 Runtime 从业务代码中拆出来，可以减少业务模块变化对运行时相关产物的影响。

这里特别注意：Webpack 5 中 `runtimeChunk: true` 会为每个入口生成独立的 Runtime Chunk；如果希望多个入口共享一个 Runtime，需要使用 `runtimeChunk: 'single'` 或相应的命名配置。

[image](https://www.google.com/s2/favicons?domain=https://docs.aklry.com\&sz=32)

源空间+1



## **八、核心五：开发环境与 HMR 热更新**

这是每天写代码时最容易感受到的工程化能力。

想象一下：

你修改 Vue 组件里的一个按钮颜色。

保存文件后，浏览器立刻发生变化，不需要手动刷新页面。

这就是热更新相关技术带来的开发体验。

### **1. Elpis 的开发环境架构**

Elpis 没有简单地使用一个普通静态文件服务器，而是利用：

- Express
- webpack-dev-middleware
- webpack-hot-middleware
- HotModuleReplacementPlugin

共同构建开发服务器。

[image](https://www.google.com/s2/favicons?domain=https://docs.aklry.com\&sz=32)

源空间+1



**Elpis 开发环境 HMR 流程**

**开发者修改 Vue / JS / CSS**

**webpack-dev-middleware**

监听文件变化并触发重新编译

**Webpack Compiler**

重新构建变化的模块并生成更新信息

**webpack-hot-middleware**

通知浏览器端的 HMR Client

**浏览器 HMR Runtime**

获取并应用变化的模块

**页面更新，无需完整刷新（条件满足时）**

### **2. 监听器与通知器**

可以把这个体系理解成两部分。

**监听器：**

```
const DevMiddleware = require('webpack-dev-middleware')

app.use(
  DevMiddleware(compiler, {
    writeToDisk: filePath => filePath.endsWith('.tpl')
  })
)
```

它的职责是：

- 监听项目文件变化。
- 触发 Webpack 重新编译。
- 将构建资源提供给浏览器。

这里有一个有意思的细节：

```
writeToDisk: filePath => filePath.endsWith('.tpl')
```

它只将 `.tpl` 模板写入磁盘，其他资源主要放在开发服务器的内存中。

为什么？

因为开发期间频繁写入磁盘没有太大必要，直接从内存提供 JS、CSS 资源，可以减少文件读写开销。

**通知器：**

```
const HotMiddleware = require('webpack-hot-middleware')

app.use(
  HotMiddleware(compiler, {
    path: '/__webpack_hmr'
  })
)
```

它负责向浏览器端 HMR Client 发送更新信息。

浏览器收到通知后，获取对应的更新模块，再尝试替换原有模块。

### **3. HMR 和普通页面刷新有什么区别？**

这点值得重点理解。

**普通 Live Reload：**

```
修改代码
   ↓
重新编译
   ↓
通知浏览器
   ↓
整个页面刷新
   ↓
Vue 应用重新初始化
```

**HMR：**

```
修改代码
   ↓
重新编译
   ↓
通知浏览器
   ↓
只更新相关模块
   ↓
尽可能保留应用运行状态
```

例如：

你正在一个表单页面中填写数据，修改了某个 Vue 组件的样式。

理想情况下，样式更新后，表单中的数据依然保留，不需要重新填写。

这里要注意：HMR 并非所有代码修改都能无条件局部更新。如果修改的模块没有可接受更新的处理逻辑，更新会沿依赖链向上传播，必要时退回完整页面刷新。

[image](https://www.google.com/s2/favicons?domain=https://webpack.js.org\&sz=32)

webpack+1



## **九、核心六：生产环境如何构建？**

开发环境最重要的是开发体验。

生产环境最重要的是：

**构建稳定、资源体积合理、加载速度快、缓存有效。**

Elpis 在生产环境中做了几类优化。

### **1. 文件名添加 Hash**

```
output: {
  filename: 'js/[name]_[chunkhash:8].bundle.js',

  path: path.join(
    process.cwd(),
    './app/public/dist/prod'
  ),

  publicPath: '/dist/prod'
}
```

例如：

```
js/
├── vendor_12345678.bundle.js
├── common_abcdefgh.bundle.js
└── entry.user_87654321.bundle.js
```

通过文件名中的 Hash，浏览器能够根据 URL 区分不同版本的资源。

### **2. 提取 CSS**

开发环境中可以直接使用 `style-loader` 将 CSS 注入页面。

生产环境则通常将 CSS 提取为独立文件：

```
new MiniCssExtractPlugin({
  chunkFilename: 'css/[name]_[contenthash:8].css'
})
```

输出：

```
css/
├── common_12345678.css
└── page_abcdefgh.css
```

这样有利于独立缓存 CSS，也可以让浏览器通过 CSS 文件加载样式。

### **3. JavaScript 压缩**

```
new TerserPlugin({
  terserOptions: {
    compress: {
      drop_console: true
    }
  }
})
```

主要涉及：

- 删除无用代码。
- 压缩变量和表达式。
- 优化代码结构。
- 删除配置要求去掉的 `console`。

例如：

```
function add(a, b) {
  console.log('计算开始')
  return a + b
}
```

生产环境压缩后可以去掉调试日志，同时缩短代码表达。

### **4. CSS 压缩**

```
new CssMinimizerWebpackPlugin()
```

负责压缩 CSS，减少样式资源体积。

### **5. 多线程构建**

Elpis 还采用了：

```
thread-loader
swc-loader
HappyPack
```

其中：

- SWC：使用 Rust 实现的高速 JavaScript/TypeScript 编译工具。
- thread-loader：通过 Worker 线程执行 Loader 工作。
- HappyPack：较早期用于并行处理 Loader 的工具。

其核心目的就是提高构建速度。

但需要注意：多线程存在启动和通信成本，小项目不一定更快，需要通过构建数据衡量。

### **6. 文件系统缓存**

```
cache: {
  type: 'filesystem'
}
```

Webpack 会将部分构建缓存保存到文件系统。

下次构建时，如果相关输入没有变化，就能够复用缓存，减少重复工作。

这对大型项目和频繁构建特别有价值。

[image](https://www.google.com/s2/favicons?domain=https://docs.aklry.com\&sz=32)

源空间+1



## **十、Elpis 如何连接 Webpack 与 Koa？**

这一点是 Elpis 与普通 Vue 项目很不同的地方。

它不只是构建出一堆 JS、CSS 文件，还要把构建产物交给后端框架，生成最终页面。

整个过程可以这样理解：

**前后端协作流程**

**阶段一：Webpack 构建期**

Vue 页面源码

↓

Webpack 编译、分包

↓

生成 `entry.project-list.tpl`、JS、CSS

**阶段二：Koa 请求期**

用户请求：

`/view/project/list`

↓

Koa Router 匹配路由

↓

Controller 调用 Nunjucks

↓

渲染对应的 `.tpl` 模板

**阶段三：浏览器运行期**

浏览器拿到 HTML

↓

加载 JS、CSS

↓

Vue 创建应用并挂载

↓

用户开始操作页面

例如：

```
用户访问：
/view/project/list

Koa 识别：
page = project-list

找到模板：
entry.project-list.tpl

输出 HTML：
加载对应的 JS 和 CSS

浏览器：
启动 Vue 应用
```

这里有一个非常重要的知识点：

**Elpis 使用服务端模板渲染页面外壳，但不应简单理解成 Vue 组件本身进行了 SSR。**

它的基本模式是：

1. Koa + Nunjucks 在服务端渲染 HTML 模板。
2. 浏览器下载 Vue 构建产物。
3. Vue 在浏览器端创建应用并挂载。

这更准确地说是服务端模板渲染结合客户端 Vue 应用，而不是 Vue 的完整服务端组件渲染与 Hydration 流程。

[image](https://www.google.com/s2/favicons?domain=https://docs.aklry.com\&sz=32)

源空间+1



## **十一、总结：Elpis 这套体系值得学习什么？**

把前面六个核心环节整理一下：

| 技术                     | 解决的问题              |
| ---------------------- | ------------------ |
| Glob                   | 自动发现页面入口           |
| Webpack Entry          | 管理多页面构建入口          |
| Loader                 | 转换 Vue、JS、Less 等模块 |
| Plugin                 | 扩展构建过程，生成模板和处理资源   |
| splitChunks            | 抽取公共依赖和业务代码        |
| Hash                   | 实现资源版本区分和缓存更新      |
| webpack-dev-middleware | 监听、编译并提供开发资源       |
| webpack-hot-middleware | 通知浏览器进行热更新         |
| Terser / CSS Minimizer | 压缩生产资源             |
| Filesystem Cache       | 加速重复构建             |
| Koa + Nunjucks         | 将构建产物交付给浏览器        |

### **1. 这套体系有什么优点？**

我认为值得肯定的主要有四个：

**第一，自动化。**

通过目录扫描和入口约定，新增页面不需要手工维护大量构建配置。

**第二，可复用。**

公共组件、第三方依赖、公共业务代码可以统一处理。

**第三，开发体验。**

通过开发服务器、内存构建和 HMR，减少等待和重复刷新。

**第四，生产优化。**

通过分包、压缩、Hash、缓存，提高资源加载和构建效率。

### **2. 如果今天重新建设这套体系，有什么可以改进？**

Elpis 的架构思路很值得学习，但其中部分技术选型带有较明显的历史技术栈特征。

| Elpis 示例中的做法                                      | 现代化改进方向                     |
| ------------------------------------------------- | --------------------------- |
| url-loader / file-loader                          | Webpack 5 Asset Modules     |
| HappyPack                                         | 优先使用 Webpack 原生能力及现代 Loader |
| Babel                                             | 根据需求选择 Babel 或 SWC          |
| Express + webpack-dev-middleware + HMR middleware | 视需求采用 webpack-dev-server    |
| 手工管理复杂构建配置                                        | 进一步封装构建配置和环境变量              |
| 手工维护资源分析                                          | 增加 Bundle Analyzer 等构建分析工具  |

其中 Asset Modules 很值得关注。

Webpack 5 已经内置了资源模块，可以替代以前常见的 `file-loader`、`url-loader` 和 `raw-loader`。例如：

[image](https://www.google.com/s2/favicons?domain=https://webpack.js.org\&sz=32)

webpack+1



```
module: {
  rules: [
    {
      test: /\.(png|jpg|jpeg|gif|svg)$/i,
      type: 'asset',
      parser: {
        dataUrlCondition: {
          maxSize: 4 * 1024
        }
      }
    }
  ]
}
```

这里：

- 小于 4KB 的资源可以转换成 Data URI。
- 大于 4KB 的资源输出成独立文件。

不必再安装专门的 URL Loader 或 File Loader。

当然，这些改进并不意味着旧方案完全不可用，实际改造还要考虑项目依赖、部署方式和兼容性。

## **十二、建议进一步掌握的知识体系**

从学习前端工程化的角度，我建议把整个知识体系拆成下面五层。

## **前端工程化知识地图**

**第一层：项目基础**

npm / pnpm · package.json · 依赖管理 · 模块化 · ESM / CommonJS

**第二层：构建核心**

Webpack · Entry / Output · Loader · Plugin · Resolve · Compilation

**第三层：构建优化**

Tree Shaking · SplitChunks · Hash · Cache · Source Map · 压缩

**第四层：开发与质量**

Dev Server · HMR · ESLint · Prettier · 单元测试 · CI

**第五层：工程体系**

脚手架 · Monorepo · 多环境构建 · 组件库 · 自动化部署 · 版本管理

特别推荐你接下来深入研究三个方向：

**1. 手写一个 Mini Webpack**

理解 Webpack 的核心原理：入口分析、依赖图谱、模块转换、递归打包、输出 Bundle。自己实现一次，会对构建工具有完全不同的认识。

**2. Webpack 与 Vite 对比**

这是非常有价值的学习方向：

- Webpack：围绕依赖图和模块构建进行打包。
- Vite：开发阶段利用浏览器原生 ESM，按需提供模块；生产阶段通过构建工具打包。

理解两者的差别，就能理解现代前端开发工具为什么发生了变化。

**3. 研究 Webpack Plugin 与 Loader 的实现原理**

尝试自己写一个 Loader 和 Plugin，从使用者变成构建工具的开发者。

**我对 Elpis 这个案例的总体评价：**

它真正值得学习的不是某一个 Webpack 插件，而是它将多个独立技术组合成了一套完整的交付体系：

`目录约定 → 入口发现 → 模块解析 → 资源转换 → 依赖分包 → 环境构建 → 模板生成 → 服务端交付 → 浏览器运行`

这也是从普通前端开发者向具备工程化能力的前端开发者进阶时，需要建立起来的整体认识。

参考资料：

- [Elpis 之前端工程化：原始技术文档](https://docs.aklry.com/%E5%89%8D%E7%AB%AF%E4%BD%93%E7%B3%BB/%E9%A1%B9%E7%9B%AE/Vue/elpis/02.elpis%E4%B9%8B%E5%89%8D%E7%AB%AF%E5%B7%A5%E7%A8%8B%E5%8C%96.html?utm_source=chatgpt.com)
- [Elpis 前端全栈框架架构介绍](https://jishuzhan.net/article/1952612251915038721?utm_source=chatgpt.com)
- [Webpack 5 Asset Modules 官方文档](https://webpack.js.org/guides/asset-modules/?utm_source=chatgpt.com)
- [Webpack HMR 官方原理说明](https://webpack.js.org/concepts/hot-module-replacement?utm_source=chatgpt.com)
