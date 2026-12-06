# Cross-border ERP (VivaHome ERP)

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Cross-border e-commerce ERP for catalog, orders, purchasing, warehouse, FBA, and finance

A cross-border e-commerce ERP covering products, orders, purchasing, warehousing, FBA inbound, logistics, and profit. The UI is a Simplified-Chinese enterprise back office.

*Dashboard*

*Product SKUs*

*Orders*

*Finance / profit*

- Dashboard: sales, orders, margin, ads, inventory alerts, and todos.
- Catalog: SKU / SPU / MSKU mapping and bundles.
- Orders: review, ship, after-sales, merge/split; purchase plans and partial receiving.
- Warehouse stock, FBA shipments, logistics, and profit.
- Grouped sidebar, multi-tabs, dense tables, and detail drawers.

- Front end: TypeScript + Vite (`web`)
- Back end: TypeScript (`server`, started with tsx)

Source is at the repository root. This repository does not include installers. Paths are relative to the repository root (ignore any `/workspace/erp` prefixes in older notes).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # output in web/dist

```

## Screenshots

![Dashboard](screenshots/02-dashboard.png)

*Dashboard*

![Product SKUs](screenshots/03-products-sku.png)

*Product SKUs*

![Orders](screenshots/04-orders.png)

*Orders*

![Finance / profit](screenshots/08-finance-profit.png)

*Finance / profit*

## Features

- Dashboard: sales, orders, margin, ads, inventory alerts, and todos.
- Catalog: SKU / SPU / MSKU mapping and bundles.
- Orders: review, ship, after-sales, merge/split; purchase plans and partial receiving.
- Warehouse stock, FBA shipments, logistics, and profit.
- Grouped sidebar, multi-tabs, dense tables, and detail drawers.

## Requirements

- Front end: TypeScript + Vite (`web`)
- Back end: TypeScript (`server`, started with tsx)

## Installation

Source is at the repository root. This repository does not include installers. Paths are relative to the repository root (ignore any `/workspace/erp` prefixes in older notes).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # output in web/dist

cd ../server
npx tsx src/seed.ts     # seeds demo data (rebuilds server/data/erp.db)
npx tsx src/index.ts    # API and static UI share port 8800
```
Open http://localhost:8800 . Demo accounts:

| Account | Password | Role |
|---|---|---|
| admin | admin123 | administrator |
| zhangxiao / liwen | 123456 | operations |
| zhoucg | 123456 | purchasing |
| liucang | 123456 | warehouse |
| chencw | 123456 | finance |

## Tech stack

- Front end: TypeScript + Vite (web)
- Backend: TypeScript (server, started with tsx)

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Please report security issues privately as described in [SECURITY.md](SECURITY.md), and follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) when participating.

## Security

Please report vulnerabilities privately via [GitHub Security Advisories](https://github.com/gatesenman/crossborder-erp/security/advisories/new). Do not open public issues for security reports. See [SECURITY.md](SECURITY.md).

## License

This project is licensed under the MIT license. See the [LICENSE](LICENSE) file for details.
