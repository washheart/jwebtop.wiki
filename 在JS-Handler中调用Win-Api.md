在[[CEF窗口样式与消息控制]]中介绍了如何进行窗口样式的控制，但是有时我们需要通过JS来控制窗口的样式，但是根据CefSimple实现的例子中，在JS Handler中无法调用任何windows api。<br/>
解决办法如下:
## 禁用沙盒（sandbox）
   有两种禁用方式：<br/>
   第一：直接在代码中settings.no_sandbox = true;<br/>
   第二：修改VS项目属性，从“预处理定义”中删除“CEF_USE_SANDBOX”预定义。

## 通过CEF的消息机制进行回调
   不禁用沙盒，也通过CEF的消息机制，回调到Browser进程，然后调用相应的API。 