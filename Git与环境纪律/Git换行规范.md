---
title: "Git 换行规范"
description: "【新建仓库、入库外来仓或托管字节指纹资产时读】全仓 LF + Windows 脚本 CRLF 及指纹资产目录 -text 锁；活模板：eucli-repo-base。"
tags: ["工程准则", "Git"]
source_note_id: "20261005230646492"
---

## 核心要求

仓库根目录统一配置 `.gitattributes` 锁定换行策略，消除各机 `core.autocrlf` 差异引发的无效 Diff、Windows 脚本执行故障与跨环境字节漂移：
- **仓库默认策略**：全仓文本统一锁定 `LF`，仅 Windows 脚本（`.cmd` / `.bat` / `.ps1` / `.vbs`）显式锁定 `CRLF`；新建仓与外来仓入库（[外来仓库入库与维护规范](../开发文档体系/外来仓库入库与维护规范.md)）均须第一时间落盘。
- **字节指纹资产特例**：对要求逐字节确定性校验（文件大小、SHA-256 指纹）的第三方随包内容或发布资产子目录，在该子目录内单独放置局部 `.gitattributes` 写入 `* -text` 锁定原始字节；检出后指纹不一致即判损坏拒放行。

## 活模板落位（唯一配置事实源）

标准根目录 `.gitattributes` 模板直接取用 **[eucli-projects/eucli-repo-base](https://github.com/eucli-projects/eucli-repo-base)**，不在此手工抄录规则细则。

> Git 操作授权约束见 [Git 操作规范](./Git操作规范.md)。
