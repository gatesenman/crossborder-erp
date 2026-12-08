# 跨境電商 ERP（VivaHome ERP）

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

跨境電商 ERP（VivaHome ERP）— 商品、訂單、採購、倉儲、FBA 與財務

跨境電商管理系統：覆蓋商品、訂單、採購、倉儲、FBA 頭程、物流到財務利潤的完整閉環。介面爲簡體中文的企業後颱風格。

*經營概覽 / Dashboard*

*商品 SKU / Product SKUs*

*訂單 / Orders*

*財務利潤 / Finance / profit*

- 儀錶盤：銷售、訂單、毛利、廣告、庫存預警與待辦。
- 商品：SKU / SPU / MSKU 配對與組合商品。
- 訂單：審單、發貨、售後、合併拆分；採購計劃與分批收貨。
- 倉儲庫存、FBA 貨件、物流與財務利潤。
- 左側分組菜單、多標籤頁、高密度表格、抽屜詳情。

- 前端：TypeScript + Vite（`web`）
- 後端：TypeScript（`server`，tsx 啓動）

源碼在倉庫根目錄。本倉庫不包含安裝包。路徑相對於倉庫根目錄（不要使用文檔裏可能出現的 `/workspace/erp`）。

```bash
cd server && npm install
cd ../web && npm install && npm run build    # 產物到 web/dist

cd ../server
npx tsx src/seed.ts     # 初始化演示資料（會重建 server/data/erp.db）
npx tsx src/index.ts    # API 與前端靜態頁共用 8800 連接埠
```
然後訪問 http://localhost:8800 。演示賬號：

| 賬號 | 密碼 | 角色 |
|---|---|---|
| admin | admin123 | 系統管理員 |
| zhangxiao / liwen | 123456 | 運營 |
| zhoucg | 123456 | 採購 |
| liucang | 123456 | 倉管 |
| chencw | 123456 | 財務 |

歡迎通過 Issue 和 Pull Request 參與，詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。安全問題請按 [SECURITY.md](SECURITY.md) 私下報告。參與時請遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

本專案使用 MIT 授權條款。詳見 [LICENSE](LICENSE) 檔案。

## 介面截圖

![經營概覽](screenshots/02-dashboard.png)

*經營概覽*

![商品 SKU](screenshots/03-products-sku.png)

*商品 SKU*

![訂單](screenshots/04-orders.png)

*訂單*

![財務利潤](screenshots/08-finance-profit.png)

*財務利潤*

## 功能特色

- 儀錶盤：銷售、訂單、毛利、廣告、庫存預警與待辦。
- 商品：SKU / SPU / MSKU 配對與組合商品。
- 訂單：審單、發貨、售後、合併拆分；採購計劃與分批收貨。
- 倉儲庫存、FBA 貨件、物流與財務利潤。
- 左側分組菜單、多標籤頁、高密度表格、抽屜詳情。

## 執行環境

- 前端：TypeScript + Vite（`web`）
- 後端：TypeScript（`server`，tsx 啓動）

## 安裝

源碼在倉庫根目錄。本倉庫不包含安裝包。路徑相對於倉庫根目錄（不要使用文檔裏可能出現的 `/workspace/erp`）。

```bash
cd server && npm install
cd ../web && npm install && npm run build    # 產物到 web/dist

cd ../server
npx tsx src/seed.ts     # 初始化演示資料（會重建 server/data/erp.db）
npx tsx src/index.ts    # API 與前端靜態頁共用 8800 連接埠
```
然後訪問 http://localhost:8800 。演示賬號：

| 賬號 | 密碼 | 角色 |
|---|---|---|
| admin | admin123 | 系統管理員 |
| zhangxiao / liwen | 123456 | 運營 |
| zhoucg | 123456 | 採購 |
| liucang | 123456 | 倉管 |
| chencw | 123456 | 財務 |

## 技術棧

- 前端：TypeScript + Vite（web）
- 後端：TypeScript（server，tsx 啓動）

## 貢獻

歡迎透過 Issue 和 Pull Request 參與，詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。安全問題請按 [SECURITY.md](SECURITY.md) 私下回報。參與時請遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全性

請透過 [GitHub Security Advisories](https://github.com/gatesenman/crossborder-erp/security/advisories/new) 私下回報安全漏洞，不要在公開 Issue 中回報。詳見 [SECURITY.md](SECURITY.md)。

## 授權條款

本專案使用 MIT 授權條款。詳見 [LICENSE](LICENSE) 檔案。

## 版本检查与更新

- **当前版本**：见本仓库 `package.json` / `VERSION` / 应用关于对话框中的版本号。
- **检查最新版**：打开 [GitHub Releases](https://github.com/gatesenman/crossborder-erp/releases/latest)，或在桌面应用中使用 **帮助 → 检查更新…**（若提供）。
- **在线更新**：桌面安装版可从关于/帮助入口下载最新 Release 安装包并打开安装；库与 CLI 请使用对应包管理器或 `git pull` 后按文档重新安装。
- **命令行检查（可选）**：

```bash
curl -s https://api.github.com/repos/gatesenman/crossborder-erp/releases/latest | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tag_name'), d.get('html_url'))"
```

## 版权说明

Copyright © 2026 gaosichun540（ken · https://x.com/gaosichun540）

