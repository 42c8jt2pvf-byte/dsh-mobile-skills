---
name: app-ops
description: 手机 APP 操作总入口。要打开/点击/滑动/搜索/刷任何手机 APP 时先读本技能，再按同目录 INDEX.md 按需加载对应 APP 手册，不要凭记忆操作。
version: 1.0.0
trust: verified
scope: android
verified_at: 2026-12-14
---

# 手机 APP 操作总入口（按需加载）

## 铁律

1. 先读同目录 `INDEX.md`（很小）。
2. INDEX 命中 → `read` 对应 APP 的 SKILL.md，照它操作。
3. 未命中 → 按「探索流程」走一遍，跑通后写手册并登记 INDEX。
4. 不凭记忆猜界面，不跳过读屏。

## 执行通道

只用无障碍工具：`mcp__phone__open / tap / scroll / screen / tap_xy / text / key`。

禁止：`android_shell`（本机 backend:null）、`bash`（proot 无沙箱后端，默认权限直接 SANDBOX_UNAVAILABLE）。

模拟器/真机可改走 ADB（`adb shell input` / `uiautomator dump`），规则见 `../common/SKILL.md`。

## 探索流程（未命中时）

1. `screen(image=true)` 读当前界面，拿元素编号和文本。
2. `open(app="<包名>")` 打开，再 `screen` 确认。
3. `tap(<编号>)` 或用截图像素 `tap_xy(x,y)`；翻页用 `scroll(direction="up", screen="<上一次的 screen id>")`。
4. 每次操作后重新读屏。连续两次无效就停，换路径（BACK / 搜索 / 深链）。
5. 跑通后按 `_template` 写 `skills/<app>/SKILL.md`，并在 INDEX 加一行。

## 写手册要求

- 必备：包名、启动命令、首页关键元素、已验证动作序列、坑（延迟生效 / 弹窗 / 登录墙 / 权限弹窗）。
- 只写实测过的，不写猜的；每次验证更新日期与 `trust`。

## 线上索引

本库同步到 `https://42c8jt2pvf-byte.github.io/dsh-mobile-skills/index.json`。
本地已有的技能优先用本地；需要新 APP 时先查线上 `index.json`。
