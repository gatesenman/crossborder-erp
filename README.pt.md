# ERP transfronteiriço (VivaHome ERP)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Português** · [Русский](README.ru.md)

ERP de comércio eletrónico transfronteiriço para catálogo, encomendas, compras, armazém, FBA e finanças

Um ERP de comércio eletrónico transfronteiriço que cobre produtos, encomendas, compras, armazém, entrada FBA, logística e lucro. A IU é um back office empresarial em chinês simplificado.

*Visão de gestão / Dashboard*

*SKU de produto / Product SKUs*

*Encomendas / Orders*

*Lucro financeiro / Finance / profit*

- Painel: vendas, encomendas, margem, anúncios, alertas de inventário e tarefas.
- Catálogo: mapeamento SKU / SPU / MSKU e lotes.
- Encomendas: revisão, expedição, pós-venda, junção/divisão; planos de compra e receção parcial.
- Existências de armazém, expedições FBA, logística e lucro.
- Barra lateral agrupada, vários separadores, tabelas densas e gavetas de detalhe.

- Front-end: TypeScript + Vite (`web`)
- Servidor: TypeScript (`server`, arranque com tsx)

O código está na raiz do repositório. Este repositório não inclui instaladores. Os caminhos são relativos à raiz do repositório (ignore quaisquer prefixos `/workspace/erp` em notas antigas).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # saída em web/dist

```

## Capturas de ecrã

![Painel](screenshots/02-dashboard.png)

*Painel*

![SKU de produtos](screenshots/03-products-sku.png)

*SKU de produtos*

![Encomendas](screenshots/04-orders.png)

*Encomendas*

![Finanças / lucro](screenshots/08-finance-profit.png)

*Finanças / lucro*

## Funcionalidades

- Painel: vendas, encomendas, margem, anúncios, alertas de inventário e tarefas.
- Catálogo: correspondência SKU / SPU / MSKU e conjuntos.
- Encomendas: revisão, expedição, pós-venda, junção/divisão; planos de compra e receção parcial.
- Existências de armazém, envios FBA, logística e lucro.
- Barra lateral agrupada, vários separadores, tabelas densas e gavetas de detalhe.

## Requisitos

- Front-end: TypeScript + Vite (`web`)
- Back-end: TypeScript (`server`, arranque com tsx)

## Instalação

O código está na raiz do repositório. Este repositório não inclui instaladores. Os caminhos são relativos à raiz do repositório (ignore quaisquer prefixos `/workspace/erp` em notas antigas).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # saída em web/dist

cd ../server
npx tsx src/seed.ts     # carrega dados de demonstração (reconstrói server/data/erp.db)
npx tsx src/index.ts    # a API e a interface estática partilham a porta 8800
```
Abra http://localhost:8800 . Contas de demonstração:

| Conta | Palavra-passe | Papel |
|---|---|---|
| admin | admin123 | administrador |
| zhangxiao / liwen | 123456 | operações |
| zhoucg | 123456 | compras |
| liucang | 123456 | armazém |
| chencw | 123456 | finanças |

## Stack tecnológica

- Front-end: TypeScript + Vite (web)
- Servidor: TypeScript (server, arranque com tsx)

## Contribuir

Issues e pull requests são bem-vindos. Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Se existir [SECURITY.md](SECURITY.md), reporte problemas de segurança em privado conforme esse ficheiro, e siga [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) ao participar.

## Licença

Este repositório não inclui um ficheiro LICENSE, pelo que a licença não está especificada.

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

