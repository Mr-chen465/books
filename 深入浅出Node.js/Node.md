## 1. 浏览器浅析

浏览器执行过程：

![](./_assets/浏览器解析过程.png)

### 内核

### 引擎

## V8引擎

执行过程图解：

![](./_assets/V8引擎执行图解.png)



原理：

![](./_assets/V8引擎原理.png)



## Node.js架构

![](./_assets/Nodejs架构.png)







## Node全局对象

[官网](https://nodejs.org/dist/latest-v16.x/docs/api/globals.html)

- __filename（特殊的局部对象）: 文件路径
- __dirname（特殊的局部对象）：绝对路径
- process:  Node进程中相关的信息
- [console对象](https://nodejs.org/dist/latest-v16.x/docs/api/console.html)： trace（代码所在位置），log（打印），clear（清除控制台）等
- global：全局对象



## Node内置模块

- or
- http
- path
- url
- querystring
- fs
- crypto 加密

```javascript
const md5 = crypto.createHash('md5'); // 创建加密方式
const dataStr = md5..update(psw).digest('hex') // hex: 16进制
```





## Node模块化



#### CommonJS

#### AMD

#### CMD

#### ES6





## Node包管理工具



### NPM

node自带管理工具

- npm install实现流程

<img src="./_assets/npm -install实现流程.png" style="zoom:80%;" />



### Yarn

由Facebook、Google、Exponent和Tilde联合推出的JS包管理工具





### NPX

npx是npm5.2后自带的命令， 用于项目局部调试命令





### 个性化脚手架

#### 准备阶段

1. 创建文件夹并初始化配置

   ```javascript
   npm init -y
   ```

2. 创建入口文件`index.js`并在文件内***第一行***书编写以下代码

   ```javascript
   #!/usr/bin/env node
   
   console.log("lafeng cli")
   ```

3. 在package.json文件中添加`bin`属性

   `lafeng`为执行命令，可自定义， index.js为入口文件

   ```javascript
   “bin”: {
   	"lafeng": "index.js"
   }
   ```

4. 目录终端下运行 `npm link`

   与环境变量进行连接，并将`bin中的值设置为环境变量，想知道详细的可自行去查询。

5. 终端输入指令`lafeng`

   - 成功： 终端看到 `lafneg cli` 

   - 失败：`zsh: command not found: lafeng`（我使用mac报这个错）

     目前看来是环境变量出了问题，配置下环境变量即可

     

​		

#### 搭建中使用到的插件

- [Commander](https://github.com/tj/commander.js)

编写代码来描述你的命令行界面。 Commander 负责将参数解析为选项和命令参数，为问题显示使用错误，并实现一个有帮助的系统。

- [download-git-repo](https://www.npmjs.com/package/download-git-repo)

从(GitHub, GitLab, Bitbucket)中下载库并提取到项目中，场景：拉取对应模板项目

- [inquirer](https://www.npmjs.com/package/inquirer)

常用交互式命令行用户界面的集合，场景：用`vue create`创建项目时让用户配置的交互工具。

- [ejs](https://www.npmjs.com/package/ejs)

嵌入式JavaScript模板，场景：终端输入命令生成模板

- [open](https://www.npmjs.com/package/open)

打开诸如 URL、文件、可执行文件之类的东西，可跨平台。

#### 开始编写



1. 安装`Commander`插件，配置参数后可通过终端`lafeng --help`验证

   终端指令 `xxx --help`等，xxx是之前配置的指令`lafeng`

   ```javascript
   // lib/core/help.js 
   
   // .parse(process.argv)是必须得，否则配置无法生效
   // .version是配置版本号,输入 lafeng --version验证
   const program = require('commander')
   
   export default helpOption = () => {
     program
     .version(require('./package.json').version)
     .option('-p, --peppers', 'Add peppers')
     .option('-P, --pineapple', 'Add pineapple')
     .option('-b, --bbq-sauce', 'Add bbq sauce')
     .option('-c, --cheese [type]', 'Add the specified type of cheese [marble]', 'marble')
     .parse(process.argv);
   
     // on监听输入指令值
     progarm.on('--help', () => {
       console.log('控制台输出： xxx')
     })
   }
   
   ```

   ```javascript
   // index.js
   const helpOption = require('./lib/core/help')
   
   // 帮助配置
   helpOption()
   ```

   

2. 配置命令`lafeng create demo `生成项目并运行





## Node框架



#### Express



##### 核心源码解读

1. 调用`express()`到底创建了什么?
2. `app.listen()`如何启动服务器？
   1. 如何可以结合原生来启动服务器？
   2. express -> http.createSerter.listen
3. `app.use(中间件时)`内部到底发生了什么？
4. 用户发送了请求，中间件事如何被回调？
5. `next`为什么会执行下一个中间件



#### Koa 

轻量级nodejs框架



常使用第三方库

- koa-static 
- koa-router
- Koa-multer
- 

##### koa洋葱模型

 ![](./_assets/洋葱模型.png)







## Node中间件集合



- #### [multer](https://github.com/expressjs/multer/blob/master/doc/README-zh-cn.md) 上传文件

作用：用于处理 `multipart/form-data` 类型的表单数据，它主要用于上传文件。它是写在 [busboy](https://github.com/mscdex/busboy) 之上非常高效

```javascript
// 单文件上传
const upload = multer({dest: "uploads/"})
app.post('/upload', upload.single('file'), (req, res, next) => {
  console.log(req.file.buffer)
  res.end('上传成功')
})

// -------------------------------------

// 添加后缀名
const storage = multer.diskStorage({
  destination: (req.,file,cb) => {
    cb(null, "uploads/")
  },
  filename: (req, file, cb) => {
    cb(null, Data.now() + path.extname(file.originalname))
  }
})

const upload = multer({storage})

app.post('/upload', upload.single('file'), (req, res, next) => {
  console.log(req.file.buffer)
  res.end('上传成功')
})
```



- **[morgan](https://github.com/expressjs/morgan) 日志保存**

```javascript
const logWriter = fs.createWriteStream('目标文件路径', { flags: 'a+'})
app.use(morgan('combined', {stram: logWriter }))
```



- 





## Node项目使用的插件



- nodemon  启动node项目，热更新
- dotenv  读取项目中.env文件中的参数变量（可将port、mysql参数写进等）
- koa-router
- Koa-session （通常是用token）
- mysql2
- jsonwebtoken 用于token验证



## Node常用方法(原生)



- 图片上传

方法一

<img src="./_assets/node图片上传-1.png"  />



方法二

<img src="./_assets/node图片上传-2.png"  />



## HTTP



## 前后端访问验证

### Cookie与Session



缺点：

- cookie会被附加在每个http请求中，造成不必要的资源浪费
- cookie是明文传递的，有安全隐患
- cookie大小限制是4KB，对于复杂的需求是不够的
- 对于浏览器外的客户端（IOS、Andriod），必须要手动设置
- 对于分布式系统和服务器集群中难以保证能正常的解析session



### JWT实现Token机制

![](./_assets/JWT实现Token机制.png)



- ### 使用openssl设置公钥与私钥（非对称加密）

在对应目录下打开终端输入以下命令

```javascript
openssl
genrsa -out private.key 1024 // 公钥
rsa -in private.key -pubout -out public.key // 私钥
```



##  数据库



### 关系型数据库

特点：

- 通常会创建多个二维数据表；
- 数据表之间相互关联，形成一对一、一对多、多对多的关系；
- 可以利用SQL语句进行多张表的查询；
- 支持事务，对数据的访问更加安全；



#### MySQL



#### Oracle



#### DB2



#### SQL Server



#### Postgre SQL











### 非关系型数据库(NoSQL)

特点：

- 存储数据较自由，可以直接将json数据直接传入数据库中；
- 基于Key-value的对应关系，并且查询过程中不需要经过SQL解析，所以性能更高；
- 不支持事务，需要在自己的程序中来保证一些原子性操作；
- 一般应用应用于进行大量数据存储





#### MongoDB



#### Redis



#### Memcached



#### HBse





## 面试题

### 1. V8引擎原理？

### 2. 浏览器执行过程（页面渲染过程）？





 
