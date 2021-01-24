# `小新pro13` 使用 `AX201(AX200)` 网卡在`macOS` 系统下 的简单说明

这里以 `OC` 为例( `Clover`下请自行测试)  
这里以 `OpenIntelWireless` 组织开源的驱动为例

## 2021-01-24 更新:
 - ### 描述
   > 使用 [v1.3.0-alpha-20210-01-24](https://github.com/OpenIntelWireless/itlwm/releases/tag/v1.3.0-alpha)  
   `OC/config.plist` 的 `DeviceProperties` 的 `ASPM` 设置 可能还会影响到 Wi-Fi 的使用。
 - ### 问题表现：
   - Wi-Fi列表为空，关于本机下的Wi-Fi只有`软件版本`, 正常情况下还应该有`接口`
 - ### 解决方式：
   - 禁用或注释有关Intel网卡的ASMP 设置
   - `0x14,0x3` 为 `AX201 的PCI`
   - `0x1C,0x0` 为 `AX200 或其他普通网卡(DW系统、BCM系统)网卡的PCI`
```diff
<key>DeviceProperties</key>
	<dict>
		<key>Add</key>
		<dict>
+			<key>#PciRoot(0x0)/Pci(0x14,0x3)</key>
			<dict>
				<key>pci-aspm-default</key>
				<data>AgAAAA==</data>
			</dict>
+			<key>#PciRoot(0x0)/Pci(0x14,0x3)/Pci(0x0,0x0)</key>
			<dict>
				<key>pci-aspm-default</key>
				<data>AgEAAA==</data>
			</dict>
+			<key>#PciRoot(0x0)/Pci(0x1C,0x0)</key>
			<dict>
				<key>pci-aspm-default</key>
				<data>AgAAAA==</data>
			</dict>
+			<key>#PciRoot(0x0)/Pci(0x0,0x0)/Pci(0x0,0x0)</key>
			<dict>
				<key>pci-aspm-default</key>
				<data>AgEAAA==</data>
			</dict>

```


## AX201(AX200) 网卡 相关驱动和客户端(可选)
Wi-Fi 驱动下载：  
https://github.com/OpenIntelWireless/itlwm/releases  
2020-10-06更新：`itlwm.kext`配合 `HeliPort 官方客户端` 使用，`AirportItlwm.kext`不需要客户端  

蓝牙 驱动、蓝牙开关驱动：  
https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases  

HeliPort 客户端：  
https://github.com/OpenIntelWireless/HeliPort/releases  

AX201(AX200) 需要：
```
itlwmx.kext                  ( Wi-Fi 驱动)
HeliPort.app(dmg)            ( itlwm.kext 配合 HeliPort客户端使用，AirportItlwm.kext 不需要客户端)
IntelBluetoothInjector.kext  ( Bluetooth 开关)
IntelBluetoothFirmware.kext  ( Bluetooth 驱动)

```
根据需要将上面驱动放入`OC/kexts`，  
可选项：安装客户端 `HeliPort.app(dmg)`，目前仅支持安装到应用程序，不支持其他路径下打开，会提示错误


# AX201(AX200) 的使用教程
参考 `config.plist` 中的驱动设置：  
[config-Intel无线和蓝牙驱动列表.plist](https://github.com/daliansky/XiaoXinPro-13-hackintosh/blob/master/config-Intel%E6%97%A0%E7%BA%BF%E5%92%8C%E8%93%9D%E7%89%99%E9%A9%B1%E5%8A%A8%E5%88%97%E8%A1%A8.plist)  
PS: 上面参考默认使用驱动为 `AirportItlwm.kext`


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
- ~~[AX200的使用教程 #146](https://github.com/OpenIntelWireless/itlwm/issues/146)~~  截止[v1.1.0 stable](https://github.com/OpenIntelWireless/itlwm/releases/tag/v1.1.0)，该教程已不适用 
- [英特尔® Wi-Fi 6 AX201 (Gig+)](https://ark.intel.com/content/www/cn/zh/ark/products/130293/intel-wi-fi-6-ax201-gig.html)  VS [英特尔® Wi-Fi 6 AX200](https://ark.intel.com/content/www/cn/zh/ark/products/189347/intel-wi-fi-6-ax200-gig.html) && [两者对比](https://ark.intel.com/content/www/cn/zh/ark/compare.html?productIds=130293,189347)