注意:本方法适用于 **16T, 16xs, 16X, Note9, X8, Note6 等公模机(ODM)**,本方法是完全免费的, 思路来源于 [@HenGe_](https://weibo.com/lbule)。

 16S, 16S Pro, 16th, 16th Plus 暂时无法使用本方法, 解锁方法请参见[解锁 BL](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/%E8%A7%A3%E9%94%81BL), **注意: 这可能会导致一定的费用!**


如果你设置里有 OEM 解锁, 直接打开就好. 然后直接使用解锁命令解锁即可.
## 主要思路
针对隐藏OEM 解锁的部分机型, 导出 frp 分区， 修改`07fff00f` 地址的值为1 (07fff0 最后一列)
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191226154351.png)

然后刷回修改的 frp 分区。再用 fastboot 命令解锁.
## 详细操作
导出和刷回frp 现有基于命令行的和基于9008的方法。

### 9008 方法
利用 QFIL 导出 frp 分区，用 Hex 编辑器修改地址或者直接使用 [@XiNGRZ](https://weibo.com/xingrz) 制作的[网页修改器](https://frp.xingrz.me/)
再利用 QFIL 恢复改好的 frp 分区。
* 首先根据 [线刷教程](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/%E7%BA%BF%E5%88%B7%E6%95%99%E7%A8%8B#%E5%88%B7%E6%9C%BA%E6%95%99%E7%A8%8B) 安装好QPST, 同时你需要一个线刷包(其实是需要 Programmer, 可以在[中文教程](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B)找到). 根据线刷教程把线刷包配置好(建议除了最后的刷机不做,其他步骤都做).
1. 进入**Tools> partion manager**就可以开始管理分区了

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191226141905.png)

2. 然后找到 `frp`右键,选择第一个
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191226142041.png)

3. 再选择  `Read Data`

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191226142159.png)

在 `C:\Users\$Username\AppData\Roaming\Qualcomm\QFIL\COMPORT_$NUM` 下找到刚刚备份好的 frp 分区,名字不叫 `frp.bin`,不过无所谓, 可以给它改名.
注意 `$Username`改成你的用户名, `$NUM` 改成你的 9008 端口号码.
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191226142506.png)

5. 再获取到修改好的 `frp.bin` 之后, 将它放到一个你喜欢的文件夹,比如 `C:\`, 
6. 重复步骤 1, 2, 然后这次在步骤3那里选择 `Load Image`, 然后选择修改后的 `frp.bin` 即可刷回.

### 基于命令行的方法
**此方法需要root 权限**
使用终端（手机上的终端模拟器或者电脑上的命令行，如果使用电脑，请先安装好 adb 工具，将手机脸上电脑，打开命令行，然后输入 `adb shell`)
* 输入 `su` 在手机上授予 shell root 权限。
* 输入 `dd if=/dev/block/bootdevice/by-name/frp of=/sdcard/frp.bin` 将 frp 分区导出到手机存储空间根目录，文件名为 `frp.bin`.
* 使用网页修改器修改 `frp.bin`
* 将改好的 `frp.bin` 放回 手机存储空间根目录。
* 使用 `dd if=/sdcard/frp.bin of=/dev/block/bootdevice/by-name/frp` 刷回frp 分区

### 解锁

**解锁会清除手机上所有数据**
关于解锁命令: @[XiNGRZ](https://m.weibo.cn/status/4453749160334248)
> 骁龙845, 骁龙710 以上使用 `fastboot flashing unlock`, 之前的老机型使用 `fastboot oem unlock`

电脑先装好 fastboot 工具，手机重启进入 fastboot 模式，连上电脑，打开命令行，输入解锁命令， 手机上会有提示， 使用音量键选择 ` UNLOCK THE BOOTLOADER`, 电源键确认。 
