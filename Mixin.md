# KLM

KubeLoader提供了一套类似于"Spongepowered Mixin"的"KubeLoader Mixin"工具，用于对JavaScript脚本文件进行代码注入和修改。

其应用主要在内容包系统，让内容包能像模组一样，拥有对其他内容包的修改能力。

**注：这不是允许js使用spongepowered mixin的模块，不要和被禁止的"MixinJS"混为一谈。**

## KLM 组成部分

### 脚本位置

Mixin脚本存在于`kubejs/mixin_scripts`文件夹，和server_scripts、startup_scripts....同级

在Startup脚本重载的时候会一并重载KLM,在进入世界后使用指令重载脚本的同时也会重载所有的KLM脚本。


### KLM注释

编写一个KLM脚本最重要的是编写Mixin注释，其结构如下

```javascript
//mixin(value = "文件地址")
```
文件地址你可以在kubejs的log中查看：

例如在`[INFO] Loaded script startup_scripts:ts.js in 0.004 s`中,文件地址是"startup_scripts:ts.js"

注:每一个KLM脚本文件只允许有一个Mixin注释,如果一个KLM脚本文件中带有多个Mixin注释，选择第一个注释。

### KLM对象
使用KLM关键字创建一个KLM对象，一个KLM脚本文件可以创建多个KLM对象。
每个KLM对象都具有如下属性：
 - 类型
 - 位置
 - 目标
 - 位置定位
 - 优先级
 - 注入代码

通过链式调用的形式给KLM对象的属性赋值。

### 类型 (type)

指定Mixin目标的类型

| 值 | 描述 |
|------|-----|
| FunctionDeclaration | 函数声明 |
| EventSubscription | 事件订阅 |

### 位置 (at)

指定注入代码在目标位置的相对位置

对于函数声明，开头和结尾是其函数体的开头和结尾

示例：
```javascript
function testFunc() {
  //head注入点
  console.log("原函数代码")
  //tail注入点
}

```

对于事件订阅，开头是其回调函数的开头和结尾

示例：
```javascript
StartupEvents.init(event=>{
  //head注入点
  console.log("原事件代码")
  //tail注入点
})
```

| 值 | 描述 |
|----|------|
| head | 在Mixin目标的开头注入代码 |
| tail | 在Mixin目标的末尾注入代码 |

### 目标 (in)

指定要注入的目标名称，可以是:
- 函数名（对于FunctionDeclaration类型）例如对于 `function testFunc() {}` ,使用 `testFunc` 定位
- 事件名（对于EventSubscription类型），例如 `StartupEvents.init`

### 位置定位 (locate)

当目标文件中有多个相同类型的事件订阅时，使用此参数指定要注入的具体位置。
位置从0开始计数。

例如，如果一个文件中有3个`StartupEvents.init`事件订阅，可以使用：
- `.locate(0)` - 注入到第一个
- `.locate(1)` - 注入到第二个
- `.locate(2)` - 注入到第三个

### 优先级 (priority)

指定KLM对象的优先级，数值越高优先级越高。默认值为0。
具有较高优先级的Mixin会先被应用，实际上表现如下：
mixin对象1 优先级0 注入位置head 注入内容console.log("优先级0")

mixin对象2 优先级1 注入位置head 注入内容console.log("优先级1")

被注入代码：

function func() {
  console.log("优先级1") //后注入的代码反而更前运行
  console.log("优先级0") 
}


### 注入内容 (inject)

对于需要注入的具体内容，使用.inject(...) 来包裹一个函数声明(函数名称可以随意编写,实际注入内容只包含其函数体)

你可以用jsdoc和在函数参数中添加对应的参数（要和注入代码的参数名称相同）来辅助编写


如：
```javascript
    (其他属性).inject(/**@param {Internal.RegistryEventJS_} event */
        function testMixin(event) {
        console.log('InjectToRegistry')
        function outerFunc() {
           console.log("inject outerFunc")
        }
        outerFunc()
    })
}) 


```

## KLM 语法

KLM 使用链式调用语法，基本结构如下：

```javascript
KLM.type('类型')
     .at('位置')
     .in('目标')
     .locate(1)     // 可选,默认0
     .priority(1)     // 可选,默认0
     .inject(function onFunc() {
         // 要注入的代码
     })
```


### FunctionDeclaration 类型示例

```javascript
KLM.type('FunctionDeclaration')
     .at('head')
     .in('myFunction')
     .inject(function onMyFunction() {
         console.log('在myFunction函数开头注入的代码');
     })
```


### EventSubscription 类型示例

```javascript
KLM.type('EventSubscription')
     .at('head')
     .in('StartupEvents.init')
     .locate(1)
     .priority(10)
     .inject(function onInit() {
         console.log('在第二个StartupEvents.init事件订阅开头注入的代码');
     })
```

