如果你使用 **16T, 16xs,  Note9, X8, Note6 等公模机(ODM)**, 可以使用 [FRP 方法](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/FRP-%E6%96%B9%E6%B3%95)解锁，该方法是完全免费的。

目前解锁有两种方法,一种是基于9008模式的老方法,解锁原因为 `Factory()`, 另一种是基于Fastboot 解锁的新方法,解锁原因为 `Fastboot`. 建议使用新方法, 16S使用新方法可以升级到 Flyme 8, 其他机型也可以. 下面提供直达链接
- [新方法(Fastboot)](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/%E8%A7%A3%E9%94%81#%E6%96%B0%E6%96%B9%E6%B3%95fastboot)
- [老方法(9008)](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/%E8%A7%A3%E9%94%81BL#%E8%80%81%E6%96%B9%E6%B3%959008)
- [回锁方法](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/%E8%A7%A3%E9%94%81BL#%E5%9B%9E%E9%94%81%E6%96%B9%E6%B3%95)

**建议解锁之后使用 `fastboot -w` 来清除数据，或者重启进入官方Recovery(可能要等比较久), 在 Recovery 按5次音量上,5次音量下,彻底清除一次数据.** 不然可能会出现各种各样的问题,比如不能开机、在Recovey 不能触屏。

**如果你没有解锁文件,建议使用根据[备份与恢复分区教程](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/%E5%A4%87%E4%BB%BD%E4%B8%8E%E6%81%A2%E5%A4%8D%E5%88%86%E5%8C%BA%E6%95%99%E7%A8%8B)备份 `private`分区,该分区记录了解锁信息和SN`. 之后你可以通过恢复该分区来再次解锁.**

***

# 新政策的方法
方法与 Fastboot 方法一致,只是变成了登陆账号解锁。价格38.99起步( Mastercard, visa)。也可以直接下载软件，然后扫码(中国代理)。地址:[https://remoteunlockservice.com/payment.php](https://remoteunlockservice.com/payment.php)

**建议解锁之后备份`private` 分区! 对再次解锁有帮助.**
# 新方法(Fastboot)

本教程理论上适用于所有魅族高通处理器机型. 本教程解锁方式为Fastboot 解锁, 和某160的解锁应该是一样的. 
1. 下载 [github 仓库文件](https://github.com/sukanka/MEIZU16S_unlock_tutorial/archive/fastboot.zip) 解压到一个你喜欢的地方.双击 `meizublunlock.exe`

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191128202958.jpg)

2. 重启手机进入`Fastboot`,连接电脑,确保检测到了设备, 如果没有检测到设备,请自行安装驱动,包括但不限于XX精灵(此处应有广告费).

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191128203055.jpg)

3. 点击 `Create request` 按钮, 在软件的目录下会生成一个名为 `xxxxxxxxx_req.dat` 的文件,

   将它发送到 [fastrpl@yahoo.com](mailto:fastrpl@yahoo.com), 邮件标题以 **DONATE** 开头, 正文附带上你捐赠的截图和交易号(100元或14.5美元), 等待回信,有时候回信在垃圾箱. 支付宝二维码 支付宝remotka(*ZAR NAIBOV), PAYPAL链接, **捐赠时建议把你的邮箱作为附加信息留下**. 大概3小时左右可以收到回复.

   ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191128203131.jpg)


4. 收到回信之后,会有一个`xxx_res.dat` 文件,将它放到哪个软件的根目录,打开软件,选择 `Unlock BL` 选择你收到的 `xxx_res.dat` 文件.

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191128203206.jpg)
完成之后进入 Fastboot 模式,如果显示 unlocked 就表示成功解锁了. 如果显示 locked 表示未解锁.

5. 最后放两张图

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191128203243.jpg)

开机的Magisk 和型号图

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191128202330.jpg)

# 老方法(9008)

本方法基于 @WHALE52 转载的[解锁教程](https://www.coolapk.com/feed/14942258?shareKey=ZGNhNThhZTM5Mzk2NWRkMzYyMDA~&shareUid=453578&shareFrom=com.coolapk.market_9.6.3)修改而来。
下面是具体步骤，如果你已有文件，可以跳过某些步骤。
***
0. 安装 [Qualcomm USB driver](https://github.com/RicardoMullion/Qualcomm_USB_Driver/blob/10037.3/QUD.WIN.1.1_Installer_10037.3_Setup.exe).
1. 下载[master分支](https://github.com/sukanka/MEIZU16S_unlock_tutorial/archive/master.zip) 并解压到一个你喜欢的地方。
2. 下载你的机型的线刷包，解压，将`prog_firehose_ddr.elf` 放入解锁工具所在的文件夹 `MZLOCK`，手机进入 9008 模式，连上电脑，
3. 点击 `generate-port_trace.bat`来生成 `port_trace.txt`，将 `port_trace.txt` 发送到[fastrpl@yahoo.com](mailto:fastrpl@yahoo.com), 邮件标题以 **DONATE** 开头, 正文附带上你捐赠的截图和交易号(至少100元+), 等待回信,有时候回信在垃圾箱. 捐赠链接: 支付宝remotka(*ZAR NAIBOV), PAYPAL, 大概3小时左右可以收到回复, **捐赠时把你的邮箱留下作为附加信息**.
4. 收到回复的解锁文件 `bl.bin`和 `flash.bin` 后，将它们放在解锁工具的文件夹`MZLOCK`下面。
5. 双击 `unlock.bat`， 根据提示解锁。

# 回锁方法
首先确保你已经安装了 Fastboot 驱动，可参考 [安装 Adb/Fastboot 驱动](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/%E5%88%B7%E5%85%A5-TWRP#%E5%AE%89%E8%A3%85-adbfastboot-%E9%A9%B1%E5%8A%A8)
然后将手机重启到 Fastboot 模式,连上电脑, 电脑打开命令行输入 
```
fastboot oem lock
```
即可回锁, **回锁之后建议在 Recovery 彻底清除一次数据!**

