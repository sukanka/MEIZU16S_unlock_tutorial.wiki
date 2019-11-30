You can follow [@wzsx150](https://weibo.com/u/6033736159) at sina blog to obtain the latest TWRP.

This page mainly contains two parts:
* [install Adb/Fastboot drivers]()
* [Flash TWRP]()
***
# Install Adb/Fastboot Drivers

Download the latest `platform-tools.zip` at [Android Developers](https://developer.android.com/studio/releases/platform-tools). You can open Powershell(or CMD) and input `adb version` to check the current adb version.
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222300.png)

If error occurs, which means you did not add the path to your SYSTEM PATH correctly, use the steps below to add it to your SYSTEM PATH.
* unzip the `platform-tools.zip` to somewhere you like, say `C:\Android`
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222408.png)
* Search **PATH** in Cortana, and press Enter.
  ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222524.png)
* 选择环境变量
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222551.png)
* 选择**系统变量**的 `Path` 选择编辑
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222612.png)
* 选择**新建**, 输入你的存放 adb 文件的文件夹, 比如我的 `C:\Android` ,一路点击确定,直到退出.
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222638.png)
* 再次尝试 ` adb version` 命令. 
* 驱动装好了以后只要你不删除它，也不需要重装，可以开始后面的步骤。
# 刷入 TWRP
然后就可以刷入 TWRP 了。使用 [@wzsx150](https://weibo.com/u/6033736159) 制作的最新的MEIZU 16S 的 [TWRP](https://pan.baidu.com/s/1As7Qo92pheuwEZTARUMCeQ),  提取码: 2333 ,想要获取最新的 TWRP 可以关注作者的微博.

手机重启进入 `FASTBOOT` 模式， 连上电脑，配置好 platform-tools 驱动, platform-tools 可以从[谷歌开发者](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)下载.然后输入

```
fastboot flash recovery $YourPath/YourRecovery.img
```

​其中 `$YourPath/YourRecovery.img` 表示你下载的 TWRP 文件， 可以直接用鼠标拖进去，不用自己输入。

​然后**手动**进入 `Recovery` 模式, 千万别输代码进入,不然会直接进系统.