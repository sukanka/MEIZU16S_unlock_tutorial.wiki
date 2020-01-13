# Backup
1. see [Unbrick Tutorial](https://github.com/sukanka/MEIZU16S_unlock_tutorial/wiki/Downgrade-Tutorial) for QPST tools and firmware of your device.
2. Follow Step 1-5 in Unbrick Tutorial
3. Enter **Tools -> Partion Manager**

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191226141905.png)

4. Find the partion you want to backup, e.g. `frp`, right click on it, choose the first option
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191226142041.png)

5. Click on `Read Data`

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191226142159.png)

6. Go and find your  partion in `C:\Users\$Username\AppData\Roaming\Qualcomm\QFIL\COMPORT_$NUM`, where `$Username` is your user name and `$NUM` is your port number. You are suggested to add partion name in front of the file name, e.g. `systemReadData_ufs_Lun0_0x7eb48_Len1048576_DT_26_12_2019_05_12_33`. Because you need at least the partion name and the Lun to locate a partion.
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191226142506.png)

# Restore
Redo step 3 and step 4, but choose `Load Image` in step 5, loading your partion.
