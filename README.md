# Skills 中心库

这里是通用 Skill 中心总库：汇集来自各个仓库的技能，也收纳自创与 DIY 融合的成果，统一存放与维护。

这是所有 Skill 的总库，可直接修改并推送（push）。

> **【维护本仓库必读】** 凡向本库新增、引入、改写、拆分、合并或清理任何技能与规范文档前，必先阅读专属自指维护技能：[this-skill-repo-maintenance](./this-skill-repo-maintenance/SKILL.md)（包含外部技能引入流程、全库通用技能编写铁律与收尾核查清单）。

## 用法

不必拉取全部，用「稀疏检出」按需只拉需要的 Skill，其余不下载。改动后可照常提交、推送。

## 修改原则

Skill 下的内容只做正式改进：临时或试验性的东西一律不放，只有明确要改进时才修改。完整维护与新增流程统一见 [this-skill-repo-maintenance](./this-skill-repo-maintenance/SKILL.md)。

## 忽略规范

仓库根 `.gitignore` 管全局通用忽略；每个 Skill 目录下各有一个子 `.gitignore`，只管自己特有的产物。

## 来源与许可

各技能的来源仓库与协议见 [SOURCES.md](./SOURCES.md)。

## 技能索引

每条明细见其目录下的 README 或 `SKILL.md`。

- **[this-skill-repo-maintenance](./this-skill-repo-maintenance/SKILL.md)**：【维护本仓库必读】本 Skill 中心库的自指维护技能（外部技能引入指南 + 全库通用技能编写与维护规范）。
- **[browser-interaction](./browser-interaction/SKILL.md)**：浏览器操控自动化与专项前端诊断（命令行/脚本交互、无障碍、Cookie、LCP 与内存泄漏排查）。
- **[frontend-automated-testing](./frontend-automated-testing/README.md)**：前端代码级自动测试（通用搭法；含「源码拆分 / 重构期特征锁定」用法）。
- **[search](./search/SKILL.md)**：供应商无关的通用网络检索与内容获取技能集（检索、上下文隔离筛选、正文提取、站点测绘爬取、深度调研）。
- **[ui-design](./ui-design/SKILL.md)**：UI/UX 与前端视觉设计技能集（设计系统与智能检索、视觉美学流派与页面改版、品牌物料与参考设计生图）。
- **[Git与环境纪律](./Git与环境纪律/SKILL.md)**：Git 分支与 PR 流程、换行锁、依赖隔离及宿主机环境安全与可逆删除红线。
- **[代码规范](./代码规范/SKILL.md)**：代码标准化、控制流、单一事实源、单文件体量上限、去硬编码与自动治理上位原则。
- **[反模式收录](./反模式收录/SKILL.md)**：跨层面真实反模式收录与状态刷新四层定位框架。
- **[发布与部署体系](./发布与部署体系/SKILL.md)**：三层自包含云端发布、静态索引托管、版本号分流与 Docker 容器部署规范。
- **[多分支并行开发体系](./多分支并行开发体系/SKILL.md)**：`xxx-dev-space` 多分支并行开发空间布局、主仓只读快进与多实例启动防撞规范。
- **[开发思维与方法论](./开发思维与方法论/SKILL.md)**：根系涌现哲学、任务推进停损、倒金字塔治理投入、语义锁定与去项目化提纯复核。
- **[文档体系](./文档体系/SKILL.md)**：三层文档归属、一跳直达目录、`edm` 无状态门禁与 Fork 外来仓入库规范。
- **[模板与仓库底座](./模板与仓库底座/SKILL.md)**：分层活模板选型叠加、模板三段式版本印记与 `eucli-run.json` 统一仓库动作清单。
- **[程序设计规范](./程序设计规范/SKILL.md)**：独立软件单元对外契约、CLI/服务端、数据落点与旧版兼容、判活超时、状态主权与 UI 规范。
- **[验证体系](./验证体系/SKILL.md)**：测试验证总入口、全量原石与可运行引导范式、测试数据生成器、云端 CI 路由、TDD 与代码治理清单。

未来新增 Skill 请在此追加一条，明细写进该技能自己的 `README.md` 或 `SKILL.md`。
