原版OC 从 [v0.5.6](https://github.com/acidanthera/OpenCorePkg/blob/master/Changelog.md#v056) 开始引入类似 Clover的图形引导界面，  
在此之前 [n-d-k/OpenCorePkg](https://github.com/n-d-k/OpenCorePkg)(即大家听闻的Mod-OC) 就有这个 UI 界面了。  

OC 后面的版本陆续为这个UI界面“添砖加瓦”,添加新UI 功能，又缝缝补补！详情看[OC/Changelog](https://github.com/acidanthera/OpenCorePkg/blob/master/Changelog.md)  
至今([0.6.1 releases版本](https://github.com/acidanthera/OpenCorePkg/releases/tag/0.6.1))都不内置音频和图形所需的文件，
暂时只能自己制作 或 向 Mod-OC 借图形UI 所需的文件了

这里举例都是用 [@btwise](https://github.com/btwise) 的图片资源：  
远景帖子：http://bbs.pcbeta.com/viewthread-1838814-1-1.html  
源码地址：https://gitee.com/btwise/OpenCore_NO_ACPI  

例如 从 `OpenCore-Mod-0.6.1-RELEASE.zip(上面帖子下载)` 取得图片资源 放到 [原版OC(同版本 0.6.1) ](https://github.com/acidanthera/OpenCorePkg/releases/tag/0.6.1) 上  
解压后 打开 路径 `OpenCore-Mod-0.6.1-RELEASE/EFI/OC/Resources`  
复制 整个 Resources 文件夹 到 `原版OC` 文件夹下，即 `OC/Resources` ，  
当然 音频文件在内了，看是否 需要 保留或删除，路径 OpenCore-Mod-0.6.1-RELEASE/EFI/OC/Resources/`Audio`。

`这里只讲UI 设置`，  
打开 `OC/config.plist` 设置`两个最关键的地方`：
1. 设置 `Misc/Boot/PickerMode` 为 `External`；  
2. 找到 `UEFI/Drivers/OpenCanopy.efi`，去除`#`号启动此驱动；如果没有`OpenCanopy.efi`，请手动添加 `同版本OC自带的OpenCanopy.efi`。

重启生效！
