# portfolio-review · 作品集评审

> 设计作品集评审：三秒测试 → 五维打分 → P0/P1/P2 清单 → 重排顺序 → 每个项目一句话定位。

一个可安装的 **AI 技能（Agent Skill）**：`SKILL.md` + 参考文档 + 示例，适用于 DSH / Claude Code / 任何读取 `SKILL.md` 的 agent。

## 它解决什么

作品集被拒，常不是"做得不好"，而是评委 3 秒内没看到重点：第一项不够强、只有成品图没过程、版式没层级、投不同地方用同一版。

## 什么时候用

- "帮我看看作品集 / 这个项目怎么样 / 评审一下 / 打个分 / 作品集怎么改"
- 投工作室 / 保研 / 留学 / 比赛前自查

## 特性

- 五维打分：项目选择与叙事 / 过程与深度 / 视觉与版式 / 目标匹配 / 完整度与细节（各 20 分）
- 三秒测试：只读封面 + 目录 + 每页第一眼
- P0/P1/P2 问题清单（最多 3 个 P0）
- 重排顺序 + 每个项目一句话定位
- “今天只改这一件” + 完整检查清单（选品/叙事/过程/版式/细节/PDF 命名）

## 安装

```bash
# 方式 A：复制到 DSH 技能目录（目录名需为 portfolio-review）
cp -r . ~/.dsh/skills/portfolio-review
# 方式 B：用 skills CLI（如环境支持）
npx skills add 834060350/portfolio-review
```

装好后直接说触发词即可；也可以打开 `SKILL.md`，把流程/输出格式/硬规则贴给任意大模型手动使用。

## 示例

| 示例文件 | 内容 |
|---|---|
| `examples/case-01-after.md` | 3 个项目投设计工作室：55 分 → 指出"把小程序放第一、补 1 页过程、写清角色" |

## 参考与文件

```
portfolio-review/
├─ SKILL.md
├─ references/
│  └─ checklist.md
├─ examples/
├─ LICENSE
└─ README.md
```

- `references/checklist.md` — 五维锚点 + 作品集检查清单 + 常见 P0 问题

## 边界与注意

- 不编造作品内容（缺的写 `[待确认]`）；不代做
- 评呈现不评人
- 同一作品集投不同目标结论不同：先问投哪

## 相关

- 合集仓库：[834060350/ai-studio-skills](https://github.com/834060350/ai-studio-skills) —— 全部 10 个技能、工作台、演示与需求调研
- 需求来源与调研方法见合集 `docs/`

## License

MIT
