# `小新pro13` 使用 `AX201(AX200)` 网卡在`macOS` 系统下 的简单说明

这里以 `OC` 为例( `Clover`下请自行测试)  
这里以 `OpenIntelWireless` 组织开源的驱动为例   

**08-24-2020更： 在 `Big Sur`测试不禁用ASPM 注入也能正常使用AX200/AX201**  
~~1、找到 有关网卡注入 ASPM 的位置，找到并注释它!~~  
~~2、网卡驱动开发者 表示 注入 ASPM 似乎对 Intel 网卡支持不好，详情不知！~~  
3、一定重启系统使驱动生效，手动开启(或 显示)【 以太网 】才能使用！  


## AX201(AX200) 网卡 相关驱动和客户端 
Wi-Fi 驱动下载：  
https://github.com/OpenIntelWireless/itlwm/releases  
蓝牙 驱动、蓝牙开关驱动：  
https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases  
HeliPort 客户端：  
https://github.com/OpenIntelWireless/HeliPort/releases  

AX201(AX200) 仅需要：
```
itlwmx.kext                  ( Wi-Fi 驱动，走以太网，带`x`的才支持AX200、AX201)
HeliPort.app(dmg)            ( Wi-Fi 对应的 HeliPort 官方客户端)
IntelBluetoothInjector.kext  ( Bluetooth 开关)
IntelBluetoothFirmware.kext  ( Bluetooth 驱动)

```
将上面三个驱动放入`OC/kexts`，  
安装客户端 `HeliPort.app(dmg)`，目前仅支持安装到应用程序，不支持其他路径下打开，会提示错误


# AX201(AX200) 的使用教程
参考 [AX200的使用教程 #146](https://github.com/OpenIntelWireless/itlwm/issues/146)：
## 简单使用教程  
在 `OC/config.plist` 找到 `有关网卡注入ASPM`的位置，找到并注释它：  
~~如以下位置( `如果找不到对应的网卡ASPM注入设置就忽略，暂时发现只在小新pro13 上需要此操作`)~~  
**08-24-2020更： 在Big Sur中不禁用ASPM 注入也能正常使用AX200/AX201**  
如果驱动在重启系统后，
无法在【 启动台 -> 系统偏好设置 -> 网络 -> 左下角 ->【 + 】-> 无法显示【 以太网 】
不妨通过以下设置
### 以下二选一
  
```diff
<key>DeviceProperties</key>
<dict>
    <key>Add</key>
    <dict>
        <key>PciRoot(0x0)/Pci(0x1C,0x0)</key>
        <dict>
-            <key>pci-aspm-default</key>
+            <key>#pci-aspm-default</key>
            <data>
            AgAAAA==
            </data>
        </dict>
        <key>PciRoot(0x0)/Pci(0x1C,0x0)/Pci(0x0,0x0)</key>
        <dict>
-            <key>pci-aspm-default</key>
+            <key>#pci-aspm-default</key>
            <data>
            AgEAAA==
            </data>
        </dict>
    </dict>
    <key>Delete</key>
    <dict/>
</dict>
```
或

```diff
<key>DeviceProperties</key>
<dict>
    <key>Add</key>
    <dict>
-       <key>PciRoot(0x0)/Pci(0x1C,0x0)</key>
+       <key>#PciRoot(0x0)/Pci(0x1C,0x0)</key>
        <dict>
            <key>pci-aspm-default</key>
            <data>
            AgAAAA==
            </data>
        </dict>
-       <key>PciRoot(0x0)/Pci(0x1C,0x0)/Pci(0x0,0x0)</key>
+       <key>#PciRoot(0x0)/Pci(0x1C,0x0)/Pci(0x0,0x0)</key>
        <dict>
            <key>pci-aspm-default</key>
            <data>
            AgEAAA==
            </data>
        </dict>
    </dict>
    <key>Delete</key>
    <dict/>
</dict>
```

举例：注释(或禁用)后效果：  

```xml
<key>DeviceProperties</key>
<dict>
    <key>Add</key>
    <dict>
        <key>PciRoot(0x0)/Pci(0x1C,0x0)</key>
        <dict>
            <key>#pci-aspm-default</key>
            <data>
            AgAAAA==
            </data>
        </dict>
        <key>PciRoot(0x0)/Pci(0x1C,0x0)/Pci(0x0,0x0)</key>
        <dict>
            <key>#pci-aspm-default</key>
            <data>
            AgEAAA==
            </data>
        </dict>
    </dict>
    <key>Delete</key>
    <dict/>
</dict>
```
![AX200_xiaoxinPro13_0.png](./images/AX200_xiaoxinPro13_0.png)
![AX200_xiaoxinPro13_1.png](./images/AX200_xiaoxinPro13_1.png)
## PS: `以上改动仅以 小新pro13 的 EFI 而定，不代表其他机型需要做此改动！`
**08-24-2020更： 在Big Sur中不禁用ASPM 注入也能正常使用AX200/AX201**  


# 添加驱动
接着在 `OC/config.plist` 【 `Clover 不需要在config.plist`】 添加上面提到的三个相关驱动:  
```xml
<key>Kernel</key>
<dict>
    <key>Add</key>
    <array>
        <dict>
            <key>BundlePath</key>
            <string>itlwmx.kext</string>
            <key>Comment</key>
            <string>Intel Wi-Fi</string>
            <key>Enabled</key>
            <true/>
            <key>ExecutablePath</key>
            <string>Contents/MacOS/itlwmx</string>
            <key>MaxKernel</key>
            <string></string>
            <key>MinKernel</key>
            <string></string>
            <key>PlistPath</key>
            <string>Contents/Info.plist</string>
        </dict>
        <dict>
            <key>BundlePath</key>
            <string>IntelBluetoothInjector.kext</string>
            <key>Comment</key>
            <string>Intel Bluetooth Injector</string>
            <key>Enabled</key>
            <true/>
            <key>ExecutablePath</key>
            <string></string>
            <key>MaxKernel</key>
            <string></string>
            <key>MinKernel</key>
            <string></string>
            <key>PlistPath</key>
            <string>Contents/Info.plist</string>
        </dict>
        <dict>
            <key>BundlePath</key>
            <string>IntelBluetoothFirmware.kext</string>
            <key>Comment</key>
            <string>Intel Bluetooth Firmware</string>
            <key>Enabled</key>
            <true/>
            <key>ExecutablePath</key>
            <string>Contents/MacOS/IntelBluetoothFirmware</string>
            <key>MaxKernel</key>
            <string></string>
            <key>MinKernel</key>
            <string></string>
            <key>PlistPath</key>
            <string>Contents/Info.plist</string>
        </dict>
    </array>
</dict>
```
# 说明操作
- `在这里 以网卡驱动放入 kexts文件夹 重启系统后生效为例，一定要重启！`，不然不会出现下面的【 以太网 】。另外，存在有线网卡时，也会出现 【 以太网】。
- 打开 【 启动台 -> 系统偏好设置 -> 网络 -> 左下角 ->【 + 】-> 选【 以太网 】-> 应用
- A.配合 `HeliPort(客户端)` 使用会获得更好的使用体验！(`打开的客户端在状态栏下，Wi-Fi logo，显示更多信息 快捷键：win + 点击logo`)
- B.如果不使用 `HeliPort(客户端)`，记得要预先在驱动 `itlwmx.kext` 里面的 `Info.plist` 中改为`你的路由器(热点)的 SSID和 password`，  
操作：【 itlwmx.kext -> 右键 -> 显示包内容 】: `itlwmx.kext / Contents / Info.plist`:  
`IOKitPersonalities / itlwmx/WiFiConfig / WiFi_1、WiFi_2、WiFi_3、WiFi_4`
- **成功连接标志**：- 打开 【 启动台 -> 系统偏好设置 -> 网络 -> 【 以太网或你命名的以太网 】，`显示 绿色 表示 成功连接`；

# AX201(AX200)蓝牙版本
- [查看蓝牙版本](https://www.sordum.org/10772/bluetooth-version-finder-v1-1/)
- macOS 、Windows 下 蓝牙版本不同是驱动问题

```
The LMP versions Table:

LMP 11 – Bluetooth 5.2
LMP 10 – Bluetooth 5.1
LMP 9.x – Bluetooth 5.0
LMP 8.x – Bluetooth 4.2
LMP 7.x – Bluetooth 4.1
LMP 6.x – Bluetooth 4.0
LMP 5.x – Bluetooth 3.0 + HS
LMP 4.x – Bluetooth 2.1 + EDR
LMP 3.x – Bluetooth 2.0 + EDR
LMP 2.x – Bluetooth 1.2
LMP 1.x – Bluetooth 1.1
LMP 0.x – Bluetooth 1.0b
```

# 附加：  

## OpenIntelWireless

- OpenIntelWireless 官方文档( **推荐** )：  
https://openintelwireless.github.io/  
https://openintelwireless.gitee.io/  


- 使用 AX201(或AX200) 网卡驱动时有任何问题、建议在下面发起issues:  
https://github.com/OpenIntelWireless/itlwm/issues  

- 使用 HeliPort 客户端 有任何问题、建议在下面链接发起issues：  
https://github.com/OpenIntelWireless/HeliPort/issues

- 使用 蓝牙有任何问题、建议在下面发起issues:  
https://github.com/OpenIntelWireless/IntelBluetoothFirmware/issues  

## 参考资料：  
- [查看蓝牙版本](https://www.sordum.org/10772/bluetooth-version-finder-v1-1/)
- [AX200的使用教程 #146](https://github.com/OpenIntelWireless/itlwm/issues/146)  
- [英特尔® Wi-Fi 6 AX201 (Gig+)](https://ark.intel.com/content/www/cn/zh/ark/products/130293/intel-wi-fi-6-ax201-gig.html)  VS [英特尔® Wi-Fi 6 AX200](https://ark.intel.com/content/www/cn/zh/ark/products/189347/intel-wi-fi-6-ax200-gig.html) && [两者对比](https://ark.intel.com/content/www/cn/zh/ark/compare.html?productIds=130293,189347)