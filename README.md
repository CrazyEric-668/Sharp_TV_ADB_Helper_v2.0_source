# Sharp_TV_ADB_Helper_v2.0_source
Sharp TV ADB Helper（夏普电视 ADB 助手）
一个免 Root、免 ADB 的安卓电视工具 App，用来帮助夏普智能电视（已实测 LCD-60SU475A，Android 6.0）打开 USB 调试 / 开发者选项。

背景

部分夏普电视（如 LCD-60SU475A、SF475A、SU470A 等 MStar/富士康方案机型）在系统设置里隐藏了开发者选项入口，网络上常见的"连点版本号""工程模式找 ADB 开关"等方法在这些机型上无效。
实测发现：这些电视的系统设置 App（com.android.settings）其实还在，只是桌面没有入口。本工具通过枚举系统 Activity，找到并直接启动系统设置页，从而进入开发者选项打开 USB 调试。

使用方法
1. 把 Sharp_TV_ADB_Helper_v2.0.apk 拷到 U 盘，插到电视上，用电视自带的文件管理器安装（需允许"未知来源"）。
2. 打开本工具，用遥控器方向键选中【★ 1. 打开系统设置】，按 OK。
3. 如果系统设置打不开，用【2. 逐个尝试系统设置页】扫描设置菜单，一般会扫描出几十个设置菜单，找到【SETTING SYS】然后手动打开，这就是安卓的系统设置。
4. 在安卓系统设置里翻到最底部，进入【开发者选项】，打开【USB调试】。
5. 若设置里没有"开发者选项"：进入【关于本机/本机信息】，找到"版本号/软件版本"，用遥控器连按 OK 7 次即可开启。
6. 返回本工具，点【刷新状态】确认 USB 调试已开启。
遥控器无数字键也能用：所有按钮支持方向键聚焦，橙色高亮为当前选中项。

备用：若第 1 个按钮无效，点【2. 逐个尝试系统设置页】，会列出全部候选设置页，逐个按 OK 尝试。实测有效的是 SETTINGS [com.android.settings]。

连接 ADB
打开 USB 调试后，让电视和电脑在同一局域网，在电脑上执行：
adb connect <电视IP>:5555
电视 IP 可在设置的网络信息里查看，或在工具首页的"网络地址"处查看（需先联网）。

自行编译
需要 JDK 8+ 和 Android SDK（platform android-6.0 / API 23 + 任意 build-tools）。
export ANDROID_HOME=/path/to/android-sdk
bash build.sh
产物在 output/SharpAdbHelper.apk。签名使用脚本自动生成的调试密钥（密码 123456），仅供个人使用。

目录结构
- Sharp_TV_ADB_Helper_v2.0.apk — 已编译签名、可直接安装的 APK
- AndroidManifest.xml — 应用清单（minSdk 14 / targetSdk 23）
- src/com/sharp/adbhelper/MainActivity.java — 全部源码
- build.sh — 命令行构建脚本

免责声明

本工具仅用于用户自己的电视开启调试功能。修改系统设置存在风险，请谨慎操作。请遵守当地法律法规，勿用于非法用途。
