# Skills 中心库

这里是通用 Skill 中心总库：汇集来自各个仓库的技能，也收纳自创与 DIY 融合的成果，统一存放与维护。

这是所有 Skill 的总库，可直接修改并推送（push）。

> **【维护本仓库必读】** 凡向本库新增、引入、改写、拆分、合并或清理任何技能与规范文档前，必先阅读专属自指维护技能：[skill-repo-maintenance](./skill-repo-maintenance/SKILL.md)（包含外部技能引入流程、自研技能编写铁律与收尾核查清单）。

## 用法

不必拉取全部，用「稀疏检出」按需只拉需要的 Skill，其余不下载。改动后可照常提交、推送。

## 修改原则

Skill 下的内容只做正式改进：临时或试验性的东西一律不放，只有明确要改进时才修改。完整维护与新增流程统一见 [skill-repo-maintenance](./skill-repo-maintenance/SKILL.md)。

## 忽略规范

仓库根 `.gitignore` 管全局通用忽略；每个 Skill 目录下各有一个子 `.gitignore`，只管自己特有的产物。

## 来源与许可

各技能的来源仓库与协议见 [SOURCES.md](./SOURCES.md)。

## 技能索引

每条明细见其目录下的 README 或 `SKILL.md`。

- **skill-repo-maintenance**：【维护本仓库必读】本 Skill 中心库的自指维护技能（外部技能引入指南 + 自研技能编写与维护规范）。
- **browser-interaction**：浏览器交互（Chrome DevTools / Playwright）。
- **frontend-automated-testing**：前端代码级自动测试（通用搭法；含「源码拆分 / 重构期特征锁定」用法）。
- **search**：网页搜索与内容提取技能集（汇聚 `anysearch` 与 `tavily` 两套搜索/提取工具）。
- **ui-design**：前端界面审美与 UI/UX 设计技能集（汇聚 `taste-skill` 12 个审美技能与 `ui-ux-pro-max` 7 个设计智能技能，均为 MIT）。

未来新增 Skill 请在此追加一条，明细写进该技能自己的 README。
