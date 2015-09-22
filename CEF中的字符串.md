CEF的VS项目是unicode字符集，所以基于CEF新建项目时也要选择unicode字符集。
### 创建CefString对象
1. CefString str(L"我的JS代码");   // 推荐这种方式
1. CefString str("some js codes");// 一般用于纯英文的，虽然汉字也行<br/>
调用需要传递CefString的对象时最好用CefString(someStr)的方式，显式对字符串进行包装。

### 从CefString转回字符串
1. wstring str=cefString.ToWString(); // Unicode字符集下尽量使用wstring 
1. string str=cefString.ToString();
