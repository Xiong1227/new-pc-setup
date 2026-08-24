# 03 · 数据库

存放数据库图形化客户端安装包，用于连接、查询、导入导出与结构管理。

## 建议归档

| 软件 | 说明 | 获取参考 |
|------|------|----------|
| **Navicat**（系列） | 多数据库统一 GUI，覆盖 MySQL / PostgreSQL / SQL Server / Redis 等常见场景 | [Navicat 官网](https://www.navicat.com.cn/) |
| DBeaver / DataGrip 等 | 开源或 IDE 系替代方案，按许可证与习惯选用 | 各官方站点 |

## 安装要点（Navicat）

1. 按目标数据库类型选择对应产品（Premium / for MySQL 等），避免装错版本。
2. 首次连接前确认：主机、端口、账号、是否 SSL、是否需 SSH 隧道。
3. 公司环境注意：连接串、密码、许可证文件不要提交到公开仓库。

## 安装后验证

- 能成功新建连接并执行一条只读查询（如 `SELECT 1`）。
- 能看到目标库的表列表，说明权限与网络均正常。

## 本目录放置示例

```
03-数据库/
  navicatxxx_premium_cs_x64.exe
  README.md
```
