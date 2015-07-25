<pre>
首先从cefbuilds.com下载对应win32版本，比如我下载的是cef_binary_3.2357.1281.gd660177_windows32。
1、下载cmake，网址：http://www.cmake.org/download/。
2、解压cmake并将其加入到path中。
   此步骤也可直接在控制台下处理(当控制台不能关)：set PATH=%cmkedir%;%PATH%
3、在控制台下切到解压后的cef目录(也就是解压后第一个有CMakeLists.txt文件的目录)。
   在控制台此目录下执行命令：cmake %cd%。
4、打开VS2013，编译、运行项目。（默认是debug模式）
5、如果程序需要在xp下运行；请将：常规\平台工具集改为Visual Studio 2013 - Windows XP (v120_xp)。
   同时还需要拷贝system32下的这个三个文件：msvcp120.dll、msvcr120.dll、msvcrt.dll。
</pre>