---
title: "아마존 베드록 에이전트코어"
subtitle: "AI 에이전트의 배포·실행·정책·관측·평가를 지원하는 AWS의 관리형 운영 플랫폼"
canonical_url: https://mimirwiki.com/ko/wiki/amazon-bedrock-agentcore
language: ko
page_class: entity
revision_sha256: 5ba2598374d2e955866932a3875e2ff94fe910a480c8169eb3e75b3ec4e7e6bb
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/amazon-bedrock-agentcore.md
  txt: https://mimirwiki.com/ko/wiki/amazon-bedrock-agentcore.txt
  json: https://mimirwiki.com/ko/wiki/amazon-bedrock-agentcore.json
  jsonld: https://mimirwiki.com/ko/wiki/amazon-bedrock-agentcore.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-bedrock-agentcore
  ja: https://mimirwiki.com/ja/wiki/amazon-bedrock-agentcore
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

# 아마존 베드록 에이전트코어

> 아마존 베드록 에이전트코어(Amazon Bedrock AgentCore)는 AI 에이전트의 실행 런타임, 정책 통제, 관측, 평가를 지원하는 AWS의 관리형 플랫폼이다. 2026년 11월 12일 차세대 런타임이 기본값으로 전환된 데 이어, 12월 1일 AWS re:Invent에서 에이전트·플릿별 비용 가시성과 평가 비용 인하, AgentCore Policy 내 서드파티 가드레일 연동이 발표됐다. 가격 문서상 기반 모델 추론 비용과 에이전트코어 운영 기능 요금은 별도로 구분 과금된다.

아마존 베드록 에이전트코어(Amazon Bedrock AgentCore)는 아마존 웹 서비스(AWS)가 AI 에이전트의 운영 환경 배포, 실행 런타임, 정책 통제, 관측 및 평가를 통합 지원하기 위해 제공하는 관리형 플랫폼이다.

**다른 이름:** Amazon Bedrock AgentCore, 베드록 에이전트코어

## 핵심 정보

- **제공사:** 아마존 웹 서비스(AWS) [7]
- **핵심 기능:** 런타임, 정책(Policy), 관측, 평가 [7]
- **런타임 갱신:** 차세대 런타임 기본 적용(2026-11-12) [2]
- **12월 1일 비용 기능:** 에이전트·플릿별 비용 가시성 및 평가 단가 인하 [1]
- **12월 1일 정책 기능:** AgentCore Policy 서드파티 가드레일 연동 [5]
- **과금 구분:** 모델 추론 비용과 운영 기능 요금 별도 부과 [4]

## 기본 정보

- **분류:** 관리형 AI 에이전트 운영 플랫폼 [7]
- **상위 서비스:** Amazon Bedrock(AWS) [3]
- **발표 행사:** AWS re:Invent(2026년 12월) [6]
- **거버넌스 계층:** AgentCore Policy(외부 가드레일 지원) [5]
- **요금 안내:** aws.amazon.com/bedrock/agentcore/pricing [4]
- **미확인 범위:** 리전별 제공 범위 및 고객별 실제 절감액 [4]

## 플랫폼 개요 및 기본 런타임

아마존 베드록 에이전트코어는 기업이 AI 에이전트를 실제 서비스에 배포·운영할 때 필요한 관리형 실행 런타임, 정책 통제, 관측성, 평가 기능을 하나의 플랫폼으로 제공한다.[3][7] AWS는 2026년 11월 12일 차세대 AgentCore 런타임을 기본 실행 환경으로 전환했다.[2]

## 2026년 12월 비용 가시성 및 평가 요금 조정

AWS는 2026년 12월 1일 re:Invent 공식 발표를 통해 개별 에이전트 및 전체 에이전트 플릿(fleet) 단위의 비용 가시성 기능과 평가 비용 인하를 공개했다.[1][6][8]

AWS 공식 요금표에서는 기반 모델의 추론(inference) 비용과 에이전트코어의 런타임·정책·평가 운영 기능 요금을 구분해 산정한다.[4]

## AgentCore Policy와 외부 가드레일 연동

같은 날(12월 1일) AWS는 **AgentCore Policy**에 외부(서드파티) 가드레일을 연결하는 기능을 별도로 발표했다.[5] 이를 통해 기업은 AWS 기본 정책뿐 아니라 외부 보안·컴플라이언스 검사 도구를 에이전트 실행 정책 경로에 통합할 수 있다.[5]

## 리전별 제공 및 비용 변동 유의점

신규 기능의 AWS 리전별 실제 제공 범위, 고객별 최종 청구액, 실제 비용 절감 폭은 사용 모델과 워크로드 구성에 따라 달라지며 발표 시점에 일괄 확인되지 않는다.[3][4]

## 자주 묻는 질문

### 에이전트코어는 에이전트별 비용과 외부 정책 검사를 어떻게 처리하나요?

2026년 12월 1일 발표로 개별 에이전트와 플릿 단위 비용 가시성 및 저비용 평가를 추가했고, AgentCore Policy에서 외부 서드파티 가드레일을 직접 연동해 정책 검사를 수행할 수 있게 했습니다. [1][5]

### 에이전트코어 요금에 기반 모델 추론 비용도 포함되나요?

아니요. AWS 공식 가격 문서에서는 기반 모델 추론 비용과 에이전트코어 운영 기능 요금을 별도로 구분해 과금합니다. [4]

### 차세대 AgentCore 런타임은 언제부터 기본 적용됐나요?

AWS는 2026년 11월 12일 차세대 AgentCore 런타임이 기본값이 됐다고 발표했습니다. [2]

### 발표된 모든 기능이 모든 AWS 리전에서 즉시 동일하게 제공되나요?

리전별 실제 제공 범위와 고객별 최종 비용·절감 효과는 리전과 워크로드에 따라 달라 공식 문서 확인이 필요합니다. [3][4]

## 인용 문장

- 아마존 베드록 에이전트코어는 AI 에이전트의 배포·실행, 정책 통제, 관측, 평가를 지원하는 AWS 관리형 플랫폼이다. [3][7]
- 2026년 11월 12일 AWS는 차세대 AgentCore 런타임을 기본 실행 환경으로 설정했다. [2]
- 2026년 12월 1일 re:Invent에서 에이전트·플릿별 비용 가시성, 평가 비용 인하, AgentCore Policy 서드파티 가드레일 연동이 발표됐다. [1][5][8]
- 가격 문서상 기반 모델 추론 비용과 에이전트코어 운영 기능 과금은 분리되어 있으며 리전별 제공 범위와 실제 비용은 워크로드에 따라 다르다. [4]

## 연표

- 2026-11-12: AWS가 차세대 Amazon Bedrock AgentCore 런타임을 기본값으로 전환했다. [2]
- 2026-12-01: AWS re:Invent에서 에이전트·플릿별 비용 가시성, 저비용 평가, Policy 서드파티 가드레일 연동이 발표됐다. [1][5][6]

## 출처

1. Amazon Bedrock AgentCore Adds Cost Visibility for Every Agent and Fleet, Plus Lower-Cost Evaluations. Amazon Web Services (AWS). 게시일 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/ (확인일 2026-12-05; tier 3: official site)
2. The Next Generation AgentCore Runtime Is Now the Default. Amazon Web Services (AWS). 게시일 2026-11-12. https://aws.amazon.com/about-aws/whats-new/2026/11/new-agentcore-runtime-default/ (확인일 2026-12-05; tier 3: official site)
3. Amazon Bedrock AgentCore FAQs. Amazon Web Services (AWS). 게시일 2026-12-01. https://aws.amazon.com/bedrock/agentcore/faqs/ (확인일 2026-12-05; tier 3: official site)
4. Amazon Bedrock AgentCore Pricing. Amazon Web Services (AWS). 게시일 2026-12-01. https://aws.amazon.com/bedrock/agentcore/pricing/ (확인일 2026-12-05; tier 3: official site)
5. Amazon Bedrock AgentCore Now Brings Third-Party Guardrails to AgentCore Policy. Amazon Web Services (AWS). 게시일 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/ (확인일 2026-12-05; tier 3: official site)
6. AWS re:Invent News and Updates. Amazon (About Amazon). 게시일 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (확인일 2026-12-05; tier 3: official site)
7. What Is Amazon Bedrock AgentCore? (Developer Guide). Amazon Web Services (AWS Docs). 게시일 2026-12-01. https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html (확인일 2026-12-05; tier 3: official site)
8. AWS Targets AI Savings With New Cost Controls and Smart Model Routing in Amazon Bedrock. ITPro. 게시일 2026-12-01. https://www.itpro.com/artificial-intelligence/generative-ai/aws-eyes-ai-cost-savings-with-new-cost-controls-and-smart-model-routing-in-amazon-bedrock (확인일 2026-12-05; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "아마존 베드록 에이전트코어." 버전 5ba25983, 2026-12-05. https://mimirwiki.com/ko/wiki/amazon-bedrock-agentcore
