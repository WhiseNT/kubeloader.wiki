# Latest Test Update - KubeLoader 0.0.8-es (ModernJS)
current version:v0.0.8-es4

es4 start to use Javet and Babel to convert source code.

es4版本开始使用Javet和Babel来转换源代码

ModernJS module uses source code conversion to let you write TypeScript and ES6+ syntax in KubeJS scripts — all running on original Rhino.

现代吉斯模块使用“源代码转换”来让你能够在编写KubeJS脚本时使用TypeScript和ES6语法。————脚本仍然运行在原始的Rhino上。

## 语法支持：

### TypeScript:

类型注解（参数、返回值、变量） / Type Annotations (Parameters, Return Types, Variables)  
```typescript
function greet(name: string): void {}
const id: number = 123;
```
接口声明 / Interface Declaration  
```typescript
interface Player {
  name: string;
  health: number;
}
```
类型别名 / Type Alias  
```typescript
type ID = string | number;
type Callback<T> = (item: T) => void;
```
泛型函数与箭头函数 / Generic Functions and Arrow Functions  
```typescript
function identity<T>(arg: T): T { return arg; }
const mapper = <T>(x: T): string => String(x);
```
类中的类型注解 / Type Annotations in Classes  
```typescript
class Service {
  name: string = "default";
  log(msg: string): void {}
}
```
可选属性与可选参数 / Optional Properties and Parameters  
```typescript
interface Config { timeout?: number; }
function init(options?: Config) {}
```
对象字面量中的字面值（自动保留） / Object Literal Values (Preserved Automatically)  
```typescript
const cfg = { port: 8080, ssl: true, tags: ["a", "b"] };
```
类实现子句（`implements`） / Class Implements Clause  
```typescript
class MyLogger implements Logger<Player> {}
```


### JavaScript:

类声明 / Class Declaration
```javascript
class Util { constructor() {} }
```

类继承 / super
```javascript
class Logger extends Util {
  constructor(id) {
    super(id);
  }
}
```

实例字段 / (Class Property Initialization)
```javascript
class Dog {
  name = "unknown";
}
```

静态字段 / Static Fields
```javascript
class Util {
  static version = "1.0";
}
```
类中箭头函数 / Arrow Function Fields in Class
```javascript
class Logger {
  cache = [];
  push = (msg) => this.cache.push(msg);
}
```
默认参数 / Default Parameters
```javascript
function createLogger(id = 0, level = "debug") { ... }
```
对象属性简写 / Object Property Shorthand
```javascript
const x = 1, y = 2;
return { x, y };
```