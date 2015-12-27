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

### 指定返回类型
在 define-handler 定义的函数体中，可以使用特殊的 declare 语法指定作为响应的数据的类型。比如下列两个路径的返回数据，在浏览器中查看时会有些微的视觉上的不同

```lisp
(define-handler :get "/plain" index-plain ()
  (declare (format plain))
  "<h1>Hello, world!</h1>")
```

```lisp
(define-handler :get "/html" index-html ()
  (declare (format html))
  "<h1>Hello, world!</h1>")
```
显然，以浏览器打开http://localhost:4242/plain，看到的是原原本本的返回值。而打开http://localhost:4242/html时，返回的内容被浏览器解读为 HTML 代码进行了渲染，看到的是一级标题形式的文字。

## md5
md5 用于从一串字符中按照 MD5 算法计算出一个32位长的、由16进制字符组成的摘要信息。默认情况下输出的16进制字符为小写形式，可通过关键字参数 upper-case-p 来要求其返回大写形式的结果，示例如下

```lisp
(md5 (format nil "Hello, world!~%"))
```

上述代码的返回结果与下列命令行语句的结果一致

```sh
echo 'Hello, world!' | md5sum
```

## render
define-handler 中特殊的 declare 语法，最终是依赖于 render 函数进行实现的。render 函数将传入的参数以指定的格式进行转换并输出，它接受的关键字参数如下：
* file。传入的是一个文件的路径，该路径对应的文件的内容会尽数返回给发起请求的 HTTP 客户端
* html。对应的参数为字符串，返回的头部中 Content-Type 将为 text/html
* json。对应的参数为任意的 CL 中的值，将会调用第三方库 cl-json 将参数转换为对应的 JSON 文本，返回给 HTTP 客户端。返回的头部中 Content-Type 将为 application/json
* nothing。返回长度为0的成功应答
* plain。对应的参数为字符串，返回的头部中 Content-Type 将为 text/plain

render 函数的各个关键字参数是互斥的，即每次调用只能使用其中的一个关键字参数，否则会抛出错误

## start
## stop

## ver=,ver<,ver>,ver<=,ver>=,ver/=
ver= 用于判断两个版本号字符串是否相等，其余函数分别用于判断第一个版本号与第二个版本号是否满足小于、大于、小于或等于、大于或等于，以及不等关系。这些函数所能够处理的，是由以点号分隔的10进制数字组成的版本号字符串，示例如下

```lisp
(ver= "1.1" "1.1.1") ; 返回nil
(ver< "1.1" "1.1.1") ; 返回t
```

## with-http-body
with-http-body 是一个为了方便处理存放在 HTTP 体中的数据而提供的宏，可以在 define-handler 的参数列表不足以对付的情况下，直接操作 HTTP 体中的数据，如按照 query string 进行解析等，一个例子如下：

```lisp
(define-handler :put "/" handle-put ()
  (declare (format plain))
  (with-http-body ((foo bar) :parser :qs)
    (format nil "foo: ~A, bar: ~A" foo bar)))
```
使用 curl 请求如下
```
curl -X PUT 'http://localhost:4242/' --data 'foo=123&bar=456'
```
最终的返回结果为
```
foo: 123, bar: 456
```