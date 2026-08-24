# new-pc-setup

Windows 新电脑快速上手方案：硬件自检、目录规范、开发环境、代理、Git / GitHub CLI，以及常用工具的离线归档结构。

## 仓库内容

| 路径 | 说明 |
|------|------|
| [新电脑快速上手手册.md](./新电脑快速上手手册.md) | 主文档：从零配置一台 Windows 开发机 |
| [工具包/](./工具包/) | 安装包分类目录 + 各工具说明（安装包本地自备，不进 Git） |

## 快速开始

```powershell
gh repo clone Xiong1227/new-pc-setup
# 或：git clone https://github.com/Xiong1227/new-pc-setup.git
```

打开 `新电脑快速上手手册.md`，按阶段执行即可。

## 设计约定

- **手册可公开复用**：步骤面向通用 Windows 开发场景，不绑定个人习惯表述。
- **安装包本地归档**：`工具包/` 只保留分类与 README；`.exe` / `.msi` 等由 `.gitignore` 排除，换机时自行拷贝。
- **先目录、后软件**：先定 `WorkStation` / `Tools` / `Archive` / `Temp`，再安装工具链。

## 许可证与合规

使用代理、商业软件时请遵守当地法律、公司制度及各软件许可协议。勿将订阅链接、密钥、密码提交到本仓库。
