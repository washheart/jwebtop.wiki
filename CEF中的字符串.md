CEF的VS项目是unicode字符集，所以基于CEF新建项目时也要选择unicode字符集。
### 创建CefString对象
1. CefString str(L"我的JS代码");   // 推荐这种方式
1. CefString str("some js codes");// 一般用于纯英文的，虽然汉字也行<br/>
调用需要传递CefString的对象时最好用CefString(someStr)的方式，显式对字符串进行包装。

### 从CefString转回字符串
1. wstring str=cefString.ToWString(); // Unicode字符集下尽量使用wstring 
1. string str=cefString.ToString();

### utf8字符串中的string和wstring
将wstring转换为string(转换后是UTF-8）
<pre>
string w2s(const wstring &ws){
   std::wstring_convert<std::codecvt_utf8_utf16<char16_t>, char16_t> cvt;
   std::u16string u16_cvt_str(ws.begin(),ws.end());
   std::string u8_cvt_str = cvt.to_bytes(u16_cvt_str);
   return u8_cvt_str;
}
</pre>
将string转换为wstring(转换后是UTF-8）
<pre>
wstring s2w(const string &s){
   std::wstring_convert<std::codecvt_utf8_utf16<char16_t>, char16_t> cvt;
   std::u16string u16_cvt_str=cvt.from_bytes(s);
   return wstring(u16_cvt_str.begin(), u16_cvt_str.end());
}
</pre>

### GBK字符串中的string和wstring
将wstring转换为string(转换后是GBK）
<pre>
string w2s_gbk(const wstring &ws){// 替换CP_ACP为其他参数(如CP_UTF8)可以转码为其他字符集
   const wchar_t * wp = ws.c_str();
   size_t wlen = wcslen(wp);
   size_t len = WideCharToMultiByte(CP_ACP, 0, wp, wlen, NULL, 0, NULL, NULL);
   char *m_char = new char[len + 1];
   memset(m_char, 0, len + 1);// 初始化一个内存块（此处设置字符串内字符为0）
   WideCharToMultiByte(CP_ACP, 0, wp, wlen, m_char, len, NULL, NULL);
   string rtn(m_char);
   delete[] m_char;// 删除新申请的空间（wp指向的内存空间与ws相同，无需删除）
   return rtn;
}
</pre>
将string转换为wstring(转换后是GBK）
<pre>
wstring s2w_gbk(const string &s){// 替换CP_ACP为其他参数(如CP_UTF8)可以转码为其他字符集
   const char* tmp = s.c_str();
   size_t len = strlen(tmp);
   size_t wlen = MultiByteToWideChar(CP_ACP, 0, (const char*)tmp, int(len), NULL, 0);
   wchar_t*  buffer = new wchar_t[wlen];
   memset(buffer, 0, wlen + 1);// 初始化一个内存块（此处设置字符串内字符为0）
   MultiByteToWideChar(CP_ACP, 0, (const char*)tmp, int(len), buffer, int(wlen));
   wstring ws(buffer);
   delete[] buffer;
   return buffer;
}
</pre>