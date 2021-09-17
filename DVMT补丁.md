
# `DVMT` 补丁

注意：
```
以下OC、Clover 仅支持macOS版本到15.7，即15.0～15.7；
测试版BIOS修改不分macOS 版本
```

## Clover DVMT 补丁(仅支持macOS版本到15.7)
```
<key>KextsToPatch</key>
<array>
    <dict>
        <key>Comment</key>
        <string>DVMT for AppleIntelCFLGraphicsFramebuffer﻿ (Credits DalianSky) for 10.15.x</string>
        <key>Disabled</key>
        <false/>
        <key>Find</key>
        <data>D4KnAwAA</data>
        <key>InfoPlistPatch</key>
        <false/>
        <key>MatchOS</key>
        <string>10.15,10.15.1,10.15.2,10.15.3</string>
        <key>Name</key>
        <string>AppleIntelCFLGraphicsFramebuffer</string>
        <key>Replace</key>
        <data>D4IAAAAA</data>
    </dict>
    <dict>
        <key>Comment</key>
        <string>DVMT for AppleIntelCFLGraphicsFramebuffer﻿ (Credits DalianSky) for 10.15.x</string>
        <key>Disabled</key>
        <false/>
        <key>Find</key>
        <data>D4KPAwAA</data>
        <key>InfoPlistPatch</key>
        <false/>
        <key>MatchOS</key>
        <string>10.15.4,10.15.5,10.15.6,10.15.7</string>
        <key>Name</key>
        <string>AppleIntelCFLGraphicsFramebuffer</string>
        <key>Replace</key>
        <data>D4IAAAAA</data>
    </dict>
</array>
```
![Clover_DVMT_PATCH_0](./images/Clover_DVMT_PATCH_0.png)
![Clover_DVMT_PATCH_1](./images/Clover_DVMT_PATCH_1.png)



## OC DVMT 补丁 (仅支持macOS版本到15.7)
```
<key>Patch</key>
<array>
    <dict>	
        <key>Base</key>	
        <string></string>	
        <key>Comment</key>	
        <string>DVMTpatch-10.15-10.15.1-10.15.2-10.15.3</string>	
        <key>Count</key>	
        <integer>0</integer>	
        <key>Enabled</key>	
        <true/>	
        <key>Find</key>	
        <data>	
        D4KnAwAA	
        </data>	
        <key>Identifier</key>	
        <string>com.apple.driver.AppleIntelCFLGraphicsFramebuffer</string>	
        <key>Limit</key>	
        <integer>0</integer>	
        <key>Mask</key>	
        <data>	
        </data>	
        <key>MaxKernel</key>	
        <string>19.3.0</string>	
        <key>MinKernel</key>	
        <string></string>	
        <key>Replace</key>	
        <data>	
        D4IAAAAA	
        </data>	
        <key>ReplaceMask</key>	
        <data>	
        </data>	
        <key>Skip</key>	
        <integer>0</integer>	
    </dict>	
    <dict>	
        <key>Base</key>	
        <string></string>	
        <key>Comment</key>	
        <string>DVMTpatch-10.15.4,10.15.5,10.15.6,10.15.7</string>
        <key>Count</key>	
        <integer>0</integer>	
        <key>Enabled</key>	
        <true/>	
        <key>Find</key>	
        <data>	
        D4KPAwAA	
        </data>	
        <key>Identifier</key>	
        <string>com.apple.driver.AppleIntelCFLGraphicsFramebuffer</string>	
        <key>Limit</key>	
        <integer>0</integer>	
        <key>Mask</key>	
        <data>	
        </data>	
        <key>MaxKernel</key>	
        <string>19.99.99</string>
        <key>MinKernel</key>	
        <string>19.4.0</string>	
        <key>Replace</key>	
        <data>	
        D4IAAAAA	
        </data>	
        <key>ReplaceMask</key>	
        <data>	
        </data>	
        <key>Skip</key>	
        <integer>0</integer>	
    </dict>
</array>
```
![OC_DVMT_PATCH_0](./images/OC_DVMT_PATCH_0.png)
![OC_DVMT_PATCH_1](./images/OC_DVMT_PATCH_1.png)

# 测试版 BIOS 或  第三方个人制作工具
注意：
```
缺点：刷写BIOS 有风险，后果自负
优点：设置一次即可，不须理会 DVMT补丁 在未来升级系统版本中失效
```

## 测试版BIOS  
来源说明以及下载地址  
[来源1 (需要登陆微博下访问) https://weibo.com/1715518577/J6F70jS9l](https://weibo.com/1715518577/J6F70jS9l)  
[来源2 (内含下载地址，二维码地址【 https://ww.lanzous.com/id491tg 】) http://t.cn/A6L4v5jg ](http://t.cn/A6L4v5jg)  

[GitHub备份下载地址](./files/CLCN32WW.DPC10.rar)

#### 测试版BIOS MD5
```
md5 CLCN32WW.DPC10.rar 
MD5 (/CLCN32WW.DPC10.rar) = b3487b30e118e430c3238fc3739f7ef7
md5 CLCN32WW.DPC10.exe 
MD5 (/CLCN32WW.DPC10.exe) = 6610e16a4f0d7f1c0200569cd46200d2
```

### 测试版BIOS 解锁 DVMT 、 CFG
注意：如果提示版本问题，例如要回刷至低版，请进入BIOS的Configuration找到BIOS Back Flash改成Enabled，然后按FN+F10或者F10保存，
插好充电线以防意外，耐心等待自动重启，中间不用干预！

A.`DVMT = 64M`  
```
位置：Advanced -> System Agent -> Graphics Configura -> DVMT PreAllocated
```
B.`CFG =disable`  
```
位置：Advanced -> Power Performanc -> CPU Power Manage -> CPU Lock Configura
```


## 参考@Donald 《修改DVMT Pre-Allocated数值⽅法》  
[小新PRO13修改DVMT说明.zip](./files/小新PRO13修改DVMT说明.zip)


## 一键工具
此工具主要功能有：`解锁DVMT、CFGLOCK, 替换开机logo`  

备份下载地址[UEFIBiosPro.zip](./files/UEFIBiosPro.zip)  
来自 群号:946132482  
小宝@261854制作  
```
MD5 UEFIBiosPro_V0.5.exe
MD5 (UEFIBiosPro_V0.5.exe) = dc57ea699d2bec84343fcf0ce6604335
```


参考：  
[Common-patches-for-hackintosh](https://github.com/athlonreg/Common-patches-for-hackintosh)  
[官方BIOS升级程序](https://newsupport.lenovo.com.cn/driveDownloads_detail.html?driveId=68099)  
[官方BIOS 设置 小新Pro 13 Intel版BIOS模式](https://zhuanlan.zhihu.com/p/92981005)  
[小新Pro 13 intel版 BIOS讲解教程视频(上)](https://www.bilibili.com/video/BV1VE411i7uD)  
[小新Pro 13 Intel版 BIOS讲解教程(下)](https://www.bilibili.com/video/BV1BJ411E7tS)  


