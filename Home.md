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
* path
* name
* lambda-list
* body

## start
## stop