**以下代码均基于cef_binary_3.2357.1267版本**
## 对CEF窗口的样式控制有两个切入点                                     
### 第一：在调用CefBrowserHost::CreateBrowser创建浏览器前。
           此时通过修改CefWindowInfo参数可控制窗口样式。
           不过经测试有些样式设置不上。
### 第二：覆盖CefLifeSpanHandler的OnAfterCreated方法。
           此时可通过SetWindowLong对窗口样式进行修改。
           并且可以通过修改GWLP_WNDPROC拦截部分消息。

## 拦截CEF窗口的各类事件                                                     
覆盖CefLifeSpanHandler的OnAfterCreated方法实现消息拦截。   
获取浏览器窗口的方式：
hWnd=browser->GetHost()->GetWindowHandle();
bWnd=GetNextWindow(hWnd, GW_CHILD);           
其中hWnd是浏览器所在的窗口
其中bWnd是真实的浏览器窗口
通过修改GWLP_WNDPROC可实现对外在和真实浏览器消息的拦截。