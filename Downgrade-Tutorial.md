This is the tutorial using QPST to recovery your device, including downgrading your device to a previous version and unbricking your device.

This tutorial contains three parts:
* [Unbrick tutorial](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/Downgrade-Tutorial#unbrick-tutorial)
* [Backup QCN tutorial](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/Downgrade-Tutorial#backup-qcn-tutorial)
* [Backup&Restore Partion Tutorial](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/Backup&Restore-Partion)

**NOTICE: THIS CAN'T BE PERFORMED UNTIL YOU UNLOCK YOUR DEVICE!**

# Some tools
* [Qualcomm USB driver](https://github.com/RicardoMullion/Qualcomm_USB_Driver/blob/10037.3/QUD.WIN.1.1_Installer_10037.3_Setup.exe ) Download and install.
* [Qualcomm QPST](https://mirrors.lolinet.com/software/windows/Qualcomm/QPST/ ) Download the latest version, unzip and install.

# Firmwares
I need some one to help me transfer these roms to google drive, or microsoft onedrive.

**NOTICE: ALL THESE FIRMWARES ARE CHINESE VERSION!**
* For 16s, 16th, 16th Plus, firmware on [BaiduNetdisk](https://pan.baidu.com/s/1vaLHIR8GaqaJ1AsqKrTjOQ) password: b5nh. (Thanks to @最飘得手机)
* For 16x, firmware on [BaiduNetdisk](https://pan.baidu.com/s/1k9DPzos2cswa-Ws19jsTOQ), password: n4u5 (Thanks to @Xiaolock)
* For 16s, 16s Pro, firmware on [TianyiNetdisk](https://cloud.189.cn/t/MvYNVbjyY77f), password: 3989  (Thanks to @因为我高冷)
* For 16T, 16s, 16s pro , 16xs, Note9, firmware on [BaiduNetdisk](https://pan.baidu.com/s/1kzzEt_UOpX8bdAXTrRLyrg), password:zxoq (Thanks to @鱼栖)

# Unbrick Tutorial
**It is strongly suggested that you backup your QCN partion before you start to downgrade, see [this]().** Below is the unbrick tutorial.

This tutorial is based on @香槟's tutorial

>**NOTICE**
>
>1. THIS METHOD WILL WIPE ALL OF YOUR DATA, PLEASE BACKUP FIRST!
>2. YOU MUST UNLOCK YOUR PHONE TO PERFORM DOWNGRADING.
>3. THIS WILL NOT RELOCK YOUR PHONE.	

>**Steps in detail**
>
>1. Install QPST and Qualcomm USB driver.
>
>2. Unzip the firmware, if it is in many parts, unzip any one will work.
>3. Open QPST (Find the **QFIL** incon and click on it)![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129125352.png)

>4. Click on **FlatBuild**(shown in red)
>
>   ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129125549.png)
>
>5. Click on **Browse**, go to your unzipped firmware's location and select **prog_firehose_ddr_provision.elf**
>
>   ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129125637.png)
>
>6. Click on **LoadXML** and then select `rawprogram_unsparse0.xml`--`rawprogram_unsparse5.xml`, it's 6 files in total，click on OK，then select `patch0.xml`--`patch5.xml`, it's also 6 files, click on OK. 
>
>   ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129130109.png)
>
>7. Click on **configuration** ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129130218.png) in QPST, find **DeviceType**, then select the correct item for your device, for my 16s, it's UFS. Besides  select **Reset After Download**, click on OK to save configuration.
>
> **WARNING: DO NOT SELECT *Erase All Before Download*!!! OR YOUR BASEBAND AND IMEI WILL GET LOST!**
>   ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129130323.png)
>
>8. **Poweroff your device, hold Volume up and volume down, connect your device to computer**. When you see the port in QPST, release the keys. If you can poweroff your phone, see [Skills](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/Some-Useful-Skills).
>   ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129130624.png)
>
>
>9. Click on **Download** in QPST. When the screen shows **Download Succeed** in blue, your device will boot automaticly later.
>   ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129132416.png)

If you encountered the error below, first, make sure you have the right configuration. If so, reboot your device into fastboot mode, then connect it to your computer, later press power key and two volume keys until it boots into 9008 mode. Finally, try to download.


# Backup QCN Tutorial
This Tutorial do not require to unlock your device.

There are two ways in preparing stage. Here is the first, you need root to perform the steps below:
0. Click on **System version** for five times in About phone in Settings.

1. Go to **Accessibility> Developer options**, open **USB debugging**.

2. Download [platform-tools](https://dl.google.com/android/repository/platform-tools-latest-windows.zip) and unzip it to somewhere you like，and add its path to your System Variable, see [Windows 10](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/%E5%88%B7%E5%85%A5-TWRP#%E5%AE%89%E8%A3%85-adbfastboot-%E9%A9%B1%E5%8A%A8). Make sure you have already add it to your system path and go on.

4. Connect your phone to computer

5. Input the below code in Powershell(or CMD)
   ```
   adb shell
   su
   setprop sys.usb.config diag,adb
   ```
Or an alternative way: 
Connect your phone to computer, input \*#\*#88#\*#\* in your phone's dialer, then choose **QPST** and allow **USB debugging**

6. In **QFIL** it shows **Qualcomm HS-USB Android DIAG 901D (COM X)** where X is an Integer, the line varies  when you use different ways. 
 ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191130165519.png)


   Select **Tools > QCN Backup Restore** in the toolbar.

   ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129133232.png)

   Select some folder you like, then click on  **Backup QCN**，when it shows **Backup QCN Succeed** in blue in Status box, which means the backup activity has finished, you can disconnect your phone. You can click on **Restore QCN** to restore your QCN partion later.

   ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129133638.png)

7. You are suggested to email you QCN backup to yourself for best restoration.

8. If your baseband and IMEI get lost, you can search the [qcn-backup](https://github.com/sukanka/MEIZU16S_unlock_tutorial/tree/qcn-backup) branch to find a suitable qcn backup for you. Then you can use this tutorial to restore the qcn and use [Qualcomm Smartphone Write IMEI Tool](https://androidmtk.com/download-qualcomm-smartphone-write-imei-tool) to modify the IMEI.
9. If you'd like to share your qcn backup, you can come up with an issue and provide your share link. The qcn file must be named in the following way: **Model_threeDigits.qcn**, (e.g. 16S_010.qcn)
## Other tools

* [QGDP](https://qgdptool.com/category/download ) 
* [Qualcomm Smartphone Write IMEI Tool](https://androidmtk.com/download-qualcomm-smartphone-write-imei-tool)，Tutorial can be found [here](https://androidmtk.com/use-qualcomm-smartphone-write-imei-tool)

## Todo List



## References

* [How to Enable Qualcomm Diagnostic Mode](https://stackoverflow.com/questions/58519676/how-to-enable-qualcomm-diagnostic-mode)
* [Factory Mode](https://bbs.meizu.cn/thread-10576271-1-1.html)
 