与【[[Java多进程集成]]】的集成方式相同，各个类的命名和方法名类似。<br/>
只是由于csharp可以很方便的调用windows的api，所以getWindowHWND/setSize/getSize等辅助方法未在JWebTopNative接口中提供。<br/>
另外，JWebTopBrowser的使用略有不同。因为csharp中，每个控件都可以获取到句柄，所以不需要setTopWindow方法，使用起来更为简单。