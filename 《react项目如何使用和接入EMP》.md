## 引言

### 教你如何将EMP微前端方案应用到react项目，搭建react基站和业务工程
***

+ 通过[@efox/emp-cli](https://github.com/efoxTeam/emp/tree/main/packages/emp-cli)新建react-base基站项目和react-project业务工程项目
+ 接下来yarn & yarn dev后。运行react-base，react-project项目.
+ 在react-project项目App.tsx，我们可以看到引用了react-base的组件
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