# PointerLight

在 Windows 上轻按并松开一次 **Ctrl**，两圈光环会向鼠标指针收拢，再自动淡出。适合在多块屏幕、深色代码编辑器和白底文档之间切换时找回指针。

**[下载 Windows 版 PointerLight.exe](https://github.com/jeazim/PointerLight/releases/latest/download/PointerLight.exe)**　·　[查看版本记录与校验值](https://github.com/jeazim/PointerLight/releases)

## 第一次使用

1. 把 `PointerLight.exe` 保存到准备长期存放它的文件夹，双击运行。
2. 停下鼠标，单独轻按并松开 Ctrl。要再次预览，可左键点击任务栏托盘中的蓝色圆环。
3. 右键点击蓝色圆环，选择冰川蓝、紫罗兰或日落橙。找不到图标时，先展开时钟旁的隐藏图标。

## 登录时自动运行

在托盘右键菜单中勾选 **开机自启动**。下次登录当前 Windows 账号时，系统会通过启动文件夹中的快捷方式运行程序。再次点击即可取消。

如果移动了程序，先退出旧版，再从新位置启动并重新勾选。若在任务管理器里手动禁用了对应启动项，也需要在那里重新启用。

## 退出与系统设置

右键点击托盘图标，选择 **退出并恢复原设置**。如果 Windows 原先开启了按 Ctrl 定位，PointerLight 会在运行时临时关闭系统圆圈，正常退出时恢复。

程序在本机检查 Ctrl 按键状态、最近输入事件的时间和鼠标位置，用于判断轻按并绘制动画。无需联网。

适用于 Windows 11 和较新的 Windows 10，使用系统的 .NET Framework 4.x。程序在 Windows 11 上测试。请在 Releases 的 Assets 下选择 `PointerLight.exe`。
