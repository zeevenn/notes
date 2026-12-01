---
title: 执行上下文
date: 2022-04-21
icon: context
category:
  - JavaScript
tag:
  - language advanced
---

执行上下文（Execution Context）是规范用来记录代码执行状态的机制，包括当前执行位置、变量查找所用的环境等。它是一个内部数据结构。

脚本、函数调用、`eval` 执行字符串代码和 ES 模块求值都会涉及执行上下文。普通脚本执行时建立全局执行上下文；每次调用函数时建立新的函数执行上下文，同一函数的多次调用不会共用一个上下文。

全局执行上下文与全局对象不是同一个东西。同一页面中的多个普通脚本可以共享全局环境，但各自的执行上下文会分别建立。

以浏览器普通脚本中的同步调用为例：

```js
function baz() {
  var foo = 3
  console.log(foo) // 3
}

function bar() {
  var foo = 2
  console.log(foo) // 2
  baz()
}

var foo = 1
console.log(foo) // 1
bar()
console.log(foo) // 1
```

这个脚本先输出全局变量 `foo` 的值 `1`，调用 `bar()` 输出 `2`，再调用 `baz()` 输出 `3`，最后回到脚本输出 `1`。两个函数分别声明了局部变量 `foo`，没有修改全局的同名变量。

![example](https://raw.githubusercontent.com/dribble-njr/typora-njr/master/img/example1.png)

## 执行上下文栈

执行上下文栈（Execution Context Stack）也叫调用栈。普通同步调用中，进入函数时将其执行上下文压入栈顶，调用者暂停；函数返回后弹出，调用者继续执行。

下面的调用顺序是脚本 → `baz()` → `bar()` → `foo()`：

```js
console.log('global execution context')

function foo() {
  console.log('foo 正在执行')
  console.log('foo 结束执行')
}

function bar() {
  console.log('bar 正在执行')
  foo()
  console.log('bar 结束执行')
}

function baz() {
  console.log('baz 正在执行')
  bar()
  console.log('baz 结束执行')
}

baz()
console.log('program successfully executed')

// global execution context
// baz 正在执行
// bar 正在执行
// foo 正在执行
// foo 结束执行
// bar 结束执行
// baz 结束执行
// program successfully executed
```

调用过程中，上下文依次入栈，再按相反顺序出栈：

![执行上下文栈](https://raw.githubusercontent.com/dribble-njr/typora-njr/master/img/example2.png)

调用栈记录当前的调用关系；异步回调与任务队列如何配合调用栈执行见 [事件循环](./event-loop.md)。变量沿哪一层环境查找，则由作用域链决定。

## 作用域链

作用域决定名称在哪些代码中可见。变量从当前作用域沿作用域链（Scope Chain）逐级向外查找，找到同名绑定就停止。这里的绑定是变量名与其值之间的关联；外层关系由函数定义的位置决定，不由谁调用这个函数决定。

```js
var color = 'blue'

function readColor() {
  console.log(color) // blue
}

function changeColor() {
  var color = 'red'
  readColor()
}

changeColor()
```

作用域的嵌套关系，以及调用 `readColor()` 时的调用栈与作用域链：

```text
全局环境
┌──────────────────────────────┐
│ ├── color: 'blue'            │
│ ├── readColor()              │
│ │   ┌──────────────────────┐ │
│ │   │                      │ │
│ │   └──────────────────────┘ │
│ └── changeColor()            │
│     ┌──────────────────────┐ │
│     │ └── color: 'red'     │ │
│     └──────────────────────┘ │
└──────────────────────────────┘

调用栈：  脚本 → changeColor → readColor
作用域链：readColor → 全局环境
```

此时调用栈中有 `changeColor()`，但从嵌套关系可以看到，`readColor` 定义在全局环境中，与 `changeColor` 是并列关系，并不在 `changeColor` 内部。`readColor()` 自身没有声明 `color`，向外查找只会进入全局环境，因此读到的是 `'blue'`。

上例中的全局环境不等于全局对象。浏览器普通脚本顶层的 `var` 声明通常对应 `window` 的属性，顶层 `let`、`const` 的绑定也在全局环境中，但不会成为 `window` 的属性。

### 上下文出栈与闭包

函数返回后，其上下文出栈，但这不意味着局部绑定立即消失。内部函数可以保留对外层环境的引用，这种函数与其外层环境的组合称为闭包：

```js
function createCounter() {
  let count = 0

  return function increment() {
    count += 1
    return count
  }
}

const counter = createCounter()
console.log(counter()) // 1
console.log(counter()) // 2
```

`createCounter()` 已经返回，`counter` 仍能访问并修改同一个 `count` 绑定。后续调用 `counter()` 会建立新的函数执行上下文，不会让 `createCounter()` 的上下文重新入栈。

## 词法环境与变量环境

现行规范用环境记录（Environment Record）保存变量名等标识符的绑定，记录通过 `[[OuterEnv]]` 引用外层环境，形成作用域链。函数创建时，会通过内部槽 `[[Environment]]` 保存当时的外层环境。

执行上下文通过两个字段关联这些环境记录：

- `LexicalEnvironment`：变量查找的起点。
- `VariableEnvironment`：保存 `var` 声明所创建绑定的环境。

它们可以指向同一个环境记录，也可以指向不同的记录，并不是分别只存 `let` / `const` 和 `var` 的两种容器。

### 块级作用域

`let`、`const` 的块级作用域会改变变量查找的起点。以下函数采用严格模式（使函数体直接共用一层函数环境），其中 `var a` 与块内的 `let b`、`const c` 属于不同环境：

```js
function demo() {
  'use strict'
  var a = 1

  {
    let b = 2
    const c = 3
    console.log(a, b, c) // 1 2 3
  }

  console.log(a) // 1
}

demo()
```

执行块内的 `console.log` 时，环境关系如下：

```text
LexicalEnvironment
        │
        ▼
块环境记录 { b: 2, c: 3 }
        │ [[OuterEnv]]
        ▼
函数环境记录 { a: 1 } ◀── VariableEnvironment
        │ [[OuterEnv]]
        ▼
      外层环境
```

`let b` 和 `const c` 的绑定保存在块环境记录里，`var a` 的绑定保存在函数环境记录里。查找三个变量都从 `LexicalEnvironment` 开始：`b`、`c` 在当前块中找到，`a` 则沿外层环境找到。不会因为 `a` 用 `var` 声明，就改从 `VariableEnvironment` 开始查找。

离开块后，查找起点恢复到函数环境，`b`、`c` 不再能从外部访问。`VariableEnvironment` 始终指向本次函数调用的变量环境。

### 绑定建立与初始化

绑定可以先建立，再初始化为具体的值。函数体或块中的语句开始执行前，会先处理对应的声明：

- `var` 声明的绑定会预先建立；没有同名参数、函数声明等影响时，初始值为 `undefined`。声明中的赋值仍在执行到对应语句时发生。
- `let`、`const` 的绑定进入作用域时就已建立，但要到执行声明时才初始化；此前访问会抛出 `ReferenceError`，这段时间称为暂时性死区。
- 脚本、模块或函数体顶层的函数声明会预先绑定到函数对象，因此可以在声明语句之前调用。

```js
function demo() {
  console.log(a) // undefined
  var a = 1

  {
    console.log(a) // ReferenceError
    let a = 2
  }
}

demo()
```

块内的 `a` 已经遮蔽了外层的 `a`。查找找到这个尚未初始化的绑定就会报错，不会继续向外查找。变量提升描述的是声明的提前处理，代码中的赋值语句不会被移动。声明方式的对比见 [var、let、const 区别](./var-let-const.md)。

## 作用域与绑定示例

### 修改外层绑定

```js
var n = 100

function foo() {
  n = 200
}

foo()

console.log(n) // 200
```

`foo()` 没有声明局部的 `n`，赋值会沿作用域链找到并修改外层的 `n`。

### 局部声明遮蔽外层变量

```js
function foo() {
  console.log(n) // undefined
  var n = 200
  console.log(n) // 200
}

var n = 100
foo()
```

局部 `n` 在进入函数时已建立并初始化为 `undefined`，遮蔽了外层的 `n`。执行赋值后，局部 `n` 才变为 `200`。

### 未执行的赋值与已建立的绑定

```js
var a = 100

function foo() {
  console.log(a) // undefined
  return
  var a = 200
}

foo()
```

`var a` 的绑定会提前建立并初始化为 `undefined`；`return` 后的赋值 `a = 200` 不会执行。

### 非严格模式下给未声明名称赋值

在非严格模式、且外层没有声明 `b` 时：

```js
function foo() {
  var a = (b = 10)
}

foo()

console.log(b) // 10
console.log(a) // ReferenceError
```

`a` 是局部变量，`b = 10` 则会在全局对象上创建属性。`console.log(a)` 访问不到函数内的局部变量，会抛出异常。严格模式下，给未声明的 `b` 赋值时就会抛出 `ReferenceError`。

### 参数与外层同名变量

```js
var foo = 1

function bar(foo) {
  console.log(foo) // 123
  foo = 234
}

bar(123)
console.log(foo) // 1
```

形参 `foo` 初始化为实参值 `123`，在函数内遮蔽外层的同名变量。`foo = 234` 修改的是参数绑定，外层的 `foo` 仍为 `1`。

## this 绑定

`this` 是执行时关联的绑定值，不能理解成“当前函数的调用者”。对普通函数，它取决于调用方式：

```js
function readThis() {
  'use strict'
  return this
}

const obj = { readThis }

console.log(obj.readThis() === obj) // true
console.log(readThis()) // undefined
```

现行规范通过当前上下文的环境记录解析 `this`。普通函数的函数环境记录保存自己的 `this` 绑定；箭头函数没有自己的 `this` 绑定，会沿外层环境查找。

顶层 `this` 也要区分代码类型：浏览器普通脚本中是 `window`，ES 模块中是 `undefined`，Node.js CommonJS 文件中是模块包装函数接收到的 `module.exports`。具体调用规则见 [this 指向](./this-binding.md)。

## 历史规范中的模型

ES3 和 ES5 将可执行代码分为全局代码、函数代码和 `eval` 代码三类，并分别使用过不同的规范模型。以下术语用于解释相应版本的行为，不应与现行规范的字段混作同一套数据结构。

### ES3 中的执行上下文

ES3 用变量对象、作用域链和 `this` 值描述执行上下文。

#### 变量对象（Variable Object，VO）

变量对象保存声明的变量和函数；在函数代码中还保存形参。进入函数、执行函数体之前，会进行变量实例化：

1. 建立形参绑定，使用传入的实参初始化；没有对应实参时为 `undefined`。
2. 处理函数声明，将函数对象绑定到函数名；若已有同名绑定则会覆盖。
3. 为尚不存在的 `var` 名称建立绑定，初始值为 `undefined`；同名的已有参数或函数绑定不会被这一步覆盖。

赋值表达式要等执行到那条语句时才运行：

```js
function baz(a, b) {
  console.log(v1, v2) // undefined undefined

  function foo() {
    return 'foo'
  }

  var v1
  var v2 = 'v2'
  console.log(v2) // v2
}

baz(1, 2)
```

函数体开始执行前，绑定可以示意为：

```text
a         → 1
b         → 2
arguments → 对应本次调用的 arguments 对象
foo       → 函数对象
v1        → undefined
v2        → undefined
```

`v2` 在执行到 `var v2 = 'v2'` 时才变为字符串 `'v2'`。

#### 活动对象（Activation Object，AO）

进入函数上下文时创建活动对象，并把它用作该次调用的变量对象。它会先获得 `arguments` 属性，再参与变量实例化。AO 是函数上下文中的 VO，不是 VO 在执行阶段变成的另一种对象。

#### 函数的 `[[Scope]]`

ES3 中，函数创建时通过内部属性 `[[Scope]]` 保存当时的作用域链；调用时，将本次调用的 AO 放到这条链的最前面：

```text
函数调用的作用域链 = 当前调用的 AO + 函数创建时保存的 [[Scope]]
```

### ES5 中的执行上下文

ES5 改用词法环境（Lexical Environment）描述名称绑定及其外层关系。词法环境由环境记录（保存绑定）和外层词法环境引用组成；这些外层引用连接起来，仍然构成作用域链。

执行上下文包含三个相关部分：

- `LexicalEnvironment`：解析变量名时从哪个环境开始查找。
- `VariableEnvironment`：`var` 和函数声明的绑定放在哪个环境中。
- `ThisBinding`：当前上下文关联的 `this` 值。

`LexicalEnvironment` 和 `VariableEnvironment` 都引用词法环境，建立上下文时指向同一个环境。执行 `catch` 等代码时，变量查找的起点可以临时改变，但 `var` 声明所在的环境不会因此改变。它们不是两种分别只存某类变量的容器。
