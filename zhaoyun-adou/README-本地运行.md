# 赵云与阿斗 · 本地运行说明

这是一个解包的微信小游戏（LayaAir 3 引擎）。原本只能在微信里跑，通过下面几个垫片文件让它在浏览器里也能玩。

## 怎么跑

需要通过本地 HTTP 服务器访问（浏览器不允许 `file://` 直接 fetch 资源）：

```bash
# 在“游戏合集”根目录执行
python3 -m http.server 8080
```

然后浏览器打开：<http://localhost:8080/zhaoyun-adou/index.html>

**建议用竖屏**：游戏是竖屏（640×1386）。桌面浏览器是横屏会拉伸。两种办法：
- Chrome 开发者工具 → 设备工具栏（Toggle device toolbar）→ 选一个手机型号（如 iPhone 12，竖屏）。
- 或把浏览器窗口拉成竖长条。

## 文件说明

| 文件 | 作用 |
|---|---|
| `index.html` | 合集内入口。设 `window.GameGlobal = window`，手机端铺满可见视口，并按序加载下面几个脚本。 |
| `wx-shim.js` | **核心**。把 `wx.*`（微信 API）映射到浏览器 API（`localStorage` 本地存档等），并阻止原小游戏排行榜与服务端结算接口。 |
| `mini-game-loader.js` | 提供 `define` / `require` 模块加载器（解包后的 game.js 用微信运行时的模块系统）。 |
| `laya-interceptor.js` | 在 `window.Laya` 赋值瞬间修补：令 `Laya.Browser.onWXMiniGame=true`、恢复画布原型链、删除 adapter 挂的伪造 addEventListener。 |
| `input-fix.js` | 输入修复。adapter 把主画布的 addEventListener 换成了伪造版本，Laya 监听收不到真实事件；这里在 InputManager 就绪后用真实 EventTarget API 直接挂鼠标/触摸监听。 |
| `unlock-features.js` | 开箱直解锁道具商店/武器背包，并隐藏纯单机版不适用的排行榜入口。 |
| `game.js` | 原始解包文件（含 weapp-adapter + Laya 引擎 + 游戏逻辑，单文件 5.6MB），未改动。 |

## 已知情况

- ✅ 纯单机零后端运行，打开即玩，进度自动保存在浏览器 `localStorage`。
- ✅ 启动、加载、主菜单、武器/商店等界面都能渲染，鼠标/触摸输入正常（已验证 Laya 能收到 CLICK 事件）。
- ⚠️ 原小游戏的在线排行榜、随机匹配与好友联机均已移除/禁用。
- ⚠️ `share_v2.json` 被 CDN 的 CORS 拦截时会使用本地默认配置。
- 桌面端用鼠标点；触屏设备用触摸。鼠标会自动映射成单点触摸。
- 安卓 Chrome 可在游戏「设置」里打开「全屏模式」；浏览器要求全屏必须由用户点击触发，因此需要点设置里的开关。

## 原理简述

微信小游戏运行时提供：`wx.*` API、`GameGlobal` 全局、`define/require` 模块系统。
解包后的 `game.js` 把 weapp-adapter（把浏览器 API 桥接到 wx）+ Laya 引擎 + 游戏逻辑全打在一个文件里。
所以只要在浏览器里补上 `wx`（指向浏览器 API）和 `define/require`，并处理几处 adapter 对 DOM 的破坏（伪造 document.body、伪造 addEventListener），就能形成闭环跑起来。
