# ERP transfrontalier (VivaHome ERP)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

ERP de commerce électronique transfrontalier pour le catalogue, les commandes, les achats, l'entrepôt, FBA et les finances

Un ERP de commerce électronique transfrontalier couvrant les produits, les commandes, les achats, l'entrepôt, l'entrée FBA, la logistique et le bénéfice. L'IU est un back-office d'entreprise en chinois simplifié.

*Aperçu de gestion / Dashboard*

*SKU produit / Product SKUs*

*Commandes / Orders*

*Bénéfice financier / Finance / profit*

- Tableau de bord : ventes, commandes, marge, publicités, alertes de stock et tâches.
- Catalogue : correspondance SKU / SPU / MSKU et lots.
- Commandes : relecture, expédition, après-vente, fusion/division ; plans d'achat et réception partielle.
- Stock d'entrepôt, expéditions FBA, logistique et bénéfice.
- Barre latérale groupée, plusieurs onglets, tableaux denses et tiroirs de détail.

- Front-end : TypeScript + Vite (`web`)
- Serveur : TypeScript (`server`, démarrage avec tsx)

Les sources sont à la racine du dépôt. Ce dépôt ne contient pas d'installeurs. Les chemins sont relatifs à la racine du dépôt (ignorez tout préfixe `/workspace/erp` dans des notes plus anciennes).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # sortie dans web/dist

```

## Captures d'écran

![Tableau de bord](screenshots/02-dashboard.png)

*Tableau de bord*

![SKU de produits](screenshots/03-products-sku.png)

*SKU de produits*

![Commandes](screenshots/04-orders.png)

*Commandes*

![Finance / bénéfice](screenshots/08-finance-profit.png)

*Finance / bénéfice*

## Fonctionnalités

- Tableau de bord : ventes, commandes, marge, publicités, alertes de stock et tâches.
- Catalogue : correspondance SKU / SPU / MSKU et lots.
- Commandes : relecture, expédition, après-vente, fusion/division ; plans d'achat et réception partielle.
- Stock d'entrepôt, expéditions FBA, logistique et bénéfice.
- Barre latérale groupée, onglets multiples, tableaux denses et tiroirs de détail.

## Prérequis

- Front-end : TypeScript + Vite (`web`)
- Back-end : TypeScript (`server`, démarrage avec tsx)

## Installation

Les sources sont à la racine du dépôt. Ce dépôt ne contient pas d'installeurs. Les chemins sont relatifs à la racine du dépôt (ignorez tout préfixe `/workspace/erp` dans d'anciennes notes).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # sortie dans web/dist

cd ../server
npx tsx src/seed.ts     # charge des données de démonstration (reconstruit server/data/erp.db)
npx tsx src/index.ts    # l'API et l'interface statique partagent le port 8800
```
Ouvrez http://localhost:8800 . Comptes de démonstration :

| Compte | Mot de passe | Rôle |
|---|---|---|
| admin | admin123 | administrateur |
| zhangxiao / liwen | 123456 | opérations |
| zhoucg | 123456 | achats |
| liucang | 123456 | entrepôt |
| chencw | 123456 | finances |

## Pile technique

- Front-end : TypeScript + Vite (web)
- Serveur : TypeScript (server, démarrage avec tsx)

## Contribution

Les issues et les pull requests sont les bienvenues. Voir [CONTRIBUTING.md](CONTRIBUTING.md). Si [SECURITY.md](SECURITY.md) existe, signalez les problèmes de sécurité en privé selon ce document, et respectez [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) lorsque vous participez.

## Licence

Ce dépôt n'inclut pas de fichier LICENSE ; la licence n'est donc pas spécifiée.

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

