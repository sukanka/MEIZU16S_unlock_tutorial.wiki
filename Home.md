# 魅族解锁教程

## 一些技巧
很多朋友会遇到这样的问题,手机无法关机,又想要进入 `Recovery` `Fastboot` 或者 9008 模式, 因此这里列上一些技巧. 在无法关机状态下进入

* `Recovery` : 按住电源键和音量上, 重启振动后立即放开电源键, 继续按住音量上
* `Fastboot` : 按住电源键和音量下, 重启振动后立即放开电源键, 继续按住音量下
* 9008 : 连上电脑, 按住电源键和音量上和音量下, 重启振动后立即放开电源键, 继续按住音量上和音量下.
* 在官方 `Recovery` 中按5下音量上, 5下音量下, 会跳出清除数据的选项,这在某些一直重启进入`Recovery` 的时候可能会很有用, 通常这样操作一次之后就能正常启动了.

## 网络文件

建议在解锁前准备好相应机型的救砖包,以免变砖救不回.

现将本篇文章涉及到的网络文件整理如下:

* [**魅族 16s 降级教程**](https://pan.baidu.com/s/1Ar3xfJurnU8oQDfs4kD-KA), **提取码：8ato**
* MEIZU 16S 的 [TWRP](https://pan.baidu.com/s/1As7Qo92pheuwEZTARUMCeQ),  提取码: 2333 
* 16s, 16th, 16th Plus 的百度云[线刷包](https://pan.baidu.com/s/1vaLHIR8GaqaJ1AsqKrTjOQ) 提取码:b5nh. (@最飘得手机)
* 16x 的百度云[线刷包](https://pan.baidu.com/s/1IrEtLLyB-6qlKRw6BEoAmQ), 提取码:uu15 (@Xiaolock)
* 16s, 16s Pro 的天翼云[线刷包](https://cloud.189.cn/t/MvYNVbjyY77f) ,  (访问码:3989)  (@因为我高冷)
## 解锁教程

## 刷入TWRP教程

解锁后就可以刷入 TWRP 了。使用 [@wzsx150](https://weibo.com/u/6033736159) 制作的最新的MEIZU 16S 的 [TWRP](https://pan.baidu.com/s/1As7Qo92pheuwEZTARUMCeQ),  提取码: 2333 ,想要获取最新的 TWRP 可以关注作者的微博.

**注意**：第一次进入TWRP可能会触屏无法使用，请准备OTG鼠标！！！

下面提供**两种刷入 TWRP 的方式**， 

* 一是直接刷入，手机重启进入 `FASTBOOT` 模式， 连上电脑，将`bat files` 下的 `1. Start Here.cmd` 复制到 `platform-tools` 文件夹，双击 `1. Start Here.cmd`, 然后输入


```
fastboot flash recovery $YourPath/YourRecovery.img
```

​		其中 `$YourPath/YourRecovery.img` 表示你下载的 TWRP 文件， 可以直接用鼠标拖进去，不用自己输。

​		然后**手动**进入 `Recovery` 模式, 千万别输代码进入,不然会直接进系统.
## 写在最后

欢迎各位解锁的小伙伴分享你为了上 `Flyme 8` 所做的尝试或是其他在解锁过程中发现的有用的经验, 请提 Issue, 我会总结出来放到结论里面. 也欢迎各位小伙伴分享你自己的解锁文件.

下面是云要饭环节：如果您喜欢我所作的工作, 可以考虑捐赠我, 点击[这里](https://qr.alipay.com/tsx01402sza3o66naw0o9c6)通过支付宝捐赠我，您的任何捐赠都会使我的情况变得更好.

酷安用户[@法师苏沐橙](http://www.coolapk.com/u/2848078 ) 是一位ROMER, 在未来的一段时间,他将会为 16S 和16S Pro 移植和适配一些ROM, 有兴趣的酷友可以关注他。也希望大家多多捐赠他，这是他的[支付宝链接](https://qr.alipay.com/fkx07420hzy1o5wic1ero8b ),大家的支持是他继续做包的动力。