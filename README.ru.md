# Трансграничная ERP (VivaHome ERP)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · **Русский**

Трансграничная ERP электронной коммерции для каталога, заказов, закупок, склада, FBA и финансов

Трансграничная ERP электронной коммерции, охватывающая товары, заказы, закупки, склад, приём FBA, логистику и прибыль. Интерфейс — корпоративный бэк-офис на упрощённом китайском.

*Обзор деятельности / Dashboard*

*SKU товаров / Product SKUs*

*Заказы / Orders*

*Финансовая прибыль / Finance / profit*

- Панель: продажи, заказы, маржа, реклама, оповещения о запасах и задачи.
- Каталог: сопоставление SKU / SPU / MSKU и комплекты.
- Заказы: проверка, отгрузка, послепродажное обслуживание, объединение/разделение; планы закупок и частичный приём.
- Складские запасы, отгрузки FBA, логистика и прибыль.
- Сгруппированная боковая панель, несколько вкладок, плотные таблицы и ящики подробностей.

- Интерфейс: TypeScript + Vite (`web`)
- Сервер: TypeScript (`server`, запуск через tsx)

Исходный код в корне репозитория. В этом репозитории установщиков нет. Пути относительны к корню репозитория (игнорируйте префиксы `/workspace/erp` в старых заметках).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # вывод в web/dist

```

## Снимки экрана

![Панель](screenshots/02-dashboard.png)

*Панель*

![SKU товаров](screenshots/03-products-sku.png)

*SKU товаров*

![Заказы](screenshots/04-orders.png)

*Заказы*

![Финансы / прибыль](screenshots/08-finance-profit.png)

*Финансы / прибыль*

## Возможности

- Панель: продажи, заказы, маржа, реклама, оповещения о запасах и дела.
- Каталог: соответствие SKU / SPU / MSKU и комплекты.
- Заказы: проверка, отгрузка, послепродажное обслуживание, объединение/разделение; планы закупок и частичный приём.
- Складские запасы, отгрузки FBA, логистика и прибыль.
- Сгруппированная боковая панель, несколько вкладок, плотные таблицы и ящики подробностей.

## Требования

- Интерфейс: TypeScript + Vite (`web`)
- Серверная часть: TypeScript (`server`, запуск через tsx)

## Установка

Исходный код в корне репозитория. В этом репозитории установщиков нет. Пути относительны корня репозитория (игнорируйте любые префиксы `/workspace/erp` в старых заметках).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # вывод в web/dist

cd ../server
npx tsx src/seed.ts     # загружает демонстрационные данные (пересобирает server/data/erp.db)
npx tsx src/index.ts    # API и статическая оболочка делят порт 8800
```
Откройте http://localhost:8800 . Демонстрационные учётные записи:

| Учётная запись | Пароль | Роль |
|---|---|---|
| admin | admin123 | администратор |
| zhangxiao / liwen | 123456 | операции |
| zhoucg | 123456 | закупки |
| liucang | 123456 | склад |
| chencw | 123456 | финансы |

## Технологии

- Интерфейс: TypeScript + Vite (web)
- Сервер: TypeScript (server, запуск через tsx)

## Участие

Приветствуются обращения и запросы на слияние. См. [CONTRIBUTING.md](CONTRIBUTING.md). Если есть [SECURITY.md](SECURITY.md), сообщайте о проблемах безопасности конфиденциально по описанной там процедуре и соблюдайте [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Лицензия

В этом репозитории нет файла LICENSE, поэтому лицензия не указана.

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

