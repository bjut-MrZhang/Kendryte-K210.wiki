1、	下载并安装VSCode
下载地址：https://code.visualstudio.com/
![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/1.png)

2、	下载cmake
下载地址：https://cmake.org/download/
![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/2.png)
解压重命名为cmake,放到D盘根目录下
![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/3.png)
3、下载K210的toolchain和openocd
下载地址：https://kendryte.com/downloads/
![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/4.png)
下载完成后，解压放到D盘根目录下。
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/5.png)
4、设置环境变量

 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/6.png)

5、下载K210的最新SDK和demo package

下载地址：https://github.com/kendryte/kendryte-standalone-sdk
         
https://github.com/kendryte/kendryte-standalone-demo

![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/7.png)
![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/8.png) 
 
6、创建新目录，取名“LED_TEST”,拷贝K210的SDK到目录下。
![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/10.png)

打开src文件夹，重命名hello_word文件夹为“LED_TEST”
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/11.png)

拷贝K210的demo 例程gpio_led文件夹中的main.c到LED_TEST工程src文件夹内LED_TEST文件夹下，替换原来的main.c。
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/12.png)
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/13.png)

7、	打开VSCode
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/14.png)
添加文件夹到VSCode中，选择刚才建立的LED_TEST,点击“Add”
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/15.png)


成功添加工程后的界面

 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/16.png)

选择工程根目录下的CMakeList.txt文件，添加如下代码。

#set project name

set(PROJ "LED_TEST")

#set toolchain path

set(TOOLCHAIN "D:/kendryte-toolchain/bin")
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/17.png)

注：set(PROJ "LED_TEST")引号内工程名必须与src文件夹内的工程文件夹名称一致，否则会导致找不到文件。

按键盘ctrl+shift+~,下方出现命令终端，
输入命令 mkdir build ，回车，创建build文件夹
cd build 回车，进入build文件夹内。
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/18.png)
输入 cmake .. –G “Unix Makefiles”回车
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/19.png)
此时，在根目录下build文件中，makefile文件已创建。
继续输入命令 mingw32-make,回车
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/20.png)
完成编译。其中LED_TEST.bin为可直接烧写的文件，LED_TEST为debug时加载的文件。
打开K-Flash工具，加载刚才生成的bin文件,点击“Flash”等待完成即可。Enjoy。

 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/21.png)

