## Practical Node.js：Building Real-world Scalable Web Apps
ß：NODE.JS项目实践 -- 构建可扩展的WEB引用/Azat Mardan

### 核心 Node 调试
1、使用‘debugger’调试 调用命令> node debug XXX.js
* next, n: 单步执行
* cont, c: 继续执行
* step, s: 单步执行并进入函数
* out , o: 从函数中跳出
* watch(expression): 将表达式expression 加入监视列表
∂:node debug 已被弃用[deprecated]，可以使用inspect[检查]
2、使用 调试命令> node inspector
* $ npm install -g node-inspector
* 
3、使用命令> node --inspect
ß: from https://nodejs.org/en/docs/guides/debugging-getting-started/
