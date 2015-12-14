# 函数
## define-handler
define-handler 用于同时定义路由规则以及相应的处理函数，先看一个例子

```lisp
(define-handler :get "/" index ()
  "Hello, world!")
```

假设 Web 应用已经启动，监听的端口为4242，那么可以使用 curl 进行测试，如下
```
curl 'http://localhost:4242'
```
结果为
```
Hello, world!
```
define-handler 是一个宏，它有五个参数
* verb。表示请求该路径时应当使用的 HTTP 方法。常用的GET、POST、PUT 和 DELETE 方法分别以 :get、:post、:put 和 :delete 表示。至于其它的方法，只需要将其转换为对应的 CL 中的 keyword 即可
* path。路由，允许使用占位符，如"/foo/:id"中的 :id，可以方便地将占位符对应的内容传递给同名关键字参数，具体例子见下文
* name。函数名。define-handler 会定义出两个两个函数，name 即为其中一个函数的名字。另一个函数的名字为 verb/name 的形式，专职用于响应 HTTP 请求及处理返回数据
* lambda-list。函数的参数列表，其中的关键字参数可以与路由中的同名占位符一一对应
* body。具体的处理逻辑
具体的使用参见下列的各个例子
### 使用 query string 中的参数

```lisp
(define-handler :get "/" index (name)
  name)
```
使用 curl 进行测试
```
curl 'http://localhost:4242/?name=liutos'
```
返回结果即为liutos

### 使用占位符提取 URL

```lisp
(define-handler :get "/:id" index (&key id)
  id)
```
使用 curl 进行测试
```
curl 'http://localhost:4242/foobar'
```
返回结果为foobar

## start
## stop