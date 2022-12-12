## 与合约交互相关

### [触发方法](https://github.com/ephemeral98/initDapp/wiki/%E8%A7%A6%E5%8F%91%E5%90%88%E7%BA%A6%E6%96%B9%E6%B3%95)

- useAction

  1. useRead
  2. useWrite

- bpAction
  1. bpRead
  2. bpWrite

### [构建合约对象方法](https://github.com/ephemeral98/initDapp/wiki/%E5%85%B3%E4%BA%8E%E8%AE%A1%E7%AE%97)

即：@/contractsApi/useXXX.ts 文件

## 常用指令

即：@/utils/bpDirective.ts 文件

## [关于计算](https://github.com/ephemeral98/initDapp/wiki/%E5%85%B3%E4%BA%8E%E8%AE%A1%E7%AE%97)

> 二次封装 math.js 库，解决 js 精度丢失问题

## [路由工具](https://github.com/ephemeral98/initDapp/wiki/%E8%B7%AF%E7%94%B1)

在一些特别情况下使用 vue-router

## [全局状态管理](https://github.com/ephemeral98/initDapp/wiki/%E5%85%B1%E4%BA%AB%E5%85%A8%E5%B1%80%E6%95%B0%E6%8D%AE)

使用 pinia 创建的全局状态管理

## [常用 hooks](/hooks)

## [全局组件](https://github.com/ephemeral98/initDapp/wiki/%E5%90%88%E7%BA%A6%E4%BA%A4%E4%BA%92%E7%9A%84-hook)

- bp-button

- bp-swiper

- GlobalLoading

## [一些报错总结](https://github.com/ephemeral98/initDapp/wiki/%E6%8A%A5%E9%94%99%E6%80%BB%E7%BB%93)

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
