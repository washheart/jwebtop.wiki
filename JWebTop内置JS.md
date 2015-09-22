JWebTop通过内置的JWebTop对象，提供一组JS属性、方法和事件，以方便使用。
=== 内置属性 ===
handler：当前浏览器窗口的句柄。
=== 内置函数 ===
所有函数的handler均为可选参数，若未指定，都是操作当前浏览器。
==== 获取/设置某窗口的大小/位置等 ====
<table>
<tr><td>move(x, y, handler)</td><td>移动窗口</td></tr>
<tr><td>getPos(handler)</td><td>获得窗口位置，返回值为一object，格式如下{x:13,y:54}</td></tr>
<tr><td>setSize(x, y, handler)</td><td>设置窗口大小</td></tr>
<tr><td>getSize(handler)</td><td>获得窗口大小，返回值为一object，格式如下{width:130,height:54}</td></tr>
<tr><td>getScreenSize()</td><td>获取屏幕大小，返回值为一object，格式如下{width:130,height:54}</td></tr>
<tr><td>setBound(x, y,w ,h, handler)</td><td>同时设置窗口的坐标和大小</td></tr>
<tr><td>getBound(handler)</td><td>获取窗口的位置和大小，返回值为一object，格式如下{x:100,y:100,width:130,height:54}</td></tr>
</table>
==== 获取/设置窗口的标题/样式/状态等 ====
<table>
<tr><td>setTitle(title, handler)</td><td>设置窗口名称</td></tr>
<tr><td>getTitle(handler)</td><td>获取窗口名称，返回值为一字符串</td></tr>
<tr><td>setWindowStyle(exStyle,[handler])</td><td>高级函数，设置窗口额外属性，诸如置顶之类。</td></tr>
<tr><td>bringToTop(handler)</td><td>窗口移到最顶层</td></tr>
<tr><td>focus(handler)</td><td>使窗口获得焦点</td></tr>
<tr><td>hide(handler)</td><td>隐藏窗口</td></tr>
<tr><td>max(handler)</td><td>最大化窗口</td></tr>
<tr><td>mini(hander)</td><td>最小化窗口</td></tr>
<tr><td>restore(handler)</td><td>还原窗口，对应于hide函数</td></tr>
<tr><td>restore(handler)</td><td>窗口置顶，此函数跟bringToTop的区别在于此函数会使窗口永远置顶，除非有另外一个窗口调用了置顶函数</td></tr> 
</table>
==== 浏览器交互 ====
<table>
<tr><td>loadUrl(url, handler)</td><td>加载网页，url为网页路径</td></tr>
<tr><td>reload(handler)</td><td>重新加载当前页面</td></tr>
<tr><td>reloadIgnoreCache(handler)</td><td>重新加载当前页面并忽略缓存</td></tr>
<tr><td>close(handler)</td><td>关闭窗口</td></tr>
<tr><td>showDev(handler)</td><td>打开开发者工具(需要有devtools_resources.pak资源文件)</td></tr>
<tr><td>enableDrag(true|false)</td><td>允许窗口可以用鼠标拖动网页方式移动</td></tr>
<tr><td>startDrag()</td><td>开始鼠标拖到</td></tr>
<tr><td>stopDrag()</td><td>停止鼠标拖到</td></tr>

<tr><td>runApp(appName,handler)</td><td>通过app配置打开一个新的浏览器窗口，appName为.app文件路径。</td></tr>
<tr><td>runAppMore(app,parentWin,url,name,icon,x,y,w,h,handler)</td><td>通过app配置打开一个新的浏览器窗口。appName为.app文件路径；url为要打开的地址，可以为null；name为打开后窗口的标题，可以为null；icon为打开后窗口的图标
，可以为null；x、y、w、h为打开后窗口的坐标，为-1时跳过。</td></tr>
</table>

==== 多进程交互 ====
集成到其他程序时，通过下表方法与其他程序交互。不同的程序的集成方法不同，但类似，参见【[[Java多进程集成]]的JWebtopJSONDispater】。
<table>
<tr><td>invokeRemote_Wait(jsonstring,handler)</td><td></td></tr>
<tr><td>invokeRemote_NoWait(jsonstring,handler)</td><td>从JS调用远程进程代码</td></tr>
</table>
=== 内置事件 ===
<table>
<tr><td>JWebTopReady</td><td>发送页面准备好事件：new CustomEvent('JWebTopReady')。</td></tr>
<tr><td>JWebTopResize</td><td>发送窗口大小改变事件:new CustomEvent('JWebTopResize',{detail:{w:宽度数值,h:高度数值}})</td></tr>
<tr><td>JWebTopMove</td><td>发送窗口位置改变事件:new CustomEvent('JWebTopMove',{detail:{x:X坐标值,y:Y坐标值}})</td></tr>
<tr><td>JWebTopWindowActive</td><td>发送窗口被激活事件:new CustomEvent('JWebTopWindowActive',{detail:{handler:被激活的窗口的句柄}})</td></tr>
<tr><td>sendAppActive</td><td>发送应用（一个应用可能有多个窗口）被激活事件:new CustomEvent('JWebTopAppActive',{detail:{handler:触发此消息的窗口的句柄}})</td></tr>
</table>
=== 使用举例 ===
==== 拖动无边框窗口 ====
<script type="text/javascript">
 addEventListener("JWebTopReady",function(){// 等待JWebTop初始化后执行一些设置操作	
  JWebTop.enableDrag(true);// 设置窗口可以通过页面来拖动
  // 在titleBar上添加支持拖动的功能
  var titleBar=document.getElementById('titleBar')
  titleBar.onmousedown=function() {
   JWebTop.startDrag();
  };
  titleBar.onmouseup=function() {
   JWebTop.stopDrag();
  }
  // JWebTop.showDev();// 启动后，自动打开开发工具
 });
</script>
