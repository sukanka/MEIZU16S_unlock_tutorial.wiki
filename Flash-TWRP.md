You can flash TWRP compiled by [@wzsx150](https://weibo.com/u/6033736159)  or [@XiNGRZ](https://weibo.com/p/1005051260797924), which you can download at [the first page of this tutorial](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/Guide-to-Unlock-Your-MEIZU-Device).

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

After you get the right TWRP file. You can start to flash TWRP.

Reboot you device into  `FASTBOOT` mode， connect it to your computer, open Powershell and input
```
fastboot flash recovery $YourPath/YourRecovery.img
```

Where  `$YourPath/YourRecovery.img` is your TWRP, you can drag it into the powershell instead of input it manually.

Then reboot your device into Recovery mode manually.