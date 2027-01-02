清册（Tidybook）0.4.0：换了新版面，该在应用里做完的事都能在应用里做完。

- 版面重做：拼块铺满窗口，空间、内存、电池、网络一眼看全
- 需要管理员权限的事可以直接在应用里输密码：清理系统文件、卸载、维护
- 更新：看哪些应用有新版本，能直接更新的就地更新，旧版进废纸篓
- 启动项：看有什么会自己打开，随时关掉或打开
- 菜单栏：不开窗口也能看空间和状态。关掉窗口后应用会留在菜单栏，不想要可以在「设置」里关
- 风扇与电池：可以让风扇转快一些，给充电设上限（要看那台 Mac 有没有）
- 项目文件：可以逐个勾选，空文件夹单独列出
- 卸载：可以选择不进废纸篓，直接删除。每次默认关闭，删除前会提醒不能恢复

**安装**：下载 `Tidybook-0.4.0.dmg`，打开后把 Tidybook 拖进「应用程序」，替换旧版。已用 Developer ID 签名并经过苹果公证。需要 macOS 12 或更新，同时包含苹果芯片和 Intel 版本。

做维护时，系统可能会问能不能让清册控制「系统事件」，那是为了查看登录项。不想给，可以在「选择任务」里关掉这一项。

**已知范围**：只在 macOS 15 的苹果芯片虚拟机上实际运行过，Intel 和 macOS 12 至 14 还没有。风扇和充电上限还没有在带风扇、带电池的真机上试过。

---

Tidybook 0.4.0 has a new layout and does everything inside the app, asking for an administrator's password when it is needed. New: updates for other apps, startup items, a menu bar item, fan speed and a charge limit. Signed with Developer ID and notarized by Apple. macOS 12 or later, Apple silicon and Intel; so far it has only been run on macOS 15 on virtual Apple silicon Macs, so fans and the charge limit are untested on real hardware.

GPL-3.0. It drives the Mole command line tool in this repository and is not affiliated with the Mole project.
