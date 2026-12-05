---
title: "신용부도스와프(CDS)"
subtitle: "약정된 신용 사건 발생 시 보장 매도자가 손실을 정산하고 프리미엄을 받는 장외 신용파생계약"
canonical_url: https://mimirwiki.com/ko/wiki/credit-default-swap
language: ko
page_class: concept
revision_sha256: 7761652766a3b1f7a3bdbd19a50eed6aec6b66f2a00eac5b76163e82402bf67c
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/credit-default-swap.md
  txt: https://mimirwiki.com/ko/wiki/credit-default-swap.txt
  json: https://mimirwiki.com/ko/wiki/credit-default-swap.json
  jsonld: https://mimirwiki.com/ko/wiki/credit-default-swap.jsonld
translations:
  en: https://mimirwiki.com/wiki/credit-default-swap
  ja: https://mimirwiki.com/ja/wiki/credit-default-swap
  zh: https://mimirwiki.com/zh/wiki/credit-default-swap
  es: https://mimirwiki.com/es/wiki/credit-default-swap
  de: https://mimirwiki.com/de/wiki/credit-default-swap
  fr: https://mimirwiki.com/fr/wiki/credit-default-swap
  pt: https://mimirwiki.com/pt/wiki/credit-default-swap
  ru: https://mimirwiki.com/ru/wiki/credit-default-swap
  it: https://mimirwiki.com/it/wiki/credit-default-swap
  hi: https://mimirwiki.com/hi/wiki/credit-default-swap
  ar: https://mimirwiki.com/ar/wiki/credit-default-swap
---

# 신용부도스와프(CDS)

> 신용부도스와프(Credit Default Swap, CDS)는 보장 매수자가 정기 프리미엄(스프레드)을 지급하고 준거 주체에 부도·채무조정 등 약정된 신용 사건이 발생할 때 보장 매도자로부터 정산받는 신용파생계약이다. 거래 생애주기와 공시 통계는 DTCC 거래정보저장소(TIW), 국제결제은행(BIS), ISDA SwapsInfo가 집계한다. 2026년 12월 4일 로이터가 오라클 5년물 CDS 확대와 채권 금리 상승을 보도하며 주목받았으나, CDS 스프레드는 유동성과 회수율 가정이 섞여 있어 단순 부도확률과는 구분된다.

신용부도스와프(Credit Default Swap, CDS)는 준거 기업의 부도 등 약정된 신용 사건이 발생할 때 보장 매도자가 보장 매수자에게 손실을 정산하고 그 대가로 정기 프리미엄을 받는 장외(OTC) 신용파생계약이다.

**다른 이름:** CDS, Credit Default Swap, 신용부도스와프

## 핵심 정보

- **계약 유형:** 장외(OTC) 신용파생상품 [2]
- **핵심 구조:** 정기 프리미엄 지급 <-> 신용 사건 시 정산 [2]
- **거래 인프라:** DTCC Trade Information Warehouse(TIW) [3]
- **글로벌 통계:** BIS 장외파생 통계 · ISDA SwapsInfo [1]
- **스프레드 의미:** 신용 보장 비용(순수 부도확률과 구분) [6]
- **2026-12-04 사례:** 로이터, 오라클 5년물 CDS 최고치 확대 보도 [7]

## 기본 정보

- **분류:** 신용파생계약 [2]
- **당사자:** 보장 매수자(Buyer) 및 보장 매도자(Seller) [2]
- **대표 만기:** 5년물 기준 호가가 가장 널리 참조됨 [7]
- **생애주기 관리:** DTCC Trade Information Warehouse [3]
- **업계 협회:** 국제스왑파생상품협회(ISDA) [1]
- **해석 유의점:** 만기·시각·실거래/호가 구분에 따라 수치 차이 [4]

## 신용부도스와프의 작동 구조

국제결제은행(BIS) 통계 용어집에 따르면 신용부도스와프(CDS)는 기업이나 국가 같은 준거 주체의 신용 위험을 보장 매수자에서 보장 매도자로 이전하는 계약이다.[2] 보장 매수자는 만기 또는 신용 사건 발생 시점까지 명목 원금 대비 연율(bp)로 표시되는 정기 프리미엄을 지급한다.[2][6]

약정된 신용 사건(부도, 지급불이행 등)이 발생하면 보장 매도자가 손실분을 정산해 주므로, 투자자는 기초 채권을 직접 매매하지 않고도 신용 위험을 헤지하거나 방향성 포지션을 취할 수 있다.[2][6]

## 시장 인프라와 국제 통계 체계

CDS 시장의 거래 생애주기와 잔액 통계는 글로벌 금융 인프라 기관이 관리한다. 미국 예탁결제원(DTCC)은 거래정보저장소(Trade Information Warehouse, TIW)를 통해 계약 생애주기 처리를 지원하고 CDS Kinetics Insights로 집계 분석 자료를 제공한다.[3][4]

거시 시장 규모는 BIS 장외파생상품 통계가 반기 단위로 잔액을 집계하며, 국제스왑파생상품협회(ISDA)는 2026년 3분기 SwapsInfo 보고서 등 분기별 거래 동향을 공표한다.[1][5][6]

## CDS 스프레드 상승과 부도확률의 차이

CDS 스프레드(보장 비용)가 상승하면 시장이 해당 차주의 신용 위험을 더 높게 평가하고 있음을 뜻하며, 회사채 수익률 상승과 맞물리는 경우가 많다.[7] 다만 CDS 스프레드는 부도 시 예상 회수율(recovery rate), 시장 유동성, 위험 프리미엄, 헤지 수급이 함께 반영되므로 실제 부도확률과 1대1로 동일시할 수 없다.[4][6]

## 2026년 12월 시장 주목 배경 및 수치 해석 한계

2026년 12월 4일 로이터가 오라클(Oracle)의 5년물 CDS 보장 비용이 관측 기준 최고치로 확대되고 회사채 금리가 사상 최고치를 기록했다고 보도하면서 CDS가 다시 주목받았다.[7] 장외 거래 특성상 만기, 관측 시각, 호가와 실거래 구분에 따라 수치가 달라지므로 단일 종가나 확정 부도확률로 단정하지 않는다.[4][7]

## 자주 묻는 질문

### CDS 스프레드가 오르면 부도확률이 그만큼 높아졌다는 뜻인가요?

시장의 신용 위험 경계감이 커졌다는 신호이지만, 스프레드에는 부도 시 예상 회수율, 유동성, 위험 프리미엄이 함께 반영되므로 순수 부도확률과는 구분해 읽어야 합니다. [2][6]

### CDS 거래 통계와 생애주기는 어느 기관이 집계하나요?

DTCC 거래정보저장소(TIW)가 계약 생애주기와 집계 데이터를 제공하고, 국제결제은행(BIS)과 ISDA SwapsInfo가 글로벌 잔액·거래 통계를 발표합니다. [1][3][4][5]

### 2026년 12월 4일 CDS가 화제가 된 배경은 무엇인가요?

로이터가 오라클의 5년물 CDS 보장 비용이 당시 관측 기준 최고치로 확대되고 회사채 수익률이 사상 최고치를 기록했다고 보도했기 때문입니다. [7]

### 같은 기업의 CDS 수치가 매체마다 조금씩 다른 이유는 무엇인가요?

CDS는 장외에서 거래되므로 만기, 호가 시각, 딜러 호가와 실제 체결 거래의 차이에 따라 수치가 다르게 표시될 수 있습니다. [4]

## 인용 문장

- 신용부도스와프(CDS)는 약정된 신용 사건 발생 시 보장 매도자가 정산하고 그 대가로 보장 매수자가 정기 프리미엄을 지급하는 장외 신용파생계약이다. [2][6]
- DTCC 거래정보저장소(TIW)가 CDS 거래 생애주기와 공시 분석을 제공하며 BIS와 ISDA SwapsInfo가 글로벌 통계를 집계한다. [1][3][4][5]
- 2026년 12월 4일 로이터는 오라클 5년물 CDS 보장 비용이 당시 관측 기준 최고치로 확대됐다고 보도했다. [7]
- CDS 스프레드는 회수율 가정과 유동성·위험 프리미엄이 반영된 보장 비용이며, 만기·시각·호가/실거래 구분에 따라 수치가 달라진다. [4][6]

## 연표

- 2025-12: BIS 분기 보고서가 BIS 통계를 통해 글로벌 장외파생상품 및 CDS 시장 구조를 분석했다. [6]
- 2026-09-30: ISDA SwapsInfo 2026년 3분기 신용파생상품 리뷰의 집계 기준일이다. [1]
- 2026-12-04: 로이터가 오라클 5년물 CDS 스프레드 최고치 확대 및 채권 금리 상승을 보도했다. [7]

## 출처

1. SwapsInfo Third Quarter of 2026 and Year-to-September 30, 2026 Review. International Swaps and Derivatives Association (ISDA). 게시일 2026-10-01. https://www.isda.org/a/9iyiE/SwapsInfo-Third-Quarter-2026-and-Year-to-September-30-2026-Review.pdf (확인일 2026-12-05; tier 2: academic or news)
2. BIS Data Portal Glossary: Credit Default Swaps. Bank for International Settlements (BIS). 게시일 2026-01-01. https://data.bis.org/help/glossary?=295&base=term&c=a&item=Credit+default+swaps&scope=Statistics&selection=213 (확인일 2026-12-05; tier 2: academic or news)
3. Trade Information Warehouse (TIW). Depository Trust & Clearing Corporation (DTCC). 게시일 2026-01-01. https://www.dtcc.com/products-and-services/repository-derivatives-services/trade-information-warehouse (확인일 2026-12-05; tier 3: official site)
4. CDS Kinetics Insights. Depository Trust & Clearing Corporation (DTCC). 게시일 2026-01-01. https://www.dtcc.com/products-and-services/data-services/cds-kinetics-insights (확인일 2026-12-05; tier 3: official site)
5. BIS OTC Derivatives Statistics: Credit Default Swaps Outstanding. Bank for International Settlements (BIS). 게시일 2026-01-01. https://data.bis.org/topics/OTC_DER/tables-and-dashboards/BIS%2CDER_D5_2%2C1.0 (확인일 2026-12-05; tier 2: academic or news)
6. International Finance Through the Lens of BIS Statistics: Derivatives Markets. Bank for International Settlements (BIS). 게시일 2025-12-01. https://www.bis.org/publications/qr-202512/international-finance-through-lens-bis-statistics-derivatives-markets (확인일 2026-12-05; tier 2: academic or news)
7. Oracle's Five-Year CDS Widens to New Peak, Bond Yield Hits Record High (Reuters). Business Recorder. 게시일 2026-12-04. https://www.brecorder.com/news/amp/40452115 (확인일 2026-12-05; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "신용부도스와프(CDS)." 버전 77616527, 2026-12-05. https://mimirwiki.com/ko/wiki/credit-default-swap
