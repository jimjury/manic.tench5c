# 其他软件与自动化项目索引

## C-Drive-Monitor
目标：追踪 Windows C 盘可用空间变化，支持过去快照对比和长期监控，定位哪些文件/文件夹增加、增加多少、路径和观察时间。
历史功能记录：手动扫描、历史快照、文件/目录增长对比、路径定位、CSV 导出、USN 辅助分析、每日 09:00 自动扫描。
重要边界：首次扫描前没有快照时，无法保证精确还原全部过去的文件变化；USN 记录可能滚动覆盖。不能把文件时间属性当成真实增长时间。真实 Windows 完整测试和 Release 状态待核实。
历史仓库：jimjury/C-Drive-Monitor-V1.0。

## AI-API-Hub
详见 projects/AI-API-Hub.md。历史文件库有 V0.1/V0.2 工程、UI 预览和测试报告。

## AA-Split / AA轻松算
详见 projects/AA-Split.md。历史文件库有 v0.9.0–v0.9.4 多个 Preview 工程、二维码账单导入、修复说明和验收报告。

## InkCardStudio
历史 AI_Memory_Archive_V2 索引记录 InkCardStudio_V1_1_Fixed_Complete.zip、修复和测试说明。当前未读取工程内容，需核实产品定位、功能、测试和发布状态后再建独立详细档案。

## ChatGPT2API Studio
历史索引记录 V1.3 ToastFix 工程、项目交接、变更日志和测试报告。账号、接口授权、服务运行和当前版本需重新核实；不公开任何 API 密钥或连接配置。

## AstrBot 插件
历史文件库包含提醒插件和股票插件的 ZIP。插件名称、版本和功能以实际源码为准；部署前核对 AstrBot 版本、依赖、权限、第三方 API 和凭据管理。

## 微信小程序
文件库存在《微信小程序通用开发规范与自动化测试SOP.md》以及 AA轻松算任务书。关键要求：WXML 语法、模块解析、Node 测试、微信开发者工具真实编译、真实页面交互、持久化、异常恢复、导出/扫描全链路测试。必须区分脚本测试与真实开发者工具/真机验收。不得未经授权上传、审核、发布或删除用户数据。

## 内容创作
详见 projects/Content-Creation.md。历史文件库有抖音图文创作工程 ZIP，尚未确认是否持续维护。

## Linux / VMware / 云端自动化
用户曾配置 Windows 与 VMware/Linux 远程开发环境，使用 Tailscale、SSH、VS Code Remote-SSH 和 Python/PyTorch 环境。另有 Ubuntu 云服务器部署和 Linux 学习手册需求。具体 IP、主机名、登录信息和连接配置不进入公开档案；需在用户自己的安全配置中维护。
