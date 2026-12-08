# 越境 ERP（VivaHome ERP）

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **日本語** · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

カタログ、注文、調達、倉庫、FBA、財務向けの越境 E コマース ERP

商品、注文、調達、倉庫、FBA 入荷、物流、利益をカバーする越境 E コマース ERP。UI は簡体字中国語の企業バックオフィスです。

*経営概要 / Dashboard*

*商品 SKU / Product SKUs*

*注文 / Orders*

*財務利益 / Finance / profit*

- ダッシュボード：売上、注文、マージン、広告、在庫アラート、未処理。
- カタログ：SKU / SPU / MSKU の対応とバンドル。
- 注文：レビュー、出荷、アフターサービス、結合 / 分割。調達計画と部分入荷。
- 倉庫在庫、FBA 出荷、物流、利益。
- グループ化されたサイドバー、複数タブ、密な表、詳細ドロワー。

- フロントエンド：TypeScript + Vite（`web`）
- バックエンド：TypeScript（`server`、tsx で起動）

ソースはリポジトリのルートにあります。本リポジトリにインストーラーは含まれません。パスはリポジトリルートからの相対です（古いメモの `/workspace/erp` 接頭辞は無視してください）。

```bash
cd server && npm install
cd ../web && npm install && npm run build    # 出力は web/dist

```

## スクリーンショット

![ダッシュボード](screenshots/02-dashboard.png)

*ダッシュボード*

![製品 SKU](screenshots/03-products-sku.png)

*製品 SKU*

![注文](screenshots/04-orders.png)

*注文*

![財務 / 利益](screenshots/08-finance-profit.png)

*財務 / 利益*

## 機能

- ダッシュボード：売上、注文、粗利、広告、在庫警告、ToDo。
- カタログ：SKU / SPU / MSKU の対応とバンドル。
- 注文：レビュー、出荷、アフターサービス、結合 / 分割。調達計画と部分入荷。
- 倉庫在庫、FBA 出荷、物流、利益。
- グループ化されたサイドバー、複数タブ、密な表、詳細ドロワー。

## 動作環境

- フロントエンド：TypeScript + Vite（`web`）
- バックエンド：TypeScript（`server`、tsx で起動）

## インストール

ソースはリポジトリのルートにあります。本リポジトリにインストーラーは含まれません。パスはリポジトリのルートからの相対です（古いメモにある `/workspace/erp` 接頭辞は無視してください）。

```bash
cd server && npm install
cd ../web && npm install && npm run build    # 出力は web/dist

cd ../server
npx tsx src/seed.ts     # デモデータを投入（server/data/erp.db を再構築）
npx tsx src/index.ts    # API と静的 UI はポート 8800 を共有
```
http://localhost:8800 を開いてください。デモ口座：

| 口座 | パスワード | 役割 |
|---|---|---|
| admin | admin123 | 管理者 |
| zhangxiao / liwen | 123456 | 運用 |
| zhoucg | 123456 | 購買 |
| liucang | 123456 | 倉庫 |
| chencw | 123456 | 財務 |

## 技術スタック

- フロントエンド：TypeScript + Vite（web）
- バックエンド：TypeScript（server、tsx で起動）

## 貢献

Issue とプルリクエストを歓迎します。詳細は [CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。 [SECURITY.md](SECURITY.md) がある場合は、その手順に従ってセキュリティ問題を非公開で報告し、参加時は [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) を守ってください。

## ライセンス

このリポジトリには LICENSE ファイルがなく、ライセンスは未指定です。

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

