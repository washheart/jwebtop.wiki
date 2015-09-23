在[[CEF窗口样式与消息控制]]中介绍了如何进行窗口样式的控制，但是有时我们需要通过JS来控制窗口的样式，但是根据CefSimple实现的例子中，在JS Handler中无法调用任何windows api。<br/>
解决办法有两种：一是禁用沙盒，二是通过CEF的消息机制进行回调。
## 禁用沙盒（sandbox）
   有两种禁用方式：<br/>
   第一：直接在代码中settings.no_sandbox = true;<br/>
   第二：修改VS项目属性，从“预处理定义”中删除“CEF_USE_SANDBOX”预定义。

## 通过CEF的消息机制进行回调
   不禁用沙盒，也通过CEF的消息机制，回调到Browser进程，然后调用相应的API。 下面举个例子：
### 页面端
   // 定义一个函数用来执行windows api。window.cefQuery为cef内置函数
   var exeWinApi=function(ajson){ window.cefQuery({ request:JSON.stringify(ajson) })
   exeWinApi({method:"setSize",w:100,h:200});// 按约定执行函数
### cef端
  cef端需要接收消息并处理，然后解析并处理。<br/>
  一般是在CefClient的OnProcessMessageReceived中完成消息处理。不过要使用上面的例子还需要在CefClient实现类中添加CefMessageRouterBrowserSide，并注册消息处理Handle。（具体实现参见JWebTopClient.cc类中对message_router_的引用）
  
   