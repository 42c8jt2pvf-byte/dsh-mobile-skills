# 手机 APP 技能索引（常驻，按需加载）

> 用法：先在这里查 app 有没有手册；有就 `read` 对应 SKILL，再动手。没有就自己探索一次，然后把手册补回来。
> 版本：2026-12-14 · 基于 Redmi K70 + DSH Go（Android，proot）实测。

| APP | 包名 | 技能文件 | 一句话能力 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| 哔哩哔哩 | `tv.danmaku.bili` | `skills/bilibili/SKILL.md` | 打开首页推荐流、上滑翻页、进全屏、回到首页 | 实测通过（2026-12-14 20:53） |
| 微信 | `com.tencent.mm` | — | 未验证 | 待建 |
| QQ | `com.tencent.mobileqq` | — | 未验证 | 待建 |

## 未命中时的流程

1. `mcp__phone__screen(image=true)` 读当前界面，拿元素编号和文本。
2. `mcp__phone__open(app="<包名>")` 打开。
3. `mcp__phone__tap` / `scroll` 按编号操作，每次操作后重新读屏确认。
4. 连续两次操作无效就停，换路径（返回键 / 搜索 / 深链）。
5. 跑通后按 `skills/_template/SKILL.md` 写手册，登记到本表。

## 全局注意

- 优先用无障碍通道（`open` / `tap` / `scroll` / `screen`），不要碰 `android_shell` 与 bash：本机 android_shell `backend:null`，proot 无沙箱后端，bash 默认权限直接 `SANDBOX_UNAVAILABLE`。
- 所有坐标是截图像素（585×1300），`tap_xy` 用截图像素，`tap` 用元素编号。
- 滑动/点击后读屏可能读到旧画面（延迟生效），隔 2–3 秒或直接 `screen` 再看一次。
