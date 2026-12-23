# Muse 主动学习 Skill（改进版 fork）

Muse 遇到卡点时先查记忆，没有适用方法就按需搜索；外部方案先审计、评分，经你确认后才安装试用。你满意的方法会记进 `memory/方法.md`，用满 5 次、改进过 2 次后提议升级为独立 skill，等你批准再处理。

本仓库 fork 自 [shuo4476-ship-it/muse-active-learning](https://github.com/shuo4476-ship-it/muse-active-learning)，在原版流程上补了实际长期运行中验证过的闸门与复盘机制。

## 与原版的差异

| 方面 | 原版 | 本 fork |
| --- | --- | --- |
| 外部方案 | 说明理由和限制、确认后使用 | 先静态审计（后门/外传/密钥/绑卡陷阱/条款），再评分，确认才装，审计后二次确认 |
| 评分 | 无 | 目标契合30/省时20/质量20/落地15/频率15，无具体步骤上限59 |
| 账号与付款 | 登录付款请用户处理 | 每次单独确认，不搞「总是允许」；注册前先查已有账号/密钥防重复 |
| 版本管理 | 无 | 外部 skill 固定 commit 复制、注明来源、不自动更新 |
| 复盘 | 记录有效方法 | 任务完复盘、踩坑记账、类似问题先翻记录、交付前实测没测明说 |
| 退役 | 无 | 常驻机制两月无产出提议退役；监控有变化才报 |
| AGENTS 片段 | 强制路由一档 | 最小/完整两档可选 |
| 范例 | 无 | 已沉淀 skill 的脱敏类型清单 |

## 安装

1. 把 `skills/muse-active-learning/` 整个文件夹复制到 Muse 的 skills 目录（固定版本，注明来源）。
2. 从 `skills/muse-active-learning/templates/AGENTS-snippet.md` 选一档（最小/完整）加进全局 `AGENTS.md`。
3. （可选）`memory/方法.md` 不存在时，把 `templates/方法.md` 复制过去作为方法库起点。

## 目录结构

```
skills/muse-active-learning/
├── SKILL.md                 # skill 本体（流程+安全闸门+复盘+升级+退役）
└── templates/
    ├── AGENTS-snippet.md    # AGENTS.md 片段（最小/完整两档可选）
    └── 方法.md               # 记忆方法库模板
```

## 致谢

原版作者 shuo4476-ship-it；思路来自 [@HoneyBiu](https://x.com/HoneyBiu) 的文章《[让Muse学会主动性学习](https://x.com/HoneyBiu/status/2129199357215793307)》。本 fork 的闸门、评分、复盘与退役机制来自长期实际运行的经验沉淀（已脱敏）。

## License

MIT
