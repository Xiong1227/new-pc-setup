# 01 · 网络代理

存放代理客户端安装包，用于访问 GitHub、npm 国外源、AI API 等依赖外网的开发服务。

## 建议归档

| 软件 | 说明 | 获取参考 |
|------|------|----------|
| **Clash Verge**（推荐） | 基于 Clash Meta 的开源跨平台客户端，规则清晰、维护活跃 | [GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases) |
| 其他 Clash / Mihomo 系客户端 | 按团队或网络环境自行选用 | 各项目官方仓库 |

## 安装要点

1. 安装客户端后，从代理服务商后台复制 **订阅链接**，在客户端 Profiles 中导入。
2. 模式优先使用 **Rule（规则）**：国内直连、国外走代理。
3. 开启 **系统代理（System Proxy）**；需要全局接管时可再开 TUN。
4. 常见默认 HTTP 端口多为 `7890`（以客户端 General / 设置页为准）。

## 安装后验证

```powershell
curl.exe -s -o nul -w "Google: %{http_code}`n" https://www.google.com
curl.exe -s -o nul -w "GitHub: %{http_code}`n" https://github.com
```

HTTP Status 为 `200` 即表示代理可用。

## 本目录放置示例

```
01-网络代理/
  Clash.Verge_x.y.z_x64-setup.exe
  README.md
```
