清册（Tidybook）0.3.0：清什么、留什么，可以自己勾。

- 项目文件：可以逐个勾选，只清勾上的。确认之后新出现的文件夹不会被带走
- 项目文件：空文件夹单独列出，默认不勾
- 卸载：可以选择不进废纸篓，直接删除。每次默认关闭，删除前会提醒不能恢复
- 概览：多了显卡温度，电池的最大容量、温度、充放电功率和充电器功率（要看那台 Mac 提供哪些）
- 修复：大数字滚动时，开头可能闪过一个负数

**安装**：下载 `Tidybook-0.3.0.dmg`，打开后把 Tidybook 拖进「应用程序」，替换旧版。已用 Developer ID 签名并经过苹果公证。需要 macOS 12 或更新，同时包含苹果芯片和 Intel 版本。

做维护时，系统可能会问能不能让清册控制「系统事件」，那是为了查看登录项。不想给，可以在「选择任务」里关掉这一项。

**已知范围**：只在 macOS 15 的苹果芯片机器上实际运行过，Intel 和 macOS 12 至 14 还没有。

---

Tidybook 0.3.0 lets you pick which project folders to clean, lists empty ones, can uninstall without the Trash, and shows more temperature and battery readings. Signed with Developer ID and notarized by Apple. macOS 12 or later, Apple silicon and Intel; so far it has only been run on macOS 15 on Apple silicon.

GPL-3.0. It drives the Mole command line tool in this repository and is not affiliated with the Mole project.
