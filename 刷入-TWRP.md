解锁后就可以刷入 TWRP 了。使用 [@wzsx150](https://weibo.com/u/6033736159) 制作的最新的MEIZU 16S 的 [TWRP](https://pan.baidu.com/s/1As7Qo92pheuwEZTARUMCeQ),  提取码: 2333 ,想要获取最新的 TWRP 可以关注作者的微博.

手机重启进入 `FASTBOOT` 模式， 连上电脑，配置好 platform-tools 驱动, platform-tools 可以从[谷歌开发者](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)下载.然后输入

```
fastboot flash recovery $YourPath/YourRecovery.img
```

​其中 `$YourPath/YourRecovery.img` 表示你下载的 TWRP 文件， 可以直接用鼠标拖进去，不用自己输入。

​然后**手动**进入 `Recovery` 模式, 千万别输代码进入,不然会直接进系统.