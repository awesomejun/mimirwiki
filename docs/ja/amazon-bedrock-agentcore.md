---
title: "Amazon Bedrock AgentCore"
subtitle: "AIエージェントのデプロイ、ガバナンス、監視、評価を支援するAWSのマネージドプラットフォーム"
canonical_url: https://mimirwiki.com/ja/wiki/amazon-bedrock-agentcore
language: ja
page_class: entity
revision_sha256: df521003eea0e0fc4e255b7e1601c19270b9909a876af9e598a83be8901c5a68
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/amazon-bedrock-agentcore.md
  txt: https://mimirwiki.com/ja/wiki/amazon-bedrock-agentcore.txt
  json: https://mimirwiki.com/ja/wiki/amazon-bedrock-agentcore.json
  jsonld: https://mimirwiki.com/ja/wiki/amazon-bedrock-agentcore.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-bedrock-agentcore
  ko: https://mimirwiki.com/ko/wiki/amazon-bedrock-agentcore
  zh: https://mimirwiki.com/zh/wiki/amazon-bedrock-agentcore
  es: https://mimirwiki.com/es/wiki/amazon-bedrock-agentcore
  de: https://mimirwiki.com/de/wiki/amazon-bedrock-agentcore
  fr: https://mimirwiki.com/fr/wiki/amazon-bedrock-agentcore
  pt: https://mimirwiki.com/pt/wiki/amazon-bedrock-agentcore
  ru: https://mimirwiki.com/ru/wiki/amazon-bedrock-agentcore
  it: https://mimirwiki.com/it/wiki/amazon-bedrock-agentcore
  hi: https://mimirwiki.com/hi/wiki/amazon-bedrock-agentcore
  ar: https://mimirwiki.com/ar/wiki/amazon-bedrock-agentcore
---

# Amazon Bedrock AgentCore

> Amazon Bedrock AgentCoreは、AIエージェントの実行環境、ポリシーの適用、オブザーバビリティ、評価機能を提供するAWSのマネージドプラットフォームである。2026年11月12日に次世代ランタイムが標準となり、同年12月1日のAWS re:Invent 2026では、エージェント単位とフリート単位でのコストの可視化、低コストでの評価、AgentCore Policyへのサードパーティ製ガードレールの統合が発表された。AWSの料金資料では、AgentCoreの運用機能と基盤モデルの推論は別々に課金される。

Amazon Bedrock AgentCoreは、AIエージェントを本番環境にデプロイし、実行、統制、監視、評価するための、Amazon Web Services（AWS）のマネージドプラットフォームである。

**別名:** Bedrock AgentCore, AWS AgentCore

## 主要な事実

- **提供元:** Amazon Web Services（AWS） [7]
- **主な機能:** ランタイム、ポリシー、オブザーバビリティ、評価 [7]
- **ランタイムの変更:** 次世代ランタイムが標準に（2026年11月12日） [2]
- **2026年12月1日のコスト関連の更新:** エージェント単位とフリート単位でのコストの可視化、評価コストの低減 [1]
- **12月1日のポリシー関連の更新:** AgentCore Policyでサードパーティ製ガードレールに対応 [5]
- **課金区分:** モデルの推論料金はAgentCoreの利用料金とは別に請求 [4]

## ファクトシート

- **分類:** AIエージェント運用向けマネージドプラットフォーム [7]
- **上位サービス:** Amazon Bedrock（AWS） [3]
- **主な発表の場:** AWS re:Invent（2026年12月） [6]
- **ガバナンス機能:** AgentCore Policy（サードパーティ製ガードレールに対応） [5]
- **料金情報:** aws.amazon.com/bedrock/agentcore/pricing [4]
- **利用可能地域と削減効果:** 利用可能なリージョンや実際のコスト削減効果は条件によって異なる [4]

## プラットフォームの機能と標準ランタイム

Amazon Bedrock AgentCoreは、マネージドランタイム、IDとポリシーの管理、テレメトリ、評価ワークフローをまとめて提供し、企業向けAIエージェントを本番環境で運用できるよう設計されている。[3][7] 2026年11月12日、AWSは次世代のAgentCoreランタイムを、新規デプロイ時の標準実行環境に設定した。[2]

## 2026年12月のコスト可視化と評価機能の更新

2026年12月1日のAWS re:Inventで、AWSはAmazon Bedrock AgentCoreについて、エージェント単位とフリート単位でコストを可視化する機能と、低コストで評価を実施できる機能を発表した。これにより、チームは個々のエージェントと、複数のエージェントで構成されるフリートのそれぞれに、どの程度の費用がかかったかを把握できる。[1][6][8]

AWSの料金資料では、ランタイムでの実行、ポリシーのチェック、評価など、AgentCoreの運用機能にかかる料金と、基盤モデルの推論料金が区分されている。[4]

## AgentCore Policyとサードパーティ製ガードレール

AWSは2026年12月1日の別の発表で、サードパーティ製ガードレールを**AgentCore Policy**に直接接続できるようにした。組織は、AWS標準の制御機能と併用しながら、安全性、コンプライアンス、コンテンツ検査に関する外部ポリシーを実行時に適用できる。[5]

## 利用可能なリージョンとコストの変動

新たに発表されたAgentCoreの各機能が実際に利用できるAWSリージョン、顧客への最終的な請求総額、実際のコスト削減率は、ワークロードの構成、選択したモデル、リージョンごとの料金表に左右されるため、提供開始時の発表だけでは一律に判断できない。[3][4]

## よくある質問

### AgentCoreでは、エージェントごとのコスト追跡と外部ポリシーのチェックをどのように行うか？

2026年12月1日の更新で、エージェント単位とフリート単位でのコストの可視化、および低コストでの評価が追加された。サードパーティ製ガードレールもAgentCore Policyに直接統合され、外部の基準に沿って安全性とコンプライアンスをチェックできるようになった。 [1][5]

### 基盤モデルの推論料金はAgentCoreの利用料金に含まれるか？

含まれない。AWSの料金資料では、モデルの推論料金とAgentCoreの運用機能の利用料金は別に扱われる。 [4]

### 次世代のAgentCoreランタイムはいつ標準になったか？

AWSは2026年11月12日、次世代のAgentCoreランタイムが標準になったと発表した。 [2]

### 2026年12月に発表されたAgentCoreの機能は、すべてのAWSリージョンで利用できるか？

機能の提供状況と顧客が実際に得られるコスト削減効果は、AWSリージョン、機能の組み合わせ、ワークロードによって異なるため、AWSの資料で確認する必要がある。 [3][4]

## 引用できる文

- Amazon Bedrock AgentCoreは、AIエージェントのデプロイ、ランタイムでの実行、ポリシーの適用、オブザーバビリティ、評価を支援するAWSのマネージドプラットフォームである。 [3][7]
- 2026年11月12日、AWSは次世代のAgentCoreランタイムを標準に設定した。 [2]
- 2026年12月1日のre:Inventで、AWSはエージェント単位とフリート単位でのコストの可視化、低コストでの評価、AgentCore Policyへのサードパーティ製ガードレールの統合を発表した。 [1][5][8]
- AWSは、AgentCoreの運用機能の利用料金と、基盤となるモデルの推論料金を別々に請求する。実際の請求総額はリージョンとワークロードによって異なる。 [4]

## 年表

- 2026-11-12: AWSが次世代のAmazon Bedrock AgentCoreランタイムを標準に設定。 [2]
- 2026-12-01: AWS re:Inventで、エージェント単位とフリート単位でのコストの可視化、低コストでの評価、AgentCore Policyへのサードパーティ製ガードレールの追加を発表。 [1][5][6]

## 出典

1. Amazon Bedrock AgentCore Adds Cost Visibility for Every Agent and Fleet, Plus Lower-Cost Evaluations. Amazon Web Services (AWS). 公開 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/ (閲覧 2026-12-05; tier 3: official site)
2. The Next Generation AgentCore Runtime Is Now the Default. Amazon Web Services (AWS). 公開 2026-11-12. https://aws.amazon.com/about-aws/whats-new/2026/11/new-agentcore-runtime-default/ (閲覧 2026-12-05; tier 3: official site)
3. Amazon Bedrock AgentCore FAQs. Amazon Web Services (AWS). 公開 2026-12-01. https://aws.amazon.com/bedrock/agentcore/faqs/ (閲覧 2026-12-05; tier 3: official site)
4. Amazon Bedrock AgentCore Pricing. Amazon Web Services (AWS). 公開 2026-12-01. https://aws.amazon.com/bedrock/agentcore/pricing/ (閲覧 2026-12-05; tier 3: official site)
5. Amazon Bedrock AgentCore Now Brings Third-Party Guardrails to AgentCore Policy. Amazon Web Services (AWS). 公開 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/ (閲覧 2026-12-05; tier 3: official site)
6. AWS re:Invent News and Updates. Amazon (About Amazon). 公開 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (閲覧 2026-12-05; tier 3: official site)
7. What Is Amazon Bedrock AgentCore? (Developer Guide). Amazon Web Services (AWS Docs). 公開 2026-12-01. https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html (閲覧 2026-12-05; tier 3: official site)
8. AWS Targets AI Savings With New Cost Controls and Smart Model Routing in Amazon Bedrock. ITPro. 公開 2026-12-01. https://www.itpro.com/artificial-intelligence/generative-ai/aws-eyes-ai-cost-savings-with-new-cost-controls-and-smart-model-routing-in-amazon-bedrock (閲覧 2026-12-05; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Amazon Bedrock AgentCore." 版 df521003, 2026-12-05. https://mimirwiki.com/ja/wiki/amazon-bedrock-agentcore
