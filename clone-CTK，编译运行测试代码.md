# 步骤
1. 下载代码
```bash
cd /mnt/d/xproject/
git clone https://github.com/yuzhongbin/CTK.git
```
2. 配置和编译
```bash
mkdir ctk-superbuild
cd ctk-superbuild
ccmake ../CTK
sudo make -j
```
3. 运行
```bash
cd ./CTK-build/bin
./CTKPluginFrameworkAuthPlugsTests
```
# 踩坑记录
1. 会用ccmake配置cmake编译参数  
ccmake ../CTK后，按c键启动配置，上下键移动，回车键修改值，最终选定的值如下，完成后按c键，然后g键生效。

```
                                                     Page 1 of 1
 CTK_BUILD_ALL                    OFF 
 CTK_BUILD_ALL_APPS               OFF 
 CTK_BUILD_ALL_LIBRARIES          OFF 
 CTK_BUILD_ALL_PLUGINS            OFF 
 CTK_BUILD_EXAMPLES               OFF 
 CTK_ENABLE_DICOM                 OFF 
 CTK_ENABLE_DICOMApplicationHos   OFF 
 CTK_ENABLE_PluginFramework       ON 
 CTK_ENABLE_Python_Wrapping       OFF 
 CTK_ENABLE_Widgets               OFF 
 CTK_USE_GIT_PROTOCOL             OFF 
 QT_QMAKE_EXECUTABLE              /usr/bin/qmake 




CTK_BUILD_ALL: Build everything in CTK
Press [enter] to edit option Press [d] to delete an entry                                      CMake Version 3.10.2
Press [c] to configure
Press [h] for help           Press [q] to quit without generating
Press [t] to toggle advanced mode (Currently Off)
```

2. 编译过程中会下载其他git库，部分已失效；已全部修改为github上有效的代码库
3. ccmake配置时，CTK_USE_GIT_PROTOCOL设置为OFF走https协议，每次都要输入github上的用户名和密码 
4. 示例代码在/CTK/Libs/PluginFramework/Testing/FrameworkTestPlugins/auth_plugin目录中