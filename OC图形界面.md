# 可能你知道的事
原版OC 从 [v0.5.6](https://github.com/acidanthera/OpenCorePkg/blob/master/Changelog.md#v056) 开始引入类似 Clover的图形引导界面，  
在此之前 [n-d-k/OpenCorePkg](https://github.com/n-d-k/OpenCorePkg)(即大家听闻的Mod-OC) 就有这个 UI 界面了。  

OC 后面的版本陆续为这个UI界面“添砖加瓦”,添加新UI 功能，又缝缝补补！详情看 [OC/Changelog](https://github.com/acidanthera/OpenCorePkg/blob/master/Changelog.md)  
至今([0.6.1 releases版本](https://github.com/acidanthera/OpenCorePkg/releases/tag/0.6.1))都不内置音频和图形所需的文件  

# 设置OC UI 配置
- [OC 0.6.1 releases版本](https://github.com/acidanthera/OpenCorePkg/releases/tag/0.6.1) 不内置音频和图形所需的文件，  
提供的UI 所需文件 在 [acidanthera/OcBinaryData](https://github.com/acidanthera/OcBinaryData)下  
- 从上面 `OcBinaryData` 仓库下载得到 整个`Resources`文件夹  
- 复制 整个 `Resources 文件夹` 到 `原版OC文件夹下`，即复制后的路径为 `OC/Resources` 
- 如果不设置开机启动声音，音频文件过大可能会占用一定的硬盘容量，视情况保留或删除Resources文件夹下的整个`Audio`文件夹  

**这里只讲UI 设置，不涉及设置开机启动声音**  
打开 `OC/config.plist` 设置 `两个最关键的地方`：
1. 设置 `Misc/Boot/PickerMode` 为 `External`；  
2. 找到 `UEFI/Drivers/OpenCanopy.efi`，去除`#`号启动此驱动；  
如果没有`OpenCanopy.efi`，请手动添加 `同版本OC自带的OpenCanopy.efi`。


# 拓展阅读  
感兴趣的话，可以看下 [@btwise](https://github.com/btwise) 更新的 **修改版OC**：  
远景帖子：http://bbs.pcbeta.com/viewthread-1838814-1-1.html  
源码地址：https://gitee.com/btwise/OpenCore_NO_ACPI  



