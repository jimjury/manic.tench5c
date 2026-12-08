# 技术环境与工具背景（已脱敏）

## Windows 与开发
- 主要桌面环境为 Windows 10/11。
- 常用开发工作包括 GitHub、Python、Conda、PyTorch、VS Code、Codex/AI 辅助开发和命令行。
- ESP32 项目使用 ESP-IDF 5.5.x 系列；精确 patch 版本应以当前工程工具链为准。
- 用户有 Windows EXE、网页工作台和固件烧录工具的开发/使用需求。

## Linux / 云端 / 虚拟机
- 历史环境包括 Ubuntu 24.04、Python 3.12.x、VMware 虚拟机、SSH、Tailscale 和 VS Code Remote-SSH。
- 曾配置 Python/PyTorch 用于远程训练或推理。
- 曾要求中文 Linux 学习手册，涵盖常用命令、文件/图片查看、Windows 文件互传和后台运行。
- 具体服务器 IP、用户名、密码、SSH 私钥、令牌、Tailscale 节点地址等全部排除在公开仓库之外。

## 本地科研环境
- 科研代码涉及 Python、PyTorch、CSV/Parquet、NumPy/Pandas、模型权重和可视化。
- 数据处理需保留采样频率、时间轴、列映射、单位、归一化参数和 warmup 约定。
- 不同项目环境不能默认共用依赖或模型配置；以各项目 requirements 和真实代码为准。

## 远程环境边界
本文件只记录技术类型和用途，不代表当前环境仍在线、配置仍有效或工具权限仍存在。连接和凭据由用户本地安全管理。
