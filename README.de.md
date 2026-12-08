# Grenzüberschreitendes ERP (VivaHome ERP)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [Português](README.pt.md) · [Русский](README.ru.md)

Grenzüberschreitendes E-Commerce-ERP für Katalog, Bestellungen, Einkauf, Lager, FBA und Finanzen

Ein grenzüberschreitendes E-Commerce-ERP für Produkte, Bestellungen, Einkauf, Lager, FBA-Eingang, Logistik und Gewinn. Die Oberfläche ist ein Unternehmens-Backoffice in vereinfachtem Chinesisch.

*Geschäftsübersicht / Dashboard*

*Produkt-SKU / Product SKUs*

*Bestellungen / Orders*

*Finanzgewinn / Finance / profit*

- Übersicht: Umsatz, Bestellungen, Marge, Anzeigen, Bestandsalarme und Aufgaben.
- Katalog: SKU- / SPU- / MSKU-Zuordnung und Bündel.
- Bestellungen: Prüfung, Versand, After-Sales, Zusammenführen/Teilen; Einkaufspläne und Teillieferung.
- Lagerbestand, FBA-Sendungen, Logistik und Gewinn.
- Gruppierte Seitenleiste, mehrere Register, dichte Tabellen und Detailschubladen.

- Front-End: TypeScript + Vite (`web`)
- Backend: TypeScript (`server`, Start mit tsx)

Der Quellcode liegt im Wurzelverzeichnis des Repositories. Dieses Repository enthält keine Installer. Pfade sind relativ zum Wurzelverzeichnis des Repositories (ignorieren Sie etwaige Präfixe `/workspace/erp` in älteren Notizen).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # Ausgabe in web/dist

```

## Screenshots

![Dashboard](screenshots/02-dashboard.png)

*Dashboard*

![Produkt-SKUs](screenshots/03-products-sku.png)

*Produkt-SKUs*

![Bestellungen](screenshots/04-orders.png)

*Bestellungen*

![Finanzen / Gewinn](screenshots/08-finance-profit.png)

*Finanzen / Gewinn*

## Funktionen

- Dashboard: Umsatz, Aufträge, Marge, Anzeigen, Bestandsalarme und Aufgaben.
- Katalog: Zuordnung SKU / SPU / MSKU und Bündel.
- Bestellungen: Prüfung, Versand, After-Sales, Zusammenführen/Teilen; Einkaufspläne und Teillieferung.
- Lagerbestand, FBA-Sendungen, Logistik und Gewinn.
- Gruppierte Seitenleiste, mehrere Tabs, dichte Tabellen und Detailschubladen.

## Voraussetzungen

- Frontend: TypeScript + Vite (`web`)
- Backend: TypeScript (`server`, Start mit tsx)

## Installation

Der Quellcode liegt im Wurzelverzeichnis des Repositories. Dieses Repository enthält keine Installer. Pfade sind relativ zum Wurzelverzeichnis des Repositories (ignorieren Sie etwaige `/workspace/erp`-Präfixe in älteren Hinweisen).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # Ausgabe in web/dist

cd ../server
npx tsx src/seed.ts     # legt Demodaten an (baut server/data/erp.db neu)
npx tsx src/index.ts    # API und statische Oberfläche teilen Port 8800
```
Öffnen Sie http://localhost:8800 . Demokonten:

| Konto | Passwort | Rolle |
|---|---|---|
| admin | admin123 | Administrator |
| zhangxiao / liwen | 123456 | Betrieb |
| zhoucg | 123456 | Einkauf |
| liucang | 123456 | Lager |
| chencw | 123456 | Finanzen |

## Technik

- Front-End: TypeScript + Vite (web)
- Backend: TypeScript (server, Start mit tsx)

## Mitwirken

Issues und Pull Requests sind willkommen. Siehe [CONTRIBUTING.md](CONTRIBUTING.md). Falls [SECURITY.md](SECURITY.md) vorhanden ist, melden Sie Sicherheitsprobleme vertraulich gemäß dieser Datei, und halten Sie sich beim Mitwirken an [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Lizenz

Dieses Repository enthält keine LICENSE-Datei; die Lizenz ist daher nicht angegeben.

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

