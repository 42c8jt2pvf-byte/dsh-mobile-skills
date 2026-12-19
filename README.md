# DSH Mobile Skills

手机 APP 操作技能库 —— 给 **DSH Go / 弱模型 / 模拟器自动化** 用。

设计原则：**索引常驻、正文按需、命中即用**。模型先读 `index.json`，命中才拉取对应 `skills/<name>/SKILL.md`，不把整库塞进上下文。

## 用法

1. 读 `index.json`，按 `app_package` 或 `capabilities` 找目标技能。
2. 拉取 `skills/<name>/SKILL.md`，按 `§0 先确认目标` 选分支。
3. 每步操作后读屏确认；涉及钱的操作必须停下等用户确认。
4. 跑通新 APP 后回写技能，并在 `index.json` 加一行。

## 结构

```
index.json                  技能索引（常驻）
skills/app-ops/SKILL.md     入口：先读索引，再按需加载
skills/common/SKILL.md      通用操作层：状态分类 / 弹窗 / 停止条件
skills/<app>/SKILL.md       单 APP 手册
skills/_template/SKILL.md   新建手册的模板
```

## 信任等级

| 字段 | 含义 |
| :--- | :--- |
| `trust: verified` | 真机跑通过，带 `verified_at` |
| `trust: unverified` | 规则来自平台通用逻辑或官方文档，未真机验证 |
| `status: draft` | 草稿，`待实测` 清单未填 |

**草稿技能不要当已验证用。**

## 通道

| 场景 | 用 |
| :--- | :--- |
| DSH Go / 无障碍宿主 | `mcp__phone__{open,screen,tap,scroll,tap_xy,text,key}` |
| 模拟器 / 真机 / 需要 shell | ADB（`adb shell input` / `uiautomator dump`） |

## 来源与许可

本库的 schema 借鉴了 [android-agent](https://github.com/ghost-in-the-droid/android-agent)（MIT）的 `skill-schema-v2`，见 [NOTICE](NOTICE)。

代码与文本：Apache-2.0，见 [LICENSE](LICENSE)。
