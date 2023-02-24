# 在AndroidStudio的Android Monitors里面看不到mumu模拟器的话，按如下操作试试：
如下操作是在已经打开了网易mumu的基础上
mac adb kill-server && adb devices
1. 打开as自带的Terminal   adb   devices  看看能不能看到   如果没有，再进行第二部

2. adb connect 127.0.0.1:7555

3. adb kill-server//没有报错，即成功

4.  adb start-server
   
5.  adb devices 

# Git使用总结
1.下载代码到本地
1.1指定存储文件路径

1.运行git-bash.exe

2.指定盘符：cd f:work

1.2下载代码

命令：$ git clone <版本库的网址> <本地目录名>

版本库的网址：若有用户名、密码，则：http//:用户名@版本库的网址

本地目录名：若不填写此属性则用远程代码仓库名为目录名称；如果填写则用填写名称为本地目录名称。

 

2.更新远程代码
命令: git pull -u origin master:master。

这里的master是我的分支的名称，在使用的时候要换成你自己分支的名称；也可直接 git pull 更新默认分支

3.提交本地代码
3.1查看本地代码状态

命令：git status

状态：

1.已暂存 （changes to be committed）

所列的内容是在Index中的内容，commit之后进入Git Directory

 

new file //表示新建文件

modified //表示修改文件

deleted //表示删除文件

 

2.已修改 （changed but not updated）

  所列的内容是在Working Directory中的内容，add之后将进入Index。

 

modified //表示修改文件

deleted //表示删除文件

 3.未跟踪 （untracked files）

所列的内容是尚未被Git跟踪的内容，add之后进入Index

 

3.2将文件添加至Index暂存

git add命令主要用于把我们要提交的文件的信息添加到索引库中。当我们使用git commit时，git将依据索引库中的内容来进行文件的提交。

git add . ：他会监控工作区的状态树，使用它会把工作时的所有变化提交到暂存区，包 括文件内容修改(modified)以及新文件(new)，但不包括被删除的文件。

git add -u ：他仅监控已经被add的文件（即tracked file），他会将被修改的文件提交到暂 存区。add -u 不会提交新文件（untracked file）。（git add --update的缩写）

git add -A ：是上面两个功能的合集（git add --all的缩写）

3.3提交已暂存的文件

1. git commit -m "备注说明"

这个命令表示添加备注

2. git push -u origin master:master 

提交到Git仓库。这里master为我自己的分支的名称，实际应用中，你要改成自己的分支的名称

git reset --hard FETCH_HEAD   解决冲突
1.将本地的冲突文件冲掉，不仅需要reset到MERGE-HEAD或者HEAD,还需要--hard。没有后面的hard，不会冲掉本地工作区。只会冲掉stage区。

git fetch --all
git reset --hard origin/master
git pull
本地文件删掉   从服务器拉取文件
Git 强制推送方法（一般不建议使用）
git push -u origin master -f

dlib android项目的编译
ndk r14b 下载dlib android库  下载opencv opencv-3.2.0-android-sdk  native文件放入thirdparty
执行 ndk-build -j 2 编译成功

keyhash   获取
keytool -exportcert -alias solitaire -keystore /Users/apple/unityProject/solitaire_collection/unity/user.keystore  | openssl sha1 -binary | openssl base64

# 屏幕尺寸：

1	1920x1080 (16：9)	28.9	↓

2	1280x720 (16:9)	22.5	↓

3	1080x1821 (3:5)	3.9	↓

4	960x540 (16:9)	3.3	↓

5	854x480 (16:9)	2.8	↓

6	720x1208 (9:16)	2.6	↓

7	1184x720 (5:3)	2.4	↓

8	1776x1080 (5:3)	2.1	↑

9	2560x1440 (16:9)	2	↑

10	2016x1080 (17:9)	1.9	↑

11	1794x1080 (5:3)	1.8	↑

12	2040x1080 (17:9)	1.3	↑

13	2160x1080 (18:9)	1.3	↑

# 如果要获取从1970年1月1日至当前时间所经过的毫秒数
在.Net下DateTime.Ticks获得的是个long型的时间整数，具体表示是至0001 年 1 月 1 日午夜 12:00:00 以来所经过时间以100纳秒的数字。转换为秒为Ticks/10000000，转换为毫秒Ticks/10000。

`
//获取当前Ticks
long currentTicks=DateTime.Now.Ticks;
DateTime dtFrom = new DateTime(1970, 1, 1, 0, 0, 0, 0);
long currentMillis = (currentTicks - dtFrom.Ticks) / 10000;
`

1秒 = 1000毫秒

1毫秒 = 1000微妙

1微秒 = 1000纳秒

List 转换为 String数组
List<String> list = new ArrayList<String>();    
list.add("a");    
list.add("b");    
String[] arr = list.toArray(new String[list.size()]);    
String 数组转换为 List
String[] arr = new String[] {"c", "d"};  
List<String> list = Arrays.asList(arr);  //此集合无法操作添加元素
List<String> list1 = new ArrayList<String>(list); //此集合可操作元素
Scene scene = SceneManager.GetActiveScene ();
当前场景: scene.name
这里做一下简单的翻译和解释：

Time.timeScale会影响Unity3d和时间有关的东西，比如FixUpdate。
当Time.timeScale = 0时，FixUpdate不执行，Update和LateUpdate会执行，但是Time.deltaTime是0；

如果你在Coroutine里使用到了yield return new WaitForSeconds方法，当Time.scaleTime为0的时候，很遗憾，Coroutine的时间不会累加，因为WaitForSeconds是和timeScale挂钩的。

所以当我们需要使用真实时间的时候，我们可以这样：

    public class WaitForSecondsRealtime : CustomYieldInstruction
    {
        private float waitTime;

        public override bool keepWaiting
        {
            get
            {
                return Time.realtimeSinceStartup < waitTime;
            }
        }

        public WaitForSecondsRealtime(float time)
        {
            waitTime = Time.realtimeSinceStartup + time;
        }
    }
这边继承了CustomYieldInstruction这个类来实现自定义Coroutine

然后在我们的代码出进行更换：

//yield return new WaitForSeconds(5f);
yield return new WaitForSecondsRealtime(5f);
当然我们这帮码农的时间很宝贵要用来打打Dota和LOL，所以我们可能只有几个地方要换一下或者我们压根不想写这个自定义Coroutine，那我们可以在你的Coroutine代码里这样写：

float endPauseTime = Time.realtimeSinceStartup + waitTime;
yield return new WaitWhile(() => Time.realtimeSinceStartup < endPauseTime);

Time.unscaledDeltaTime

android studio   export https_proxy=127.0.0.1:1087

搭建vps：bash <(curl -s -L https://git.io/v2ray.sh)

编译调试ios设备  浏览器
https://blog.csdn.net/Mcky_Love/article/details/80847520
https://www.jianshu.com/p/e4e3dedfe36b

c#删除对象中重复元素
https://codedefault.com/s/linq-remove-duplicates-in-the-list-in-csharp-application