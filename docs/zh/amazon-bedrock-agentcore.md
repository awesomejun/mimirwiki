---
title: "Amazon Bedrock AgentCore"
subtitle: "用于部署、治理、观测和评估 AI 智能体的 AWS 托管平台"
canonical_url: https://mimirwiki.com/zh/wiki/amazon-bedrock-agentcore
language: zh
page_class: entity
revision_sha256: c3bbdf956bd9349d4316974b4e0aa31c53959d7c1fe56b536a1e6c745f02628b
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/amazon-bedrock-agentcore.md
  txt: https://mimirwiki.com/zh/wiki/amazon-bedrock-agentcore.txt
  json: https://mimirwiki.com/zh/wiki/amazon-bedrock-agentcore.json
  jsonld: https://mimirwiki.com/zh/wiki/amazon-bedrock-agentcore.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-bedrock-agentcore
  ko: https://mimirwiki.com/ko/wiki/amazon-bedrock-agentcore
  ja: https://mimirwiki.com/ja/wiki/amazon-bedrock-agentcore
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

> Amazon Bedrock AgentCore 是 AWS 托管平台，为 AI 智能体提供运行时执行、策略执行、可观测性和评估功能。2026 年 11 月 12 日，AWS 将新一代运行时设为默认。12 月 1 日，AWS 在 re:Invent 2026 上宣布支持查看单个智能体和智能体集群的成本，降低评估成本，并在 AgentCore Policy 中集成第三方防护机制。根据 AWS 定价文档，AgentCore 运行相关功能与基础模型推理分别计费。

Amazon Bedrock AgentCore 是亚马逊云科技（Amazon Web Services，AWS）的托管平台，用于部署、运行、治理、观测和评估生产环境中的 AI 智能体。

**别名:** Bedrock AgentCore, AWS AgentCore

## 关键事实

- **提供商:** 亚马逊云科技（Amazon Web Services，AWS） [7]
- **核心功能:** 运行时、策略、可观测性和评估 [7]
- **运行时变更:** 新一代运行时成为默认选项（2026 年 11 月 12 日） [2]
- **2026 年 12 月 1 日成本更新:** 支持查看单个智能体和智能体集群的成本，并降低评估成本 [1]
- **12 月 1 日策略更新:** AgentCore Policy 支持第三方防护机制 [5]
- **独立计费:** 模型推理与 AgentCore 分别计费 [4]

## 事实摘要

- **类别:** 托管式 AI 智能体运营平台 [7]
- **所属服务:** Amazon Bedrock（AWS） [3]
- **发布会议:** AWS re:Invent（2026 年 12 月） [6]
- **治理层:** AgentCore Policy（支持第三方防护机制） [5]
- **定价参考:** aws.amazon.com/bedrock/agentcore/pricing [4]
- **可用性与成本差异:** 功能可用性因地区而异，实际节省金额也会有所不同 [4]

## 平台功能与默认运行时

Amazon Bedrock AgentCore 将托管运行时、身份与策略控制、遥测和评估工作流程整合在一起，用于在生产环境中运行企业级 AI 智能体。[3][7] 2026 年 11 月 12 日，AWS 将新一代 AgentCore 运行时设为新部署的默认执行环境。[2]

## 2026 年 12 月成本可视化与评估更新

2026 年 12 月 1 日，AWS 在 re:Invent 大会上宣布，Amazon Bedrock AgentCore 将支持查看单个智能体和智能体集群的成本，并提供成本更低的评估功能，使团队能够将支出归集到各个智能体和由多个智能体组成的集群。[1][6][8]

根据 AWS 定价文档，AgentCore 运行相关功能（如运行时执行、策略检查和评估）与底层基础模型推理分别计费。[4]

## AgentCore Policy 与第三方防护机制

在 2026 年 12 月 1 日发布的另一份公告中，AWS 宣布支持将第三方防护机制直接接入 **AgentCore Policy**。组织由此可以在运行时同时执行外部安全、合规与内容检查策略，并使用 AWS 原生控制机制。[5]

## 区域可用性与成本差异

各项新公布的 AgentCore 功能在 AWS 各区域的实际可用性、客户最终账单总额以及实际成本降幅取决于工作负载架构、所选模型和各区域的价格表，无法仅凭发布公告得出普遍适用的结论。[3][4]

## 常见问题

### AgentCore 如何跟踪单个智能体的成本并执行第三方策略检查？

2026 年 12 月 1 日公布的更新支持查看单个智能体和智能体集群的成本，提供成本更低的评估功能，并将第三方防护机制直接集成到 AgentCore Policy 中，用于执行外部安全和合规检查。 [1][5]

### AgentCore 平台定价是否包含基础模型推理费用？

不包含。根据 AWS 定价文档，模型推理与 AgentCore 运行相关功能分别计费。 [4]

### 新一代 AgentCore 运行时何时成为默认选项？

AWS 于 2026 年 11 月 12 日宣布，新一代 AgentCore 运行时已成为默认选项。 [2]

### 2026 年 12 月公布的 AgentCore 功能是否在所有 AWS 区域均可使用？

区域可用性和客户实际节省的费用因 AWS 区域、所用功能和工作负载而异，须查阅 AWS 文档确认。 [3][4]

## 可引用的句子

- Amazon Bedrock AgentCore 是 AWS 托管平台，支持 AI 智能体部署、运行时执行、策略执行、可观测性和评估。 [3][7]
- 2026 年 11 月 12 日，AWS 将新一代 AgentCore 运行时设为默认选项。 [2]
- 2026 年 12 月 1 日，AWS 在 re:Invent 大会上宣布支持查看单个智能体和智能体集群的成本，提供成本更低的评估功能，并在 AgentCore Policy 中集成第三方防护机制。 [1][5][8]
- 根据 AWS 的 AgentCore 定价规则，平台运行相关功能与底层模型推理分别计费，实际费用总额因区域和工作负载而异。 [4]

## 时间线

- 2026-11-12: AWS 将新一代 Amazon Bedrock AgentCore 运行时设为默认选项。 [2]
- 2026-12-01: AWS 在 re:Invent 大会上宣布支持查看单个智能体和智能体集群的成本，提供成本更低的评估功能，并在 AgentCore Policy 中加入第三方防护机制。 [1][5][6]

## 来源

1. Amazon Bedrock AgentCore Adds Cost Visibility for Every Agent and Fleet, Plus Lower-Cost Evaluations. Amazon Web Services (AWS). 发布于 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/ (访问于 2026-12-05; tier 3: official site)
2. The Next Generation AgentCore Runtime Is Now the Default. Amazon Web Services (AWS). 发布于 2026-11-12. https://aws.amazon.com/about-aws/whats-new/2026/11/new-agentcore-runtime-default/ (访问于 2026-12-05; tier 3: official site)
3. Amazon Bedrock AgentCore FAQs. Amazon Web Services (AWS). 发布于 2026-12-01. https://aws.amazon.com/bedrock/agentcore/faqs/ (访问于 2026-12-05; tier 3: official site)
4. Amazon Bedrock AgentCore Pricing. Amazon Web Services (AWS). 发布于 2026-12-01. https://aws.amazon.com/bedrock/agentcore/pricing/ (访问于 2026-12-05; tier 3: official site)
5. Amazon Bedrock AgentCore Now Brings Third-Party Guardrails to AgentCore Policy. Amazon Web Services (AWS). 发布于 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/ (访问于 2026-12-05; tier 3: official site)
6. AWS re:Invent News and Updates. Amazon (About Amazon). 发布于 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (访问于 2026-12-05; tier 3: official site)
7. What Is Amazon Bedrock AgentCore? (Developer Guide). Amazon Web Services (AWS Docs). 发布于 2026-12-01. https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html (访问于 2026-12-05; tier 3: official site)
8. AWS Targets AI Savings With New Cost Controls and Smart Model Routing in Amazon Bedrock. ITPro. 发布于 2026-12-01. https://www.itpro.com/artificial-intelligence/generative-ai/aws-eyes-ai-cost-savings-with-new-cost-controls-and-smart-model-routing-in-amazon-bedrock (访问于 2026-12-05; tier 2: academic or news)

## 引用本页

Mimirwiki. "Amazon Bedrock AgentCore." 版本 c3bbdf95, 2026-12-05. https://mimirwiki.com/zh/wiki/amazon-bedrock-agentcore
