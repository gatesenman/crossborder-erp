# 跨境电商 ERP（VivaHome ERP）

[English](README.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

跨境电商 ERP（VivaHome ERP）— 商品、订单、采购、仓储、FBA 与财务

跨境电商管理系统：覆盖商品、订单、采购、仓储、FBA 头程、物流到财务利润的完整闭环。界面为简体中文的企业后台风格。

*经营概览 / Dashboard*

*商品 SKU / Product SKUs*

*订单 / Orders*

*财务利润 / Finance / profit*

- 仪表盘：销售、订单、毛利、广告、库存预警与待办。
- 商品：SKU / SPU / MSKU 配对与组合商品。
- 订单：审单、发货、售后、合并拆分；采购计划与分批收货。
- 仓储库存、FBA 货件、物流与财务利润。
- 左侧分组菜单、多标签页、高密度表格、抽屉详情。

- 前端：TypeScript + Vite（`web`）
- 后端：TypeScript（`server`，tsx 启动）

源码在仓库根目录。本仓库不包含安装包。路径相对于仓库根目录（不要使用文档里可能出现的 `/workspace/erp`）。

```bash
cd server && npm install
cd ../web && npm install && npm run build    # 产物到 web/dist

cd ../server
npx tsx src/seed.ts     # 初始化演示数据（会重建 server/data/erp.db）
npx tsx src/index.ts    # API 与前端静态页共用 8800 端口
```
然后访问 http://localhost:8800 。演示账号：

| 账号 | 密码 | 角色 |
|---|---|---|
| admin | admin123 | 系统管理员 |
| zhangxiao / liwen | 123456 | 运营 |
| zhoucg | 123456 | 采购 |
| liucang | 123456 | 仓管 |
| chencw | 123456 | 财务 |

欢迎通过 Issue 和 Pull Request 参与，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请按 [SECURITY.md](SECURITY.md) 私下报告。参与时请遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

本项目使用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

## 界面截图

![经营概览](screenshots/02-dashboard.png)

*经营概览*

![商品 SKU](screenshots/03-products-sku.png)

*商品 SKU*

![订单](screenshots/04-orders.png)

*订单*

![财务利润](screenshots/08-finance-profit.png)

*财务利润*

## 功能特性

- 仪表盘：销售、订单、毛利、广告、库存预警与待办。
- 商品：SKU / SPU / MSKU 配对与组合商品。
- 订单：审单、发货、售后、合并拆分；采购计划与分批收货。
- 仓储库存、FBA 货件、物流与财务利润。
- 左侧分组菜单、多标签页、高密度表格、抽屉详情。

## 运行环境

- 前端：TypeScript + Vite（`web`）
- 后端：TypeScript（`server`，tsx 启动）

## 安装

源码在仓库根目录。本仓库不包含安装包。路径相对于仓库根目录（不要使用文档里可能出现的 `/workspace/erp`）。

```bash
cd server && npm install
cd ../web && npm install && npm run build    # 产物到 web/dist

cd ../server
npx tsx src/seed.ts     # 初始化演示数据（会重建 server/data/erp.db）
npx tsx src/index.ts    # API 与前端静态页共用 8800 端口
```
然后访问 http://localhost:8800 。演示账号：

| 账号 | 密码 | 角色 |
|---|---|---|
| admin | admin123 | 系统管理员 |
| zhangxiao / liwen | 123456 | 运营 |
| zhoucg | 123456 | 采购 |
| liucang | 123456 | 仓管 |
| chencw | 123456 | 财务 |

## 技术栈

- 前端：TypeScript + Vite（web）
- 后端：TypeScript（server，tsx 启动）

## 贡献

欢迎通过 Issue 和 Pull Request 参与，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请按 [SECURITY.md](SECURITY.md) 私下报告。参与时请遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全

请通过 [GitHub Security Advisories](https://github.com/gatesenman/crossborder-erp/security/advisories/new) 私下报告安全漏洞，不要在公开 Issue 中报告。详见 [SECURITY.md](SECURITY.md)。

## 许可证

本项目使用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。
