---
name: testing-browser-automation
description: '使用无头/有头浏览器自动化、CDP 操作现有浏览器、处理点击等待与加载态时使用。'
---

# 自动化与浏览器操作

- 默认无头，禁止抢用户前台：不得使用 `bringToFront`、激活窗口或前台创建标签；被风控/反爬时使用离屏有头或独立桌面/虚拟机。
- 禁止使用风控/降级敏感启动参数：`--disable-blink-features=AutomationControlled`、`--enable-automation`、`--no-sandbox`、`--disable-web-security` 等；用 `connectOverCDP` 复用现有浏览器实例，不使用新浏览器；出现“不受支持的命令行标记”警告即视为违规。
- 经 CDP 连接必须复用，严禁 `browser.close()`（会杀掉整个浏览器）；进程退出即断开。
- 所有自动化动作必须有超时（滚动、输入、按键、等待等）；等待一律条件轮询，不做固定 `sleep` 等状态；仅允许极小点击节拍下限（≤250ms）与防频控退避下限。
- 点击前等渲染稳定（同一目标连续两次坐标一致）；点击后必须校验生效（选中态、值回读），失败重新解析再点；排除零面积/不可见占位元素；不可见元素不钳制坐标，返回无位置并报错。
- 制造慢速/加载态优先使用 CDP `Network.emulateNetworkConditions`，不要用 `page.route` 延迟（经 CDP 复用实例时可能中止请求或清除登录态）。
- 长等待/轮询循环必须可中止：检查外部中止标志或目标消失，复用统一的可中止等待函数；禁止内联全局标志。
