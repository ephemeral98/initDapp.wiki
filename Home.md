## 运行模式

#### 开发环境

```
// 使用测试链
yarn dev
// 使用主链
yarn dev:main
```

#### 线上打包环境

1. 打包到根路径

```
// 使用测试链
yarn build:test
// 使用主链
yarn build:main
```

2. 打包到子路径

```
// 使用测试链
yarn build:childTest
// 使用主链
yarn build:childMain

// 然后放到直接子路径 名字为: childTest(childMain) 即可。
// 想换子路径名字，请全局修改 childTest(childMain)
// 最后访问 http: http://x.xxx.xxx.xxx/initDapp/#/
```

---

## 与合约交互相关

### [触发方法](/ephemeral98/initDapp/wiki/useAction)

- useAction

  1. useRead
  2. useWrite

- bpAction
  1. bpRead
  2. bpWrite

### [构建合约对象方法](/ephemeral98/initDapp/wiki/actions)

即：@/contractsApi/useXXX.ts 文件

---

## 常用指令

即：@/utils/bpDirective.ts 文件

---

## [关于计算](/ephemeral98/initDapp/wiki/bpMath)

> 二次封装 math.js 库，解决 js 精度丢失问题

---

## [路由工具](/ephemeral98/initDapp/wiki/router)

在一些特别情况下使用 vue-router

---

## [全局状态管理](/ephemeral98/initDapp/wiki/store)

使用 pinia 创建的全局状态管理

---

## [常用 hooks](/ephemeral98/initDapp/wiki/hooks)

---

## [全局组件](/ephemeral98/initDapp/wiki/commonCps)

- bp-button

- bp-swiper

- GlobalLoading

---

## [一些报错总结](/ephemeral98/initDapp/wiki/error)

---

# 体验一下

```ts
import { ethers } from 'ethers';
const provider = new ethers.providers.Web3Provider(window.ethereum, 'any');
const signer = provider.getSigner();

const obj = new ethers.Contract(合约地址, 合约abi, signer);
// obj是合约对象，先看看合约对象有没有你要调的方法

// 比如：授权
const resp = await obj.approve(授权的地址, ethers.constants.MaxUint256);
await resp?.wait?.();
```

## PS:

由于 vite 使用 js 的 debugger 的时候，总是跳到不准确的地方，所以建议使用 vsCode 打断点：

```
{
  // 使用 IntelliSense 了解相关属性。
  // 悬停以查看现有属性的描述。
  // 欲了解更多信息，请访问: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Launch Edge",
      "request": "launch",
      "type": "chrome",
      "url": "http://localhost:3100", // 写自己的端口号
      "webRoot": "${workspaceFolder}/src",
    },
  ]
}
```
