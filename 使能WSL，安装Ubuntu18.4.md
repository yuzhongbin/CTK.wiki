[WSL微软官方指导](https://docs.microsoft.com/zh-cn/windows/wsl/install-win10), PowerShell 管理员权限运行：
~~~ PowerShell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
~~~
踩坑记录：  
1. MicroSoft AppStore 搜索ubuntu后，直接选择第一个ubuntu版本并安装即可
2. [使能ssh](https://blog.csdn.net/zhouzme/article/details/81087837)，使用原生的源，慢慢等待，替换为国内阿里源后续安装编译工具出各种问题
