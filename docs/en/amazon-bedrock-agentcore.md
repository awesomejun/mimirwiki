---
title: "Amazon Bedrock AgentCore"
subtitle: "AWS managed platform for deploying, governing, observing, and evaluating AI agents"
canonical_url: https://mimirwiki.com/wiki/amazon-bedrock-agentcore
language: en
page_class: entity
revision_sha256: 955efac8f8d59beff06ceceff20a0ed9ad88643753708194cd334ba311c9c77f
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/amazon-bedrock-agentcore.md
  txt: https://mimirwiki.com/wiki/amazon-bedrock-agentcore.txt
  json: https://mimirwiki.com/wiki/amazon-bedrock-agentcore.json
  jsonld: https://mimirwiki.com/wiki/amazon-bedrock-agentcore.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/amazon-bedrock-agentcore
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

# Amazon Bedrock AgentCore

> Amazon Bedrock AgentCore is a managed AWS platform that provides runtime execution, policy enforcement, observability, and evaluation capabilities for AI agents. Following the November 12, 2026 shift to its next-generation runtime as default, AWS announced major re:Invent 2026 updates on December 1, 2026 adding per-agent and fleet-level cost visibility, lower-cost evaluations, and third-party guardrail integration within AgentCore Policy. AWS pricing documentation bills AgentCore operational features separately from foundation-model inference.

Amazon Bedrock AgentCore is an Amazon Web Services (AWS) managed platform for deploying, executing, governing, observing, and evaluating production AI agents.

**Also known as:** Bedrock AgentCore, AWS AgentCore

## Key facts

- **Provider:** Amazon Web Services (AWS) [7]
- **Core Capabilities:** Runtime, Policy, Observability, Evaluations [7]
- **Runtime Milestone:** Next-gen runtime became default (Nov 12, 2026) [2]
- **Dec 1, 2026 Cost Update:** Per-agent & fleet cost visibility + cheaper evals [1]
- **Dec 1 Policy Update:** Third-party guardrails in AgentCore Policy [5]
- **Billing Separation:** Model inference billed separately from AgentCore [4]

## Basic facts

- **Category:** Managed AI agent operations platform [7]
- **Parent Service:** Amazon Bedrock (AWS) [3]
- **Key Forum:** AWS re:Invent (December 2026) [6]
- **Governance Layer:** AgentCore Policy (supports 3rd-party guardrails) [5]
- **Pricing Reference:** aws.amazon.com/bedrock/agentcore/pricing [4]
- **Variable Scope:** Regional availability & actual savings vary [4]

## Platform Scope and Default Runtime

Amazon Bedrock AgentCore is designed to run enterprise AI agents in production by bundling managed execution runtime, identity/policy controls, telemetry, and evaluation workflows.[3][7] On November 12, 2026, AWS made its next-generation AgentCore runtime the default execution environment for new deployments.[2]

## December 2026 Cost Visibility and Evaluation Updates

At AWS re:Invent on December 1, 2026, AWS announced per-agent and fleet-level cost visibility for Amazon Bedrock AgentCore alongside lower-cost evaluations, enabling teams to attribute spending across individual agents and multi-agent fleets.[1][6][8]

AWS pricing documentation separates operational AgentCore feature charges (such as runtime execution, policy checks, and evaluations) from underlying foundation-model inference fees.[4]

## AgentCore Policy and Third-Party Guardrails

In a separate December 1, 2026 announcement, AWS introduced support for connecting third-party guardrails directly into **AgentCore Policy**, allowing organizations to enforce external safety, compliance, and content-inspection policies at runtime alongside AWS-native controls.[5]

## Regional Scope and Cost Variability

Actual AWS regional availability for each newly announced AgentCore feature, final customer billing totals, and realized cost-reduction percentages depend on workload architecture, selected models, and regional pricing tables and cannot be generalized from launch notices.[3][4]

## Frequently asked questions

### How does AgentCore handle per-agent cost tracking and third-party policy checks?

December 1, 2026 updates added per-agent and fleet-level cost visibility plus lower-cost evaluations, and integrated third-party guardrails directly into AgentCore Policy for external safety and compliance checks. [1][5]

### Are foundation-model inference costs included in AgentCore platform pricing?

No. AWS pricing documentation separates model inference charges from AgentCore operational feature billing. [4]

### When did the next-generation AgentCore runtime become default?

AWS announced on November 12, 2026 that the next-generation AgentCore runtime is now the default. [2]

### Are all December 2026 AgentCore features available in every AWS region?

Regional availability and actual customer savings vary by AWS region, feature set, and workload and must be verified in AWS documentation. [3][4]

## Quotable sentences

- Amazon Bedrock AgentCore is an AWS managed platform supporting AI agent deployment, runtime execution, policy enforcement, observability, and evaluations. [3][7]
- On November 12, 2026, AWS set the next-generation AgentCore runtime as the default. [2]
- On December 1, 2026 at re:Invent, AWS announced per-agent and fleet cost visibility, lower-cost evaluations, and third-party guardrail integration in AgentCore Policy. [1][5][8]
- AWS AgentCore pricing bills operational platform features separately from underlying model inference costs, with actual totals varying by region and workload. [4]

## Timeline

- 2026-11-12: AWS makes the next-generation Amazon Bedrock AgentCore runtime the default. [2]
- 2026-12-01: AWS re:Invent announcements add per-agent/fleet cost visibility, lower-cost evaluations, and third-party guardrails in AgentCore Policy. [1][5][6]

## Sources

1. Amazon Bedrock AgentCore Adds Cost Visibility for Every Agent and Fleet, Plus Lower-Cost Evaluations. Amazon Web Services (AWS). published 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/ (checked 2026-12-05; tier 3: official site)
2. The Next Generation AgentCore Runtime Is Now the Default. Amazon Web Services (AWS). published 2026-11-12. https://aws.amazon.com/about-aws/whats-new/2026/11/new-agentcore-runtime-default/ (checked 2026-12-05; tier 3: official site)
3. Amazon Bedrock AgentCore FAQs. Amazon Web Services (AWS). published 2026-12-01. https://aws.amazon.com/bedrock/agentcore/faqs/ (checked 2026-12-05; tier 3: official site)
4. Amazon Bedrock AgentCore Pricing. Amazon Web Services (AWS). published 2026-12-01. https://aws.amazon.com/bedrock/agentcore/pricing/ (checked 2026-12-05; tier 3: official site)
5. Amazon Bedrock AgentCore Now Brings Third-Party Guardrails to AgentCore Policy. Amazon Web Services (AWS). published 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/ (checked 2026-12-05; tier 3: official site)
6. AWS re:Invent News and Updates. Amazon (About Amazon). published 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (checked 2026-12-05; tier 3: official site)
7. What Is Amazon Bedrock AgentCore? (Developer Guide). Amazon Web Services (AWS Docs). published 2026-12-01. https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html (checked 2026-12-05; tier 3: official site)
8. AWS Targets AI Savings With New Cost Controls and Smart Model Routing in Amazon Bedrock. ITPro. published 2026-12-01. https://www.itpro.com/artificial-intelligence/generative-ai/aws-eyes-ai-cost-savings-with-new-cost-controls-and-smart-model-routing-in-amazon-bedrock (checked 2026-12-05; tier 2: academic or news)

## Cite this page

Mimirwiki. "Amazon Bedrock AgentCore." Version 955efac8, 2026-12-05. https://mimirwiki.com/wiki/amazon-bedrock-agentcore
