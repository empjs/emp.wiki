### 引言
本文讲述的是react项目中如何接入和使用emp。接入的场景主要是两种, 第一种是通过@efox/emp-cli初始化新建项目（已默认接入），第二种就是现有的react项目如何改造emp。

### 一.通过[@efox/emp-cli](https://github.com/efoxTeam/emp/tree/main/packages/emp-cli)初始化新建项目

**EMP快速初始化项目**
```js
npx @efox/emp-cli init
```
+ 通过[EMP](https://github.com/efoxTeam/emp/tree/main/packages/emp-cli)快速初始化react-base和react-project两个项目。
+ 接下来yarn & yarn dev。运行react-base，react-project这两个项目后会发现，这两个项目已经相互调用了对方expose出来的组件。
+ 引用远程模块，导出模块，以及共享依赖都是通过**emp-config.js**来做配置，下面我们就来具体讲讲如何配置。
#### 如何引用远程模块
```js
remotes: {
          '@emp/react-project': 'empReactBase',
        },
```
```js
const remoteEntry = 'http://localhost:8001/emp.js'

config.plugin('html').tap(args => {
    args[0] = {
      ...args[0],
      ...{
        title: 'EMP-Base-Project',
        files: {
          js: [remoteEntry],
        },
      },
    }
    return args
  })
```
+ remoteEntry：对应的远程模块js地址。
+ '@emp/react-project'：模块别名；'empReactProject'：引用的远程模块挂载下全局下的变量名
#### 如何使用远程模块组件
```js
import HelloDEMO from '@emp/react-base/components/Demo'

const App = () => (
  <>
    <HelloDEMO />
  </>
)
export default App
```
#### 如何导出模块和共享依赖
```js
const port = 8002
const projectName = 'empReactProject'
const publicPath = `http://localhost:${port}/`
```
```js
config.plugin('mf').tap(args => {
    args[0] = {
      ...args[0],
      ...{
        name: projectName,
        library: {type: 'var', name: projectName},
        filename: 'emp.js',
        remotes: {
          '@emp/react-base': 'empReactBase',
        },
        exposes: {
          './components/Hello': 'src/components/Hello',
          './helper': 'src/helper',
        },
        shared: {
          ...dependencies,
        },
      },
    }
    return args
  })
```
+ name：必传且唯一，作为关键名称用于第三方引用，相当于一个alias，引用方式${name}/${expose}
+ library: 声明一个挂载在全局下的变量名，其中name即为umd的name
+ filename: 构建后的chunk名称
+ Exposes: 作为被引用方最关键的配置项，用于暴露对外提供的modules模块
+ shared: 声明共享的第三方资源
***
### 二.已经react项目如何接入EMP
1.修改package.json，修改scripts，devDependencies， dependencies后，重新yarn 或者npm install.
```js
"scripts": {
    "dev": "emp dev",
    "dev:hot": "emp dev --hot",
    "build": "emp build",
    "build:ts": "emp build -t",
    "build:lab": "emp build --env lab",
    "tss": "emp tss http://localhost:8001/index.d.ts -n @emp-react-base.d.ts",
    "start": "emp serve",
    "analyze": "emp build --analyze"
  },
  "devDependencies": {
    "@efox/emp-cli": "^1.1.19",
    "@efox/emp-tsconfig": "^1.0.5",
    "@efox/eslint-config-react-prittier-ts": "^1.1.0",
  },
  "dependencies": {
    "react": "^17.0.1",
    "react-dom": "^17.0.1"
  }
```
2.在当前项目根目录下添加emp-config.js，内容如下：
```js
const path = require('path')
const packagePath = path.join(path.resolve('./'), 'package.json')
const {dependencies} = require(packagePath)
console.log(packagePath)

module.exports = ({config, env}) => {
  const port = 8003
  const projectName = 'projectName'
  const publicPath = `http://localhost:${port}/`
  config.plugin('mf').tap(args => {
    args[0] = {
      ...args[0],
      ...{
        // 项目名称
        name: projectName,
        // 暴露项目的全局变量名
        library: {type: 'var', name: projectName},
        // 被远程引入的文件名
        filename: 'emp.js',
        // 远程项目别名:远程引入的项目名
        remotes: {
          '@emp/react-base': 'empReactBase',
        },
        // 需要暴露的东西
        exposes: {
          // 别名:组件的路径，例如：
          //'./configs/index': 'src/configs/index',
        },
        shared: {...dependencies},
      },
    }
    return args
  })
  config.output.publicPath(publicPath)
  config.devServer.port(port)
  config.plugin('html').tap(args => {
    args[0] = {
      ...args[0],
      ...{
        files: {
          js: ['http://localhost:8001/emp.js'],
        },
      },
    }
    return args
  })
}
```
3.在src目录下增加入口文件bootstrap.tsx和 index.ts。 
其中index.ts文件内容如下：
```js
import('./bootstrap')
```
bootstrap.tsx内容如下：
```js
import React from 'react'
import ReactDOM from 'react-dom'
import App from 'src/view/index' //原来项目的入口文件
ReactDOM.render(<App />, document.getElementById('emp-root'))
```
4.项目中引用远程组件
```js
import HelloDEMO from '@emp/react-base/components/Demo'
const App = () => (
  <>
    <HelloDEMO />
  </>
)
export default App
```
####接入过程中，遇到问题汇总
+ 项目中如果使用了@别名，需要在emp-config.js增加以下代码
```js
  config.resolve.alias
    .set('@', path.resolve('./', 'src'))
```
+ 在webpack5中是默认没有node的core module，如果使用了这些核心库。需要在emp-config.js增加这些核心库，代码如下：
```js
  config.resolve.alias
    .set('zlib',"browserify-zlib")
    .set('assert', "assert")
    .set('buffer', "buffer")
    .set('util', "util")
    .set('stream', "stream-browserify")
    .set('timers', "timers-browserify")
```

