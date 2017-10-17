Welcome to the nuxt wiki!

# examples

## helloworld

`Nuxt.js最基本使用方式`
- 路由根据pages目录里面的文件生成
- 依赖nuxt

## helloworld-jsx

`JSX 在nuxt的使用`
```js
<script>
export default {
  asyncData({ req }) {
    return {
      name: req ? 'server' : 'client'
    }
  },
  render(h) {
    return (
      <div>
        <p>Hi from {this.name}</p>
        <nuxt-link to="/">Home Page</nuxt-link>
      </div>
    )
  }
}
</script>
```

## head-elements

`HTML - head里面meta的使用`

- nuxt.config.js 里面可以定义head对象,包含两个属性titleTemplate、meta
  - titleTemplate 定义title的模板，在page里面可以定义title替换
  - meta 里面是公共的meta信息page里面可以覆盖，根据name
- page里面也可以包含head
  - title 页面的title
  - meta  页面的meta信息
- component里面也可以包含head，会添加在page页面

## cache-components

`组件缓存`
**组件缓存只在服务端渲染有效**

- nuxt.config.js配置
  - render
    - bundleRenderer
    - 使用lru-cache
      - max 最大数量
      - maxAge 最长时间
- page页面实现serverCacheKey方法，返回一个page的唯一标示，如果这个标识变化了则重新生成组件，如果这个标识一直没有变化则在cache指定的maxAge后失效重新生成

[nuxt.js服务端缓存](http://www.itdadao.com/articles/c15a1523864p0.html)

## custom-loading

`自定义loading`

- nuxt.config.js配置
  - loading 配置loading组件
- 在loading组件中实现钩子函数`start` `finish`

## custom-layouts

`自定义layout`

- 在layouts目录下添加布局文件
- 在page中添加layout属性指定使用的布局
- layouts目录中的error.vue和default.vue是默认名称

## custom-routes

`配置路由`

- _id 动态路由
- validate校验

> [validate方法](https://zh.nuxtjs.org/api/pages-validate#validate-方法)

## custom-server

`自定义Server`

```js
const app = require('express')()
const { Nuxt, Builder } = require('nuxt')

const host = process.env.HOST || '127.0.0.1'
const port = process.env.PORT || 3000

// 设置Nuxt配置
let config = require('./nuxt.config.js')
config.dev = !(process.env.NODE_ENV === 'production')

const nuxt = new Nuxt(config)

if (config.dev) {
  const builder = new Builder(nuxt);
  builder.build()
}

app.use(nuxt.render)

app.listen(port, host)
console.log('Server listening on ' + host + ':' + port)

```

## custom-build

`自定义构建`

```js
module.exports = {
  build: {
    filenames: {
      css: 'styles.[chunkhash].css', // default : common.[chunkhash].css
      manifest: 'manifest.[hash].js', // default : manifest.[hash].js
      vendor: 'vendor.[hash].js', // default : verdor.bundle.[hash].js
      app: 'app.[chunkhash].js' // default : nuxt.bundle.[chunkhash].js
    },
    vendor: ['lodash'],
    extend(config, { dev }) {
      if (dev) {
        config.devtool = 'eval-source-map'
      }
      const urlLoader = config.module.rules.find((loader) => loader.loader === 'url-loader')
      // Increase limit to 100KB
      urlLoader.query.limit = 100000
    }
  }
}

```

## async-data

`异步数据`

- 在page中实现asyncData方法获取数据，然后使用this即可访问