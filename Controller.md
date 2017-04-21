# Controller
Controller文件夹下的内容是Controller层。这个Controller完成了三件事：
- 监听外部的Http请求
- 处理请求
- 返回处理结果

## Http请求
Http请求是指从客户端到服务器端的请求消息。包括：消息首行中，对资源的请求方法、资源的标识符及使用的协议。以Paw中的update为例，请求地址为http://localhost:5001/api/Update ，请求方法为POST，这个请求地址将会调用Controller中的对应函数，Body内包含一些json数据，这些数据将会作为调用函数的参数。

## 处理请求
以update为例，请求调用了UpdateController.Post()方法，json数据为[102,"title",1]。json被解析为一个元素为Object的列表(List< Object>，Object是所有类的基类)，从中提取出所需的参数，并且执行对应的sql，就完成了对数据库的处理。

## 返回处理结果
客户端通过发送Http请求类似于调用了函数，通常是需要返回数据的。以update为例，这个操作的返回值为数据库受影响的行数，即返回1表示成功修改了一行数据，返回0则表示没有影响。