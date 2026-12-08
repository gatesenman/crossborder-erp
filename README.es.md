# ERP transfronterizo (VivaHome ERP)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

ERP de comercio electrónico transfronterizo para catálogo, pedidos, compras, almacén, FBA y finanzas

Un ERP de comercio electrónico transfronterizo que cubre productos, pedidos, compras, almacén, entrada FBA, logística y beneficio. La IU es un back office empresarial en chino simplificado.

*Resumen de gestión / Dashboard*

*SKU de producto / Product SKUs*

*Pedidos / Orders*

*Beneficio financiero / Finance / profit*

- Tablero: ventas, pedidos, margen, anuncios, alertas de inventario y pendientes.
- Catálogo: asignación SKU / SPU / MSKU y paquetes.
- Pedidos: revisión, envío, posventa, fusión/división; planes de compra y recepción parcial.
- Existencias de almacén, envíos FBA, logística y beneficio.
- Barra lateral agrupada, varias pestañas, tablas densas y cajones de detalle.

- Front-end: TypeScript + Vite (`web`)
- Servidor: TypeScript (`server`, arranque con tsx)

El código está en la raíz del repositorio. Este repositorio no incluye instaladores. Las rutas son relativas a la raíz del repositorio (ignore cualquier prefijo `/workspace/erp` en notas antiguas).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # salida en web/dist

```

## Capturas de pantalla

![Panel](screenshots/02-dashboard.png)

*Panel*

![SKU de productos](screenshots/03-products-sku.png)

*SKU de productos*

![Pedidos](screenshots/04-orders.png)

*Pedidos*

![Finanzas / beneficio](screenshots/08-finance-profit.png)

*Finanzas / beneficio*

## Funciones

- Panel: ventas, pedidos, margen, anuncios, alertas de inventario y tareas.
- Catálogo: correspondencia SKU / SPU / MSKU y paquetes.
- Pedidos: revisión, envío, posventa, fusión/división; planes de compra y recepción parcial.
- Existencias de almacén, envíos FBA, logística y beneficio.
- Barra lateral agrupada, varias pestañas, tablas densas y cajones de detalle.

## Requisitos

- Front-end: TypeScript + Vite (`web`)
- Back-end: TypeScript (`server`, arranque con tsx)

## Instalación

El código está en la raíz del repositorio. Este repositorio no incluye instaladores. Las rutas son relativas a la raíz del repositorio (ignore cualquier prefijo `/workspace/erp` en notas anteriores).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # salida en web/dist

cd ../server
npx tsx src/seed.ts     # carga datos de demostración (reconstruye server/data/erp.db)
npx tsx src/index.ts    # la API y la interfaz estática comparten el puerto 8800
```
Abra http://localhost:8800 . Cuentas de demostración:

| Cuenta | Contraseña | Rol |
|---|---|---|
| admin | admin123 | administrador |
| zhangxiao / liwen | 123456 | operaciones |
| zhoucg | 123456 | compras |
| liucang | 123456 | almacén |
| chencw | 123456 | finanzas |

## Stack tecnológico

- Front-end: TypeScript + Vite (web)
- Servidor: TypeScript (server, arranque con tsx)

## Contribuir

Se aceptan incidencias y solicitudes de incorporación. Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Si existe [SECURITY.md](SECURITY.md), informe los problemas de seguridad en privado según ese documento, y siga [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) al participar.

## Licencia

Este repositorio no incluye un archivo LICENSE, por lo que la licencia no está especificada.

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

