---
title: "クレジット・デフォルト・スワップ（CDS）"
subtitle: "定期的なプレミアムの支払いと引き換えに債務不履行リスクを移転する店頭クレジット・デリバティブ"
canonical_url: https://mimirwiki.com/ja/wiki/credit-default-swap
language: ja
page_class: concept
revision_sha256: 1d86fd1145253bf94daef34923bd1f2ad9c613096e8346524c8887a23b8e777e
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/credit-default-swap.md
  txt: https://mimirwiki.com/ja/wiki/credit-default-swap.txt
  json: https://mimirwiki.com/ja/wiki/credit-default-swap.json
  jsonld: https://mimirwiki.com/ja/wiki/credit-default-swap.jsonld
translations:
  en: https://mimirwiki.com/wiki/credit-default-swap
  ko: https://mimirwiki.com/ko/wiki/credit-default-swap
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

# クレジット・デフォルト・スワップ（CDS）

> クレジット・デフォルト・スワップ（CDS）は、買い手がスプレッドで示されるプレミアムを定期的に支払い、参照先の債務者に債務不履行や債務再編など所定の信用事由が生じた場合に売り手から決済を受ける契約である。市場データの把握と取引後の契約管理には、ISDA、BIS、DTCCの取引情報ウェアハウスが関わる。ロイターが2026年12月4日に報じたオラクルの5年物CDSのように、スプレッドの拡大は市場が認識する信用リスクの上昇を示す。スプレッドには流動性や回収率の想定も反映されるため、デフォルト確率を直接示す指標ではない。

クレジット・デフォルト・スワップ（CDS）とは、プロテクションの売り手が定期的にプレミアムを受け取る代わりに、参照主体に所定の信用事由が発生した場合に買い手に補償を行う店頭クレジット・デリバティブ契約である。

**別名:** CDS, クレジット・デフォルト・スワップ

## 主要な事実

- **契約の種類:** 店頭（OTC）クレジット・デリバティブ [2]
- **基本的な仕組み:** 定期的なプレミアムの支払いと引き換えに、信用事由の発生時に補償を受ける [2]
- **市場インフラ:** DTCCの取引情報ウェアハウス（TIW） [3]
- **世界市場の統計:** BISの店頭デリバティブ統計とISDAのSwapsInfo [1]
- **スプレッドの意味:** 信用リスクに対するプロテクションの費用。デフォルト確率を直接示すものではない [6]
- **2026年12月4日の市場動向:** ロイターは、オラクルの5年物CDSスプレッドが拡大し、過去最高に達したと報じた [7]

## ファクトシート

- **分類:** クレジット・デリバティブ [2]
- **契約当事者:** プロテクションの買い手と売り手 [2]
- **標準的な契約期間:** 満期5年の契約が一般的な指標 [7]
- **取引後の契約管理基盤:** DTCCの取引情報ウェアハウス [3]
- **業界団体:** ISDA（SwapsInfoの四半期レビュー） [1]
- **価格を比較する際の留意点:** 契約期間、観測時刻、実際の約定データか提示気配値かによって異なる [4]

## クレジット・デフォルト・スワップの仕組み

国際決済銀行（BIS）の統計上の定義では、クレジット・デフォルト・スワップ（CDS）は、企業や各国政府などの参照主体の信用リスクを、プロテクションの買い手から売り手へ移転する契約である。[2] 買い手は、満期を迎えるか、所定の信用事由が発生するまで、プレミアムを定期的に支払う。プレミアムの料率は、想定元本に対する年率スプレッドとしてベーシスポイントで表示される。[2][6]

契約で定めた信用事由が発生すると、プロテクションの売り手は参照債務に生じた損失を買い手に補償して契約を決済する。この仕組みにより、投資家は対象の債務を直接売買せずに、債券の保有に伴うリスクをヘッジしたり、信用力が改善するか悪化するかという見通しに基づいて取引したりできる。[2][6]

## 市場インフラと統計の公表

世界のCDS取引量と想定元本残高は、業界や中央銀行のインフラを通じて把握されている。米預託決済機関（Depository Trust & Clearing Corporation、DTCC）は、取引成立後から契約終了までの管理業務を担う取引情報ウェアハウス（Trade Information Warehouse、TIW）を運営し、CDS Kinetics Insightsを通じて市場データを集計した分析結果を公表している。[3][4]

市場全体については、国際決済銀行（BIS）がCDSの契約残高を含む店頭デリバティブ統計を半期ごとに取りまとめている。国際スワップ・デリバティブ協会（ISDA）は、清算された取引や報告された取引の動向を追うクレジット・デリバティブの四半期レビューをSwapsInfoで公表しており、2026年第3四半期版もその一つである。[1][5][6]

## CDSスプレッドとインプライド・デフォルト確率

CDSスプレッドの拡大は、参照主体の債務不履行に備えるプロテクションに対し、市場参加者がより高いプレミアムを求めていることを示す。社債利回りの上昇と同時に起こることも多い。[7] CDSスプレッドには、債務不履行時に見込まれる回収率、ディーラー取引の流動性、リスクプレミアム、契約期間ごとのヘッジ需要も織り込まれるため、現実に債務不履行が起こる確率とは一致しない。[4][6]

## 2026年12月に市場の注目を集めた経緯と気配値の限界

2026年12月4日、ロイターは、オラクルの社債利回りが過去最高を記録する中、同社の5年物CDSのスプレッドも拡大して過去最高に達したと報じた。これを受け、CDSの価格が再び市場の注目を集めた。[7] 店頭で取引されるCDSのスプレッドは、満期や観測時刻、ディーラーが参考として提示した気配値か実際の約定値かによって異なる。このため、報道で示された数値だけから、一律の終値スプレッドや正確なデフォルト確率を特定することはできない。[4][7]

## よくある質問

### CDSスプレッドの拡大は何を示し、デフォルト確率とはどう違うのか？

CDSスプレッドの拡大は、債務者に信用事由が発生した場合に備えて投資家が支払う費用が増え、市場が認識する信用リスクが高まっていることを示す。スプレッドには回収率の想定、流動性、リスクプレミアムも織り込まれるため、デフォルト確率を直接示すものではない。 [2][6]

### 世界のCDS取引量の把握や取引後の契約管理は、どの機関が担っているのか？

DTCCは取引情報ウェアハウスを運営し、取引成立後の契約管理と市場データの分析を行う。BISとISDAのSwapsInfoは、世界の契約残高や取引に関する統計を公表している。 [1][3][4][5]

### 2026年12月4日にCDSが報道されたのはなぜか？

ロイターは2026年12月4日、オラクルの社債利回りが上昇する中、同社の5年物CDSスプレッドが拡大し、過去最高に達したと報じた。 [7]

### 同じ企業のCDSでも、報道によって数値が少し異なるのはなぜか？

CDSは店頭取引であるため、契約の満期、観測時刻、数値がディーラーの参考気配値に基づくか実際の約定値に基づくかによって、報じられる水準が異なる。 [4]

## 引用できる文

- クレジット・デフォルト・スワップ（CDS）は、プロテクションの売り手が買い手から定期的にプレミアムを受け取り、所定の信用事由が発生した場合に決済を行う店頭クレジット・デリバティブである。 [2][6]
- DTCCの取引情報ウェアハウスは、CDSの取引後の契約管理と市場データの分析を担う。BISとISDAのSwapsInfoは、世界の契約残高や取引に関する統計を公表する。 [1][3][4][5]
- 2026年12月4日、ロイターは、オラクルの社債利回りが上昇する中、同社の5年物CDSでプロテクション費用が過去最高に達したと報じた。 [7]
- CDSスプレッドには、市場でのプロテクション費用、回収率の想定、流動性が反映される。気配値と実際の約定値では水準が異なり、スプレッドだけからデフォルト確率は直接わからない。 [4][6]

## 年表

- 2025-12: BISの四半期報告書が、BIS統計を用いて世界の店頭デリバティブ市場とCDS市場の構造を分析する。 [6]
- 2026-09-30: ISDAのSwapsInfoによる2026年第3四半期のクレジット・デリバティブレビューの対象期間が終了する。 [1]
- 2026-12-04: ロイターが、オラクルの社債利回りの上昇とともに、同社の5年物CDSスプレッドが拡大して過去最高に達したと報じる。 [7]

## 出典

1. SwapsInfo Third Quarter of 2026 and Year-to-September 30, 2026 Review. International Swaps and Derivatives Association (ISDA). 公開 2026-10-01. https://www.isda.org/a/9iyiE/SwapsInfo-Third-Quarter-2026-and-Year-to-September-30-2026-Review.pdf (閲覧 2026-12-05; tier 2: academic or news)
2. BIS Data Portal Glossary: Credit Default Swaps. Bank for International Settlements (BIS). 公開 2026-01-01. https://data.bis.org/help/glossary?=295&base=term&c=a&item=Credit+default+swaps&scope=Statistics&selection=213 (閲覧 2026-12-05; tier 2: academic or news)
3. Trade Information Warehouse (TIW). Depository Trust & Clearing Corporation (DTCC). 公開 2026-01-01. https://www.dtcc.com/products-and-services/repository-derivatives-services/trade-information-warehouse (閲覧 2026-12-05; tier 3: official site)
4. CDS Kinetics Insights. Depository Trust & Clearing Corporation (DTCC). 公開 2026-01-01. https://www.dtcc.com/products-and-services/data-services/cds-kinetics-insights (閲覧 2026-12-05; tier 3: official site)
5. BIS OTC Derivatives Statistics: Credit Default Swaps Outstanding. Bank for International Settlements (BIS). 公開 2026-01-01. https://data.bis.org/topics/OTC_DER/tables-and-dashboards/BIS%2CDER_D5_2%2C1.0 (閲覧 2026-12-05; tier 2: academic or news)
6. International Finance Through the Lens of BIS Statistics: Derivatives Markets. Bank for International Settlements (BIS). 公開 2025-12-01. https://www.bis.org/publications/qr-202512/international-finance-through-lens-bis-statistics-derivatives-markets (閲覧 2026-12-05; tier 2: academic or news)
7. Oracle's Five-Year CDS Widens to New Peak, Bond Yield Hits Record High (Reuters). Business Recorder. 公開 2026-12-04. https://www.brecorder.com/news/amp/40452115 (閲覧 2026-12-05; tier 2: academic or news)

## このページを引用する

Mimirwiki. "クレジット・デフォルト・スワップ（CDS）." 版 1d86fd11, 2026-12-05. https://mimirwiki.com/ja/wiki/credit-default-swap
