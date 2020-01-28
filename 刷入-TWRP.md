本篇主要分为两部分
* [安装Adb/Fastboot 驱动](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/%E5%88%B7%E5%85%A5-TWRP#%E5%AE%89%E8%A3%85-adbfastboot-%E9%A9%B1%E5%8A%A8)
* [刷入 TWRP](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/%E5%88%B7%E5%85%A5-TWRP#%E5%88%B7%E5%85%A5-twrp)
# 安装 Adb/Fastboot 驱动
使用 `platform-tools.zip` 中的文件更新你的 `adb` 到最新版, 最新版的 `platform-tools` 可以在 [Android Developers](https://developer.android.com/studio/releases/platform-tools) 下载到.
你可以打开 Powershell 输入 `adb version` 查看当前的 `adb` 版本, 

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222300.png)

如果你输入过后报错,说明你没有将 adb 添加到系统环境变量, 按如下步骤将它添加到系统环境变量:

* 将 `platform-tools.zip` 的文件解压到一个你喜欢的文件夹,例如 `C:\Android`
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222408.png)
* 用小娜搜索系统环境变量,进入
  ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222524.png)
* 选择环境变量
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222551.png)
* 选择**系统变量**的 `Path` 选择编辑
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222612.png)
* 选择**新建**, 输入你的存放 adb 文件的文件夹, 比如我的 `C:\Android` ,一路点击确定,直到退出.
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222638.png)
* 重启电脑,使新的环境变量生效,再次尝试 ` adb version` 命令. 
* 驱动装好了以后只要你不删除它，也不需要重装，可以开始后面的步骤。
# 刷入 TWRP
你可以在本教程的[首页](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B)获取到由 [@wzsx150](https://weibo.com/u/6033736159)或者[@XiNGRZ](https://weibo.com/p/1005051260797924)编译的TWRP. 然后就可以刷入 TWRP 了。
手机重启进入 `FASTBOOT` 模式， 连上电脑，然后输入
```
fastboot flash recovery $YourPath/YourRecovery.img
```
​其中 `$YourPath/YourRecovery.img` 表示你下载的 TWRP 文件， 可以直接用鼠标拖进去，不用自己输入。
​然后**手动**进入 `Recovery` 模式, 千万别输代码进入,不然会直接进系统.

进入TWRP 之后可以刷你需要的包和模块, 推荐刷入最新的[Magisk](https://github.com/topjohnwu/Magisk/releases/latest) 来防止恢复官方Recovery 和获取Root 权限.