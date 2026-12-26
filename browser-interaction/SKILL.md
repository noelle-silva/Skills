---
name: browser-interaction
description: "【需要命令行操控浏览器、执行端到端网页交互与截图验证，或排查无障碍（a11y）、Cookie/认证会话、LCP 首屏加载性能与 JS/Node 内存泄漏问题时必读】浏览器操控执行与专项前端诊断技能总入口。"
---

# 浏览器交互与前端诊断

本技能按能力划分为**浏览器操控自动化（`automation/`）**与**专项前端调试诊断（`debugging/`）**两类。按任务意图直读对应子技能的 `SKILL.md`，需要细节再读其 `references/`。

## 一、浏览器操控与自动化（`automation/`）

| 能力子技能 | 干嘛的 | 什么时候用 |
| --- | --- | --- |
| [Chrome DevTools 命令行操控](./automation/chrome-devtools-cli/SKILL.md) | 通过 Chrome DevTools 协议命令行驱动浏览器、检查网络/控制台/DOM 与抓拍状态 | 需连接或操控 Chrome DevTools 进行深度页面检查与脚本化操作时 |
| [Playwright 交互命令行](./automation/playwright-cli/SKILL.md) | 轻量交互式命令行操控浏览器、保存会话态、录屏追踪、拦截请求与生成测试 | 快速交互式操作网页、记录操作轨迹或做轻量自动化检查时 |
| [Playwright 脚本自动化](./automation/playwright-script/SKILL.md) | 自动探测本地开发服务器并编写可复用脚本，执行多视口截图、登录流程与功能验证 | 需要完整可复用脚本批量跑端到端验证或复杂页面交互时 |

## 二、专项前端诊断与性能调优（`debugging/`）

| 能力子技能 | 干嘛的 | 什么时候用 |
| --- | --- | --- |
| [无障碍（a11y）审计与修复](./debugging/a11y-debugging/SKILL.md) | 按语义 HTML、ARIA、焦点管理、键盘导航与对比度标准审计并修复页面无障碍问题 | 排查键盘不可达、读屏标签缺失、对比度不合规或做 a11y 专项体检时 |
| [Cookie 与认证会话排障](./debugging/cookie-debugging/SKILL.md) | 诊断 Cookie 丢失、跨域 SameSite/Secure 属性异常、登录态失效与隐私合规问题 | 排查登录掉线、鉴权 Cookie 未携带或第三方 Cookie 拦截时 |
| [LCP 首屏性能定位与优化](./debugging/debug-optimize-lcp/SKILL.md) | 拆解最大内容绘制（LCP）四个子阶段，定位资源阻塞、渲染延迟与图片加载瓶颈 | 排查首屏慢、LCP 指标偏高或做核心 Web 性能指标优化时 |
| [内存泄漏诊断与修复](./debugging/memory-leak-debugging/SKILL.md) | 通过堆快照对比与引用链追踪定位浏览器或 Node.js 内存持续上涨与 OOM 根因 | 排查页面越用越卡、内存持续泄漏或进程 OOM 崩溃时 |
