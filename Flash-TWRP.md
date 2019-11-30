You can follow [@wzsx150](https://weibo.com/u/6033736159) at sina blog to obtain the latest TWRP.

This page mainly contains two parts:
* [install Adb/Fastboot drivers](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/Flash-TWRP#install-adbfastboot-drivers)
* [Flash TWRP](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/Flash-TWRP#flash-twrp)
***
# Install Adb/Fastboot Drivers
YOU ONLY NEED TO SETUP THIS ONCE.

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
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191130153406.png)
* Click on **Browse** and then choose the directory that contains your adb and fastboot files.
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191130153542.png)
* Reboot your computer to activate the new System Variable.
* Retry ` adb version`  in Powershell.
Then you can flash TWRP.

# Flash TWRP
You can obtain the latest TWRP at [@wzsx150](https://weibo.com/u/6033736159), and you are suggested to follow him on sina blog.

Here I paste the links to the files. These TWRP files supports both Chinese and English. If you like these TWRP, please buy the original author a cup of coffee, you can donate @wzsx150 via [Alipay](HTTPS://QR.ALIPAY.COM/FKX068680PCNDJQFOP9RD2), or you can donate me via [PayPal](https://www.paypal.me/sukanka98) and leave a message "To wzsx150", I will transfer to him later.

| Device        | TWRP version | build date | link                                                         | password |
| ------------- | ------------ | ---------- | ------------------------------------------------------------ | -------- |
| MEIZU M6      | 3.2.3        | 2018.10.07 | [BaiduNetdisk](https://pan.baidu.com/s/1mjbjKSg)             | ki4c     |
| MEIZU 16      | 3.3.1        | 2019.09.18 | [BaiduNetdisk](https://pan.baidu.com/s/1RhRnez2av9CKlsErKuTocA) | b8bq     |
| MEIZU 16plus  | 3.3.1        | 2019.09.18 | [BaiduNetdisk](https://pan.baidu.com/s/1KwqQnMfwY2DoFqFoPP0zCw) | yve2     |
| MEIZU 16x     | 3.3.1        | 2019.09.21 | [BaiduNetdisk](https://pan.baidu.com/s/1rSIRonfgDsymHSOBx9PhRw) | bksr     |
| MEIZU 16s     | 3.3.1        | 2019.09.27 | [BaiduNetdisk](https://pan.baidu.com/s/12t_I1bNOSG3FrqKvCPsnCA) | cpjv     |
| MEIZU 16s pro | 3.3.1        | 2019.09.27 | [BaiduNetdisk](https://pan.baidu.com/s/13S4n7-itP4VQvfgpeRmNSQ) | yhbu     |
| MEIZU note9   | 3.3.1        | 2019.09.27 | [BaiduNetdisk](https://pan.baidu.com/s/1j6KdGT5-M3JTwZK2iuyc1A) | kwmw     |
| MEIZU X8      | 3.3.1        | 2019.09.21 | [BaiduNetdisk](https://pan.baidu.com/s/1eRms9pLc75ABQpgpB44C1Q) | 8tad     |

After you get the right TWRP file. You can start to flash TWRP.

Reboot you device into  `FASTBOOT` mode， connect it to your computer, open Powershell and input
```
fastboot flash recovery $YourPath/YourRecovery.img
```

Where  `$YourPath/YourRecovery.img` is your TWRP, you can drag it into the powershell instead of input it manually.

Then reboot your device into Recovery mode manually.