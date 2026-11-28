# DeskWeaver

DeskWeaver 是一个基于 Tauri v2 的 Windows 桌面美化软件（目前仅有壁纸引擎功能）：使用 Vue 3 + Nuxt UI 构建玻璃拟态配置界面，使用 Rust 管理配置、网络、系统托盘、日志和桌面窗口嵌入。

## 功能

- 壁纸类型：图片（森草图库 / 经典随机图）、网页；视频类型占位
- 森草支持官方与自部署站点；经典随机图支持 302 跳转与 JSON 字段解析（可分析响应选字段）
- 背景层可切换为网页：远端 http/https 站点（域名白名单 + sandbox）或本地 HTML（注入 CSP 资源白名单）
- 鼠标穿透桌面图标，或按设置允许直接与背景内容交互
- 通用设置：所有内置请求共享重试次数/间隔/超时，网页安全统一配置
- 结构化壁纸配置与默认值恢复
- Windows 注册表开机自启
- 关于页展示版本与构建类型，可从 GitHub Releases 检查更新；发现新版本时侧栏提示，自动检测可关闭
- 主窗口、背景窗口和系统托盘
- 背景窗口固定在桌面图标之后，并在 Explorer/解锁/显示变化后尝试恢复
- 前后端统一日志文件与大小轮转
- 根据系统偏好的暗色/亮色主题

壁纸嵌入依赖 Windows Explorer 的未公开 Shell 行为，支持范围和手工验证见 [`docs/testing/windows-wallpaper-matrix.md`](docs/testing/windows-wallpaper-matrix.md)。

## 技术栈

| 层 | 技术 |
|---|---|
| 桌面框架 | Tauri v2 + Rust |
| 前端 | Vue 3 + TypeScript + Vite 8 |
| UI | Nuxt UI v4 + Tailwind CSS v4 |
| 路由 | Vue Router 5 |
| 存储 | rusqlite（bundled SQLite） |
| HTTP | reqwest（blocking/rustls） |
| 类型桥接 | ts-rs（Rust → TypeScript） |

## 其他说明

姑且为闭源项目，作为自部署泛娱乐媒体项目的生态软件之一。

早期版本看这里：[壁纸软件（附调试工具）](https://app.notion.com/p/377013ef2de680758729fbb2b6131c2f?source=copy_link)
