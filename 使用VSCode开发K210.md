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
 
6、打开 VSCode 。
![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/10.png)

添加 kendryte-standalone-sdk-develop 文件夹到 VSCode 中,点击“Add” 
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/11.png)

成功添加工程后的界面
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/12.png)
按键盘 ctrl+shift+~,下方出现命令终端， 使用 cd 命令进入 /src/hello_world 文件夹内 
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/13.png)
输入命令 mkdir build ，回车，创建 build 文件夹 
![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/14.png)
cd build 回车，进入 build 文件夹内
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/15.png)
输入 cmake ../../../ -G “Unix Makefiles” 回车 
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/16.png)
此时，在 build 目录，makefile 文件已创建。 
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/17.png)
继续输入命令 make,回车 
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/18.png)
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/19.png)
完成编译。其中 hello_world.bin 为可直接烧写的文件。 
打开 K-Flash 工具，加载刚才生成的 bin 文件,点击“Flash”等待完成即可。 
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/20.png)
下载完成后，自动弹出的命令行窗口会直接打印“hello_wolrd”。 
 ![](https://github.com/bjut-MrZhang/Kendryte-K210/blob/master/wiki%20sources/pic/21.png)