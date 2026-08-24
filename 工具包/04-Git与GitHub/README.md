# 04 · Git 与 GitHub

存放版本控制与 GitHub 命令行工具安装包。新电脑上应尽快打通：克隆仓库、提交、推送、PR。

## 建议归档

| 软件 | 说明 | 获取参考 |
|------|------|----------|
| **Git for Windows** | `git` 命令行与 Git Bash | https://git-scm.com/download/win |
| **GitHub CLI (`gh`)** | 在终端完成 clone、PR、Issue、登录认证 | https://cli.github.com/ |
| GitHub Desktop（可选） | 图形化 Git / GitHub，降低命令行门槛 | https://desktop.github.com/ |

## 安装顺序建议

1. 安装 **Git for Windows**（勾选「加入 PATH」）。
2. 安装 **GitHub CLI**。
3. 新开终端，完成身份配置与登录。

## 安装后必做

```powershell
# 1. 基础身份（提交记录会用到）
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# 2. 验证 Git
git --version

# 3. 登录 GitHub CLI（浏览器授权）
gh auth login

# 4. 验证 gh
gh auth status
```

## 常用验证命令

```powershell
# 克隆公开仓库
gh repo clone owner/repo

# 或纯 git
git clone https://github.com/owner/repo.git
```

## 本目录放置示例

```
04-Git与GitHub/
  Git-x.y.z-64-bit.exe
  gh_x.y.z_windows_amd64.msi
  README.md
```
