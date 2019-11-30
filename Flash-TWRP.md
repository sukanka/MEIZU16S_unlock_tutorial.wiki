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
  ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191130151139.png)
* Click on `Environment Variables`
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191130151255.png)
* Double Click on **PATH** in the **System Variables**
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191130151405.png)
* Click on **Browse** and then choose the directory that contains your adb and fastboot files
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191130151757.png)
* Reboot your computer to activate the new System Variable.
* Retry ` adb version`  in Powershell.

# Flash TWRP
然后就可以刷入 TWRP 了。使用 [@wzsx150](https://weibo.com/u/6033736159) 制作的最新的MEIZU 16S 的 [TWRP](https://pan.baidu.com/s/1As7Qo92pheuwEZTARUMCeQ),  提取码: 2333 ,想要获取最新的 TWRP 可以关注作者的微博.

手机重启进入 `FASTBOOT` 模式， 连上电脑，配置好 platform-tools 驱动, platform-tools 可以从[谷歌开发者](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)下载.然后输入

```
fastboot flash recovery $YourPath/YourRecovery.img
```

​其中 `$YourPath/YourRecovery.img` 表示你下载的 TWRP 文件， 可以直接用鼠标拖进去，不用自己输入。

​然后**手动**进入 `Recovery` 模式, 千万别输代码进入,不然会直接进系统.