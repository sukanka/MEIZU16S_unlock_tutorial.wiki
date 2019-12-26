## 主要思路
导出 frp 分区， 修改`07fff0` 地址的值为1， 然后刷回修改的 frp 分区。
## 详细操作
导出和刷回frp 现有基于命令行的和基于9008的方法。

### 9008 方法
利用 QFIL 导出 frp 分区，用 Hex 编辑器修改地址或者直接使用 xingrz 制作的[网页修改器](https://frp.xingrz.me/)
再利用 QFIL 恢复改好的 frp 分区。

### 基于命令行的方法
**此方法需要root 权限**
使用终端（手机上的终端模拟器或者电脑上的命令行，如果使用电脑，请先安装好 adb 工具，将手机脸上电脑，打开命令行，然后输入 `adb shell`)
* 输入 `dd if=/dev/block/bootdevice/by-name/frp of=/sdcard/frp.bin` 将 frp 分区导出到手机存储空间根目录，文件名为 `frp.bin`.
* 使用网页修改器修改 `frp.bin`
* 将改好的 `frp.bin` 放回 手机存储空间根目录。
* 使用 `dd if=/sdcard/frp.bin of=/dev/block/bootdevice/by-name/frp` 刷回frp 分区

### 解锁

**解锁会清除手机上所有数据**

电脑先装好 fastboot 工具，手机重启进入 fastboot 模式，连上电脑，打开命令行，输入 `fastboot flashing unlock`， 手机上会有提示， 使用音量键选择 ` UNLOCK THE BOOTLOADER`, 电源键确认。 
