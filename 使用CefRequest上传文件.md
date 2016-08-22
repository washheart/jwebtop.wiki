<pre>			
// 将数据上传到服务器

CefRefPtr<CefRequest> request = CefRequest::Create();

wstring some_url = L"http://127.0.0.1:8080/test/upload/receiveUpload.jsp";// FIXME：从参数中取

if (json != NULL&&json->HasKey("url")){

	some_url = json->GetValue("url")->GetString().ToWString();

}

request->SetURL(some_url);

// Set the request method. Supported methods include GET, POST, HEAD, DELETE and PUT.

request->SetMethod("POST");

CefRefPtr<CefPostData> postData = CefPostData::Create();

CefRequest::HeaderMap headerMap;

if (json != NULL&&json->HasKey("headers")){// 从一个JSON参数中取出其他需要传递的参数

	CefRefPtr<CefDictionaryValue> headers = json->GetDictionary("headers");

	std::vector<CefString> keys;

	headers->GetKeys(keys);

	vector<CefString>::iterator it = keys.begin();

	while (it != keys.end()){

		CefString key = (*it);

		headerMap.insert(std::make_pair(key, headers->GetValue(key)->GetString()));

		it++;

	}

}			

// 将文件列表返回到前端			

std::string boundaryId =jw::GenerateGuidA();

std::string bound = "multipart/form-data;boundary="; bound += boundaryId;

headerMap.insert(std::make_pair("Content-Type", bound));

// 读取文件并上传

std::stringstream upload_data_s;

if (json != NULL&&json->HasKey("params")){// 将所有附加参数写入到form中

	CefRefPtr<CefDictionaryValue> params = json->GetDictionary("params");

	std::vector<CefString> keys;

	params->GetKeys(keys);

	vector<CefString>::iterator it = keys.begin();

	while (it != keys.end()){

		CefString key = (*it);

		upload_data_s << "--" << boundaryId

			<< "\r\n"

			<< "Content-Disposition: form-data; name=\""<<key.ToString().c_str()<<"\""

			<< "\r\n"

			<< "\r\n"

			<< params->GetValue(key)->GetString().ToString().c_str()

			<< "\r\n";

		it++;

	}

}



CefString file = wstring(szFile);// szFile为待上传的文件

try{

	string fn = file.ToString();

	std::ifstream in(file.ToWString(), std::ios::binary/*需要指定为二进制模式打开*/);

	upload_data_s

		<< "--" << boundaryId

		<< "\r\n"

		<< "Content-Disposition: form-data; name=\"up"<<count<<"\"; filename=\"" << fn.c_str() << "\""

		//<< "Content-Disposition: form-data; name=\"upfile\"; filename=\"f" << count << "\""

		<< "\r\n"

		<< "Content-Type: " << jw::jb::GetMimeType(fn)

		<< "\r\n"

		<< "\r\n";

	if (in.is_open()){

		writeLog("读取文件成功\r\n");

		while (!in.eof()){

			string line;

			std::getline(in, line, '\n');

			upload_data_s << line<<"\n";

		}

	}

	upload_data_s << "\r\n";

	in.clear();

	in.close();

} catch (...){

	writeLog("读取文件失败\r\n");

}

retval->SetString(count, file);




// 上传数据的结尾标志

upload_data_s << "\r\n" << "\r\n" << "--" << boundaryId << "--" << "\r\n";

const std::string upload_data = upload_data_s.str();

CefRefPtr<CefPostDataElement> element = CefPostDataElement::Create();

element->SetToBytes(upload_data.size(), upload_data.c_str());// 最大缺点是文件太大后，传递不过去

stringstream sizeSS; sizeSS << upload_data.size();

headerMap.insert(std::make_pair("Content-Length", sizeSS.str()));// Content-Length可以不指定

postData->AddElement(element);



request->SetHeaderMap(headerMap);

request->SetPostData(postData);// 发送请求到服务端

CefRefPtr<CefBrowser> browser = getBrowser();// 得到当前浏览器

CefRefPtr<CefURLRequest> mUrlRequest = CefURLRequest::Create(request, new RequestClient(), browser->GetHost()->GetRequestContext());
</pre>