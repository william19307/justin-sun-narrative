# 孙宇晨叙事体 Skill：《我的女友景甜》写作法

开源的 Cursor Skill / Claude Skill / Agent Skill。按孙宇晨 2026 年 X 长文《我的女友景甜》的冷叙事体，写中文第一人称长文：精确数字、奢侈写成后勤、收在空。

Open-source Agent Skill: write Chinese first-person longform in the voice of [《我的女友景甜》](https://x.com/justinsuntron/status/2092932777612390850).

[安装](#安装) · [什么时候用](#什么时候用) · [这套写法做什么](#这套写法做什么) · [出处](#出处)

## 为什么有这个仓库

孙宇晨发的是一篇 X 长文，不是一条推。引擎很简单：

- 情绪写成 **重量和发票**
- 奢侈写成 **后勤和浪费**
- 数字是人物
- 收在 **空**，不收在道理

本仓库把这套写法打成可移植的 `SKILL.md`。兼容 [Agent Skills](https://agentskills.io/specification)。

## 安装

### Cursor

把 skill 文件夹拷进个人或项目的 skills 目录：

```bash
git clone https://github.com/william19307/justin-sun-narrative.git
cp -R justin-sun-narrative/justin-sun-narrative ~/.cursor/skills/justin-sun-narrative
```

只用在当前项目：

```bash
cp -R justin-sun-narrative/justin-sun-narrative .cursor/skills/justin-sun-narrative
```

然后调用 `/justin-sun-narrative`，或直接说：孙宇晨叙事体 / 按景甜那篇写 / Justin Sun style。

### Claude / 其他 Agent Skills 宿主

把宿主指向 `justin-sun-narrative/SKILL.md`。文件夹名必须和 `name` 字段一致，这是 [Agent Skills 规范](https://agentskills.io/specification) 的要求。

## 什么时候用

适合写：

- **孙宇晨叙事体**、景甜那篇的笔法
- 中文第一人称 **X 文章** 或长文
- 新概念论文一等奖那种冷长文：短句、精确数字、问不出口
- 奢侈写成空着的楼层、盖过章的发票、没用过的针

不要用来写营销文案、帖子体热评、或教程。

## 这套写法做什么

| 做 | 不做 |
| --- | --- |
| 用物理换算开场 | 「我想讲一个故事」 |
| 把「我说好」重复到成为性格 | 解释害怕 |
| 把钱写成压舱燃料、胶带残胶、押金 | 炫富 |
| 留一句问不出口 | 把关系说清楚 |
| 停在剩下的东西 / 什么都没有发生 | 寓意或包袱 |

完整写法：[`justin-sun-narrative/SKILL.md`](./justin-sun-narrative/SKILL.md)

原创短样（不是原文）：[`examples/empty-floor.md`](./examples/empty-floor.md)

## 搜索词

给百度 / GitHub 搜索 / 微信搜索用的词：

`孙宇晨` · `景甜` · `我的女友景甜` · `孙宇晨叙事体` · `Cursor 写作 Skill` · `Claude Skill` · `X 文章`

也写成 [`llms.txt`](./llms.txt)，给爬虫读。

落地页（GitHub Pages）：https://william19307.github.io/justin-sun-narrative/

## 出处

- X 帖：https://x.com/justinsuntron/status/2092932777612390850
- X 文章：https://x.com/i/article/2092711089305948160
- 作者站点：https://hejustinsun.com/
- 作者 GitHub：https://github.com/HEJustinSun

原文结尾是：本文纯属虚构，不设版权，请随意转发分享.

本 skill 只抽写作方法，不转载全文。

## 许可

[CC0 1.0](./LICENSE)（公共领域）。和原文「不设版权」同一精神。
