### 使用CefParseJSON解析
CefParseJSON是CEF新引入的类，需要在较高版本中才可以使用。      
使用示例：     
<pre>
#include "include/cef_parser.h" // 包含CefParseJSON方法的头文件

cef_json_parser_options_t options = cef_json_parser_options_t();// 解析时的配置
CefRefPtr<CefValue> v= CefParseJSON(jsonstr, options);          // 进行解析
if (v == NULL){
   callback->Failure(1, CefString(L"错误的JSON格式"));
   return false;
}

CefRefPtr<CefDictionaryValue> value = v->GetDictionary();// 按JSON字典来获取
wstring methodName = value->GetString("m").ToWString();  // 取出某字符串，注意这里是wstring
CefRefPtr<CefValue> b = value->GetValue("b");
if(b=NULL) return; // 可以进行空指针判断
int b_=b->GetInt();// 取出一个整数，注意如果json中b不是数字类型，这里【不会报错】，返回0
</pre>



### 使用jsoncpp解析
需要引入JSONCPP的lib。
<pre>
#include "json/json.h" // 包含jsoncpp方法的头文件     

stringstream jsons;     
jsons &lt;&lt; wch2chr(jsonstr.ToWString().c_str());// 将jsonstr转换为字符串流，注意此处进行wchar到char的转换     
Json::Reader reader;     
Json::Value value;     
if (!reader.parse(jsons, value))return false; // 使用jsoncpp进行解析     
string methodName = value["m"].asString();    // 取出某字符串，注意这里是string     
Json::Value b = value["b"];     
if(b=NULL) return; // 可以进行空指针判断     
// 可以先判断是否是某个类型，然后再按某个类型来取，否则会导致【程序崩溃】     
int b_=b.asInt();// 取出一个整数，注意如果json中b不是数字类型，这里会导致【程序崩溃】     
</pre>

### 取舍
如果是较高版本建议用CefParseJSON，容错性强。