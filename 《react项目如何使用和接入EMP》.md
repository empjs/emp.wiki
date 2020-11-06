## 引言

### 教你如何将EMP微前端方案应用到react项目，搭建react基站和业务工程
***

+ 通过[@efox/emp-cli](https://github.com/efoxTeam/emp/tree/main/packages/emp-cli)新建react-base基站项目和react-project业务工程项目
+ 接下来yarn & yarn dev后。运行react-base，react-project项目.
+ 我们需要重点关注的就是emp-config.js这个文件。这个文件里面配置引用远程模块，导出模块，以及共享依赖。接下来我们看看具体的代码：
```js
const path = require('path')
const packagePath = path.join(path.resolve('./'), 'package.json')
const {dependencies} = require(packagePath)

module.exports = ({config, env, empEnv}) => {
  console.log('empEnv===> 部署环境变量 serve模式不需要该变量', empEnv, env)
  const port = 8002
  const projectName = 'empReactProject'
  const publicPath = `http://localhost:${port}/`
  const remoteEntry = 'http://localhost:8001/emp.js'
  //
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
        // shared: ['react', 'react-dom'],
        shared: {
          ...dependencies,
        },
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
        title: 'EMP - Project',
        files: {
          js: [remoteEntry],
        },
      },
    }
    return args
  })
}

```
### 远程模块的引用
+ 远程模块的引用主要是remoteEntry，remotes这两个参数的配置。
```js
const remoteEntry = 'http://localhost:8002/emp.js'
```
remoteEntry是对应的远程模块js地址。
```js
remotes: {
          '@emp/react-project': 'empReactProject',
        },
```
remotes中参数含义 
'@emp/react-project'：参数别名；'empReactProject'：引用的远程模块项目名称

+ 在react-project项目App.tsx，我们可以看到如何引用react-base的组件
```js
import React from 'react'
import Hello from './components/Hello'
import HelloDEMO from '@emp/react-base/components/Demo'
const Hello2 = React.lazy(() => import('@emp/react-base/components/Demo'))
const config = await import('@emp/react-base/configs/index')
const App = () => (
  <>
    <Hello compiler="TypeScript 2" framework="React Project" />
    <div style={{backgroundColor: '#eee', padding: '20px'}}>
      <h2>remote import load one!!</h2>
      <HelloDEMO />
      <h2>remote lazy load</h2>
      <React.Suspense fallback={<div />}>
        <Hello2 />
      </React.Suspense>
      process.env.EMP_ENV:{process.env.EMP_ENV}
      <p>config:{JSON.stringify(config.default)}</p>
    </div>
  </>
)
export default App

```
### 导出模块
```js
const publicPath = `http://localhost:${port}/`
+ publicPath导出模块的url地址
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

