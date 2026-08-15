# DeepSeek Harness 桌面版（Tauri）

把 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的 Web GUI 封装成 Windows 桌面应用：**双击即用，无需命令行**。

## 下载安装

前往 [Releases](../../releases/latest) 下载最新版安装包，双击安装即可。

启动后应用会自动：

1. 在 `127.0.0.1:3080` 拉起 `dsh web` 服务；
2. 服务就绪后打开应用窗口；
3. 关闭窗口时自动停止本次拉起的服务。

> 首次打开会引导你输入 DeepSeek API Key（存放在 `%USERPROFILE%\.dsh\.credentials.yaml`，明文保存，注意保密）。所有用户数据（设置、会话、凭据）均保存在 `%USERPROFILE%\.dsh`，与命令行版共用，互不干扰。

## 特性

- 双击即用，内置 Node.js 运行时，无需预装环境
- 单实例：重复打开会聚焦已有窗口
- 端口复用：若 3080 端口已有 DSH 服务在运行，应用直接附加复用，不重复启动，关闭窗口也不误杀已有服务
- 安装包干净：不含任何用户数据 / API Key，首次打开即为全新状态

## 环境变量（可选）

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `DSH_PORT` | `3080` | 服务端口（想多开实例或端口被占用时修改） |
| `DSH_HOST` | `127.0.0.1` | 绑定地址 |
| `DSH_HOME` | `%USERPROFILE%\.dsh` | DSH 数据目录 |

## 技术栈

- **壳**：Tauri v2 + Rust
- **运行时**：内置 Node.js + `@deepseek-ai/dsh`
- **UI**：DeepSeek Harness Web GUI（服务端渲染）

## 许可证

MIT
