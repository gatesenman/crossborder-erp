# 국경 간 ERP(VivaHome ERP)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

카탈로그, 주문, 구매, 창고, FBA, 재무를 위한 국경 간 전자상거래 ERP

상품, 주문, 구매, 창고, FBA 입고, 물류, 이익을 다루는 국경 간 전자상거래 ERP. UI는 간체 중국어 기업 백오피스입니다.

*경영 개요 / Dashboard*

*상품 SKU / Product SKUs*

*주문 / Orders*

*재무 이익 / Finance / profit*

- 대시보드: 매출, 주문, 마진, 광고, 재고 알림, 할 일.
- 카탈로그: SKU / SPU / MSKU 대응과 묶음.
- 주문: 검토, 출하, 애프터서비스, 병합/분할. 구매 계획과 부분 입고.
- 창고 재고, FBA 출하, 물류, 이익.
- 그룹화된 사이드바, 여러 탭, 밀집 표, 상세 서랍.

- 프론트엔드: TypeScript + Vite(`web`)
- 백엔드: TypeScript(`server`, tsx로 시작)

소스는 저장소 루트에 있습니다. 이 저장소에는 설치 프로그램이 포함되지 않습니다. 경로는 저장소 루트에 상대적입니다(이전 메모의 `/workspace/erp` 접두사는 무시하세요).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # 출력은 web/dist

```

## 스크린샷

![대시보드](screenshots/02-dashboard.png)

*대시보드*

![제품 SKU](screenshots/03-products-sku.png)

*제품 SKU*

![주문](screenshots/04-orders.png)

*주문*

![재무 / 이익](screenshots/08-finance-profit.png)

*재무 / 이익*

## 기능

- 대시보드: 매출, 주문, 마진, 광고, 재고 알림, 할 일.
- 카탈로그: SKU / SPU / MSKU 매핑과 묶음.
- 주문: 검토, 출하, 애프터서비스, 병합/분할. 구매 계획과 부분 입고.
- 창고 재고, FBA 출하, 물류, 이익.
- 그룹 사이드바, 다중 탭, 촘촘한 표, 상세 서랍.

## 요구 사항

- 프론트엔드: TypeScript + Vite(`web`)
- 백엔드: TypeScript(`server`, tsx로 시작)

## 설치

소스는 저장소 루트에 있습니다. 이 저장소에는 설치 프로그램이 포함되지 않습니다. 경로는 저장소 루트에 상대적입니다(이전 메모의 `/workspace/erp` 접두사는 무시하세요).

```bash
cd server && npm install
cd ../web && npm install && npm run build    # 출력은 web/dist

cd ../server
npx tsx src/seed.ts     # 데모 데이터를 넣음(server/data/erp.db를 다시 만듦)
npx tsx src/index.ts    # API와 정적 UI가 포트 8800을 공유
```
http://localhost:8800 을 여세요. 데모 계정:

| 계정 | 비밀번호 | 역할 |
|---|---|---|
| admin | admin123 | 관리자 |
| zhangxiao / liwen | 123456 | 운영 |
| zhoucg | 123456 | 구매 |
| liucang | 123456 | 창고 |
| chencw | 123456 | 재무 |

## 기술 스택

- 프론트엔드: TypeScript + Vite(web)
- 백엔드: TypeScript(server, tsx로 시작)

## 기여

이슈와 풀 리퀘스트를 환영합니다. 자세한 내용은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참고하세요. [SECURITY.md](SECURITY.md)가 있으면 그 안내에 따라 보안 문제를 비공개로 보고하고, 참여 시 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)를 지켜 주세요.

## 라이선스

이 저장소에는 LICENSE 파일이 없어 라이선스가 지정되지 않았습니다.
