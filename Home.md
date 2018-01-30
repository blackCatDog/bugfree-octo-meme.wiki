在AndroidStudio的Android Monitors里面看不到mumu模拟器的话，按如下操作试试：
如下操作是在已经打开了网易mumu的基础上
1. 打开as自带的Terminal   adb   devices  看看能不能看到   如果没有，再进行第二部

2. adb connect 127.0.0.1:7555

3. adb kill-server//没有报错，即成功

4.  adb start-server
   
5.  adb devices 
