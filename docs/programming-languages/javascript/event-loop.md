---
title: 事件循环
date: 2022-09-13
category:
  - JavaScript
tag:
  - 事件循环
---

JavaScript 在浏览器主线程上单线程执行，但定时器、网络请求和用户交互等操作不能阻塞主线程。**事件循环（Event Loop）** 是运行环境用来协调主线程、异步宿主能力与回调队列的调度机制：耗时工作交由宿主环境处理，结果就绪后将回调排入队列，主线程空闲时再按规则取出执行。浏览器和 Node.js 都遵循这一思路，具体调度规则由各自运行环境决定。

## 为什么需要事件循环

### 单线程约束与阻塞问题

JavaScript 最初用于操作浏览器中的 DOM（文档对象模型）。如果允许多个线程同时读写同一棵 DOM 树——例如一个线程修改节点文本，另一个线程同时删除该节点——就必须引入锁和线程同步机制，大幅提高前端开发复杂度。因此，浏览器只用一条主线程顺序执行 JavaScript，并且主线程还要兼顾样式计算、布局和页面绘制。

只有一条主线程意味着同一时刻只能执行一段代码。函数调用逐层压入调用栈，返回时退出调用栈（调用栈的执行细节见 [执行上下文](./execution-context.md)）。如果网络请求、定时器等待这类耗时操作直接在主线程上同步等待，调用栈会被持续占住，页面点击、滚动和重绘都会卡死。

### 主线程与宿主环境的分工

为避免阻塞，浏览器将计时、网络通信、DOM 事件监听等耗时工作交给主线程之外的宿主模块处理。主线程只负责发起操作并登记回调，随后继续执行后续代码；操作完成后，宿主把回调放入任务队列。等当前调用栈清空，事件循环就从队列中取出下一个回调压入调用栈执行。

![调用栈、浏览器 API 与双队列（微任务队列 / 任务队列）的协作](./img/0017/event-loop-dual-queue.jpg)

哪怕定时器延迟设为 `0`，回调也必须等当前同步代码执行完毕、调用栈清空后才有机会运行：

```js
console.log('开始')

setTimeout(() => {
  console.log('定时器回调')
}, 0)

console.log('结束')
```

输出：

```txt
开始
结束
定时器回调
```

调用 `setTimeout()` 时，浏览器登记定时器后立即返回，主线程继续执行 `console.log('结束')`。延迟条件满足后，回调进入任务队列，等待本轮同步代码结束再被事件循环取出执行。

## 浏览器中的任务与微任务

### 为什么需要微任务

浏览器把定时器回调、用户点击与输入事件的派发、跨窗口消息处理等工作组织成**任务（task，也常称宏任务）**。事件循环每次只选择一个可执行任务执行，两个任务之间还可能插入页面渲染。

仅有任务队列并不够用。如果 `Promise.then()` 的回调或 `MutationObserver` 的 DOM 变更通知也只能排在普通任务队尾，它们就可能被排在前面的定时器、点击事件或页面绘制推迟，细粒度的异步状态流转难以控制。

为此，浏览器单独设立了**微任务（microtask）**队列，用来安排“当前同步代码结束后、下一轮任务和渲染开始前”必须立即完成的收尾工作。

```js
console.log('A')

setTimeout(() => {
  console.log('B')
}, 0)

Promise.resolve().then(() => {
  console.log('C')
})

console.log('D')
```

输出：

```txt
A
D
C
B
```

同步代码先输出 `A` 和 `D`。`Promise.resolve()` 已经完成，注册的 `then()` 回调进入微任务队列；当前同步代码结束时立刻清空微任务，输出 `C`。定时器回调属于后续任务，最后输出 `B`。

### 一次循环的执行节奏

浏览器按以下节奏不断循环：

![浏览器事件循环中的任务、微任务与渲染节奏（图源：javascript.info）](./img/0017/jsinfo-event-loop-full.svg)

理解这个循环需要抓住两点：

- **多任务队列与来源顺序**：浏览器按来源（如用户交互、定时器、网络、渲染更新）组织任务，可以维护多个任务队列。同一任务源内的任务严格按入队顺序执行；不同任务源之间先执行哪一个，由浏览器的调度策略决定。
- **微任务检查点（microtask checkpoint）**：集中清空微任务队列的时机。检查点按入队顺序逐个执行微任务，**执行微任务期间新加入的微任务也会追加到队尾并在本次检查点内一并清空**，直到队列彻底为空，事件循环才会选择下一个任务。

除了每个任务结束之外，只要浏览器调用的一段脚本执行完毕且调用栈为空，也会触发微任务检查点。一个常见推论是：用户点击按钮由浏览器派发事件时，若同一元素绑定了两个监听器，第一个监听器返回后调用栈即为空，其中注册的微任务会先于第二个监听器执行；而如果是脚本同步调用 `element.dispatchEvent()`，外层脚本仍在调用栈中，微任务会等所有监听器同步返回后才统一执行。

### 渲染更新与主线程阻塞

JavaScript 修改 DOM 后，浏览器还需要计算样式、布局并绘制，用户才能看到画面变化。HTML 规范会根据屏幕刷新节奏和页面可见性判断是否存在渲染机会，并在时机到来时通过渲染任务源安排渲染更新任务。因此，两个相邻的 JavaScript 任务之间并不一定会发生绘制。

因为微任务检查点必须彻底清空后，事件循环才会进入下一个任务（包括渲染更新），微任务里的耗时逻辑会直接推迟画面显示。例如，点击回调把按钮文字改成“处理中”，随后在 `Promise.then()` 中执行一段耗时计算：文字虽然已经写入 DOM，但在微任务执行结束前浏览器无法进入渲染更新，页面要等计算结束后才会显示“处理中”。同理，若微任务不断递归创建新的微任务，当前检查点永远无法结束，后续任务和页面渲染都会被彻底阻塞。

`requestAnimationFrame()` 的回调在渲染更新过程中、下一次重绘前执行，适合更新动画状态；其中的耗时计算同样会推迟该帧显示。需要保持页面响应时，可以把大计算拆成多个小任务分批调度，或交给 [Web Worker](../../frontend/browser/web-worker.md) 在独立线程中执行。

## 拆解 Promise 链与 `async/await` 的执行顺序

理解事件循环后，排查异步代码顺序最容易踩的坑，是把“调用 API 注册回调”误当成“回调立刻进入微任务队列”。

### Promise 链：注册回调不等于立刻入队

调用 `.then()` 只负责注册回调。若此时 Promise 仍处于等待状态（pending），回调会先挂载在 Promise 上等待；只有当 Promise 状态确定（成功或失败）后，对应的回调才会进入微任务队列。对已经确定状态的 Promise 调用 `.then()`，回调才会当场入队。

```js
console.log('script start')

Promise.resolve()
  .then(() => console.log('promise1'))
  .then(() => console.log('promise2'))

queueMicrotask(() => console.log('queueMicrotask'))

console.log('script end')
```

输出：

```txt
script start
script end
promise1
queueMicrotask
promise2
```

同步代码执行完时，微任务队列中依次是 `promise1` 和 `queueMicrotask`。第二个 `.then()` 挂在第一个 `.then()` 返回的新 Promise 上，而这个新 Promise 要等 `promise1` 回调执行完才会完成，因此 `promise2` 在 `promise1` 执行完后才追加到队尾，排在 `queueMicrotask` 之后，但仍在同一次微任务检查点内执行完毕。

### `async/await` 的暂停与恢复

`async` 函数从调用处开始**同步执行**，遇到 `await` 时暂停当前函数，将控制权交回调用方；等待的值就绪后，函数从暂停处通过微任务继续执行。

```js
async function run() {
  console.log('A')
  await 1
  console.log('B')
}

console.log('C')
run()
console.log('D')
```

输出：

```txt
C
A
D
B
```

即使 `await 1` 等待的是一个立即可用的普通值，`await` 之后的代码仍会通过微任务延后执行，因此先输出 `D` 再输出 `B`。若等待的是尚未完成的 Promise，函数会等它敲定后再恢复；若失败，则在 `await` 处抛出异常。

结合 `new Promise(executor)`（其中的 `executor` 在创建 Promise 时同步执行），可以完整拆解混合场景：

```js
async function async1() {
  console.log('async1 start')
  await async2()
  console.log('async1 end')
}

async function async2() {
  console.log('async2')
}

console.log('script start')
async1()

new Promise((resolve) => {
  console.log('promise1')
  resolve()
}).then(() => console.log('promise2'))

console.log('script end')
```

输出：

```txt
script start
async1 start
async2
promise1
script end
async1 end
promise2
```

`async2()` 同步打印并返回一个已完成的 Promise，随后将 `async1()` 后续恢复执行排入微任务队列；紧接着 `executor` 同步打印 `promise1` 并 `resolve()`，把 `promise2` 排到 `async1 end` 之后；同步代码打印 `script end` 后，按入队顺序清空两个微任务。

### 浏览器常见调度来源速查

| 回调或事件来源                                   | 类型           | 入队与调度方式                                 |
| ------------------------------------------------ | -------------- | ---------------------------------------------- |
| `setTimeout()`、`setInterval()` 的回调           | 任务（宏任务） | 延迟条件满足后安排定时器任务                   |
| 用户点击、输入等 DOM 事件派发                    | 任务（宏任务） | 浏览器安排事件派发任务，在派发过程中调用监听器 |
| `postMessage()`、`MessageChannel` 消息处理       | 任务（宏任务） | 通过消息任务调用处理函数                       |
| Promise 的 `then()`、`catch()`、`finally()` 回调 | 微任务         | Promise 状态确定后加入微任务队列               |
| `queueMicrotask()` 的回调                        | 微任务         | 直接加入微任务队列                             |
| `MutationObserver` 的通知回调                    | 微任务         | DOM 变化后通过微任务批量通知                   |

## Node.js 事件循环

Node.js 没有 DOM 和页面渲染，核心面向服务端高并发 I/O，底层由 **libuv** 驱动事件循环。网络通信通常交由操作系统提供的 I/O 多路复用机制（如 epoll、kqueue、IOCP），文件操作等部分任务使用 libuv 线程池，完成后把相应的 JavaScript 回调交给 Node 调度执行。

### libuv 的阶段循环

Node 执行完入口脚本后进入 libuv 事件循环，按固定阶段推进。每个阶段负责处理特定类型的回调；当某个 JavaScript 回调执行完毕返回 Node 调度边界时，Node 会先清空 `process.nextTick()` 队列和 V8 微任务队列，再继续执行同一阶段的下一个回调或推进到下一阶段。

![Node.js 事件循环：libuv 阶段与回调后的 nextTick、微任务处理](./img/0017/node-event-loop.jpg)

各阶段的主要职责：

| 阶段                | 主要工作                                                                                              |
| ------------------- | ----------------------------------------------------------------------------------------------------- |
| `timers`            | 执行已达到延迟条件的 `setTimeout()`、`setInterval()` 回调                                             |
| `pending callbacks` | 执行部分延迟处理的系统 I/O 回调                                                                       |
| `idle, prepare`     | 执行 libuv 内部准备工作                                                                               |
| `poll`              | 获取新的 I/O 事件并执行对应回调；没有就绪工作时可在此阻塞等待，等待时长受最近定时器和其他活跃工作影响 |
| `check`             | 执行 `setImmediate()` 回调                                                                            |
| `close callbacks`   | 执行部分资源关闭回调，例如套接字的 `'close'` 回调                                                     |

### `process.nextTick()` 与微任务

Node 在 V8 引擎的微任务队列（处理 Promise 回调和 `queueMicrotask()`）之外，额外维护了 `process.nextTick()` 队列。

在 CommonJS 入口脚本执行结束，或定时器、I/O 等回调返回 Node 调度边界时，Node 先清空 `nextTick` 队列，再清空 V8 微任务队列。处理微任务期间若新注册了 `nextTick` 回调，会等本次微任务队列清空后再执行，如此交替直到两类队列都为空。因此，同一阶段的两个 I/O 或定时器回调之间，也会执行前一个回调创建的 `nextTick` 和微任务。

将下面的代码保存为 `.cjs` 文件运行：

```js
console.log('start')

process.nextTick(() => console.log('nextTick'))
Promise.resolve().then(() => console.log('promise'))
queueMicrotask(() => console.log('microtask'))

console.log('end')
```

输出：

```txt
start
end
nextTick
promise
microtask
```

ES 模块（ESM）的顶层代码在异步模块加载流程中运行，此时 Node 已经处于微任务执行阶段。因此执行下面 `.mjs` 文件的顶层代码时，会先清空当前微任务队列，再处理 `nextTick`：

```js
import { nextTick } from 'node:process'

Promise.resolve().then(() => console.log('promise'))
queueMicrotask(() => console.log('microtask'))
nextTick(() => console.log('nextTick'))
```

输出：

```txt
promise
microtask
nextTick
```

模块格式影响的只是顶层代码的初始执行时机；一旦进入定时器或 I/O 回调，返回 Node 调度边界后仍按“先 `nextTick`、再微任务”的规则处理。

### `setTimeout()` 与 `setImmediate()`

`setTimeout(callback, delay)` 指定回调等待的最短延迟，到期后仍需等待事件循环进入 `timers` 阶段，实际耗时可能更长。Node 会把小于 `1`、大于 `2147483647` 或为 `NaN` 的延迟修正为 `1` 毫秒。

`setImmediate()` 的回调在 `check` 阶段执行。它与 `setTimeout(fn, 0)` 的先后顺序取决于注册位置：

- **主模块顶层同时注册**：顺序不固定。`setTimeout(fn, 0)` 实际按 `1` 毫秒处理，进程进入 `timers` 阶段时这 1 毫秒是否已经过去取决于启动耗时与系统调度——已过去则 `setTimeout` 先执行，否则先走到 `check` 阶段执行 `setImmediate`。
- **I/O 回调内同时注册**：`setImmediate()` 稳定先执行。I/O 回调运行在 `poll` 阶段，结束后事件循环会直接进入 `check` 阶段执行 `setImmediate()`，随后才有机会处理新注册的定时器。

将下面的代码保存为 `.cjs` 文件运行：

```js
const fs = require('node:fs')

fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0)
  setImmediate(() => console.log('immediate'))
})
```

输出：

```txt
immediate
timeout
```

## 按目标选择调度方式

| 目标                                         | 调度方式                                             |
| -------------------------------------------- | ---------------------------------------------------- |
| 当前同步代码结束后做短小的收尾处理           | `queueMicrotask()`，或已有 Promise 流程的后续回调    |
| 浏览器更新下一帧的动画状态                   | `requestAnimationFrame()`                            |
| 浏览器分批处理计算，让出主线程响应交互和渲染 | 将每批工作放到后续任务，例如通过 `setTimeout()` 调度 |
| Node 分批处理计算，给 I/O 执行机会           | 通过 `setImmediate()` 安排后续批次                   |
| 把耗时计算移出主线程                         | 浏览器使用 Web Worker，Node 使用 Worker Threads      |

`process.nextTick()` 仅适用于明确依赖其优先级的 Node 接口。持续递归追加 `nextTick` 或微任务会阻止事件循环推进，导致 I/O、定时器和页面渲染被饿死；需要让出控制权时，应将工作拆分到后续任务或阶段。
