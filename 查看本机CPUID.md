# 查看本机 `CPUID`

## i5 和 i7 的CPUID
```
i5：BFEBFBFF000806EC(0x0806EC)
i7：BFEBFBFF000A0660(0x0A0660)
PS: i5显示 0x0A0660 当i7的处理(以下说到)
```

## Windows 下:  
`Windows` 下 `CMD` 输入查看 `CPUID`:  
`wmic cpu get processorid`

## macOS 下:  
`macOS` 下 打开软件 使用 `Hackintool.app`([下载地址](https://github.com/headkaze/Hackintool/releases/latest/download/Hackintool.zip)) -> 工具，点击底部图标列第一个(鼠标悬浮图标上面提示从AppleIntelInfo中获取)，输入密码:
找到Processor Signature右边👉即可
![macOS_CPUID](./images/macOS_CPUID.png)


## 部分特殊的 i5 和 i7 的处理
注意：
```
CPU为i7-10710U的需要仿冒cpuid ：0x0806EC、0x0806EB 或其他），才能正常安装并驱动集显
PS: i5显示 0x0A0660 当i7的处理
```

### Clover / config.plist
```
KernelAndKextPatches / FakeCPUID：0x0806EB
或
KernelAndKextPatches / FakeCPUID：0x0806EC
```
### OC / config.plist
```
Kernel/Emulate/Cpuid1Data：EC060800 00000000 00000000 00000000
Kernel/Emulate/Cpuid1Mask：FFFFFFFF 00000000 00000000 00000000
```
![oc_cpuid](./images/oc_cpuid_0.png)
![oc_cpuid](./images/oc_cpuid_1.png)
![oc_cpuid](./images/oc_cpuid_2.png)
![oc_cpuid](./images/oc_cpuid_3.png)
