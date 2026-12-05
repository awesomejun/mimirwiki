---
title: "Amazon Bedrock AgentCore"
subtitle: "Управляемая платформа AWS для развёртывания ИИ-агентов, применения политик, наблюдения за их работой и её оценки"
canonical_url: https://mimirwiki.com/ru/wiki/amazon-bedrock-agentcore
language: ru
page_class: entity
revision_sha256: 756569089e0026d3c1329371f038fbbc9ae2fec4db4d4d98fe81115edf2a4d64
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ru/wiki/amazon-bedrock-agentcore.md
  txt: https://mimirwiki.com/ru/wiki/amazon-bedrock-agentcore.txt
  json: https://mimirwiki.com/ru/wiki/amazon-bedrock-agentcore.json
  jsonld: https://mimirwiki.com/ru/wiki/amazon-bedrock-agentcore.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-bedrock-agentcore
  ko: https://mimirwiki.com/ko/wiki/amazon-bedrock-agentcore
  ja: https://mimirwiki.com/ja/wiki/amazon-bedrock-agentcore
  zh: https://mimirwiki.com/zh/wiki/amazon-bedrock-agentcore
  es: https://mimirwiki.com/es/wiki/amazon-bedrock-agentcore
  de: https://mimirwiki.com/de/wiki/amazon-bedrock-agentcore
  fr: https://mimirwiki.com/fr/wiki/amazon-bedrock-agentcore
  pt: https://mimirwiki.com/pt/wiki/amazon-bedrock-agentcore
  it: https://mimirwiki.com/it/wiki/amazon-bedrock-agentcore
  hi: https://mimirwiki.com/hi/wiki/amazon-bedrock-agentcore
  ar: https://mimirwiki.com/ar/wiki/amazon-bedrock-agentcore
---

# Amazon Bedrock AgentCore

> Amazon Bedrock AgentCore предоставляет управляемую среду выполнения ИИ-агентов и средства применения политик, наблюдаемости и оценки. 12 ноября 2026 года среда выполнения нового поколения стала стандартной. 1 декабря на re:Invent 2026 AWS объявила об учёте расходов по отдельным агентам и группам агентов, снижении стоимости оценок и подключении сторонних средств контроля в AgentCore Policy. Согласно документации AWS, функции AgentCore и инференс базовых моделей тарифицируются отдельно.

Amazon Bedrock AgentCore представляет собой управляемую платформу Amazon Web Services (AWS) для развёртывания и запуска ИИ-агентов в промышленной среде, применения политик, наблюдения за их работой и её оценки.

**Также известно как:** Bedrock AgentCore, AWS AgentCore

## Ключевые факты

- **Поставщик:** Amazon Web Services (AWS) [7]
- **Основные возможности:** Среда выполнения, применение политик, наблюдаемость и оценка [7]
- **Переход на новую среду выполнения:** Среда выполнения нового поколения стала стандартной 12 ноября 2026 года [2]
- **Изменения в учёте расходов и стоимости оценок от 1 декабря 2026 года:** Учёт расходов по отдельным агентам и группам агентов, снижение стоимости оценок [1]
- **Обновление политик от 1 декабря:** Сторонние средства контроля в AgentCore Policy [5]
- **Раздельная тарификация:** Инференс моделей оплачивается отдельно от функций AgentCore [4]

## Основные сведения

- **Категория:** Управляемая платформа для эксплуатации ИИ-агентов [7]
- **Основной сервис:** Amazon Bedrock (AWS) [3]
- **Ключевая конференция:** AWS re:Invent (декабрь 2026 года) [6]
- **Управление политиками:** AgentCore Policy с поддержкой сторонних средств контроля [5]
- **Документация по тарифам:** aws.amazon.com/bedrock/agentcore/pricing [4]
- **Доступность и экономия:** Доступность зависит от региона, фактическая экономия варьируется [4]

## Назначение платформы и среда выполнения по умолчанию

Amazon Bedrock AgentCore предназначена для эксплуатации корпоративных ИИ-агентов в промышленной среде и объединяет управляемую среду выполнения, средства управления идентификацией и политиками, телеметрию и процедуры оценки.[3][7] 12 ноября 2026 года AWS сделала среду выполнения AgentCore нового поколения стандартной для новых развёртываний.[2]

## Учёт расходов и обновление средств оценки в декабре 2026 года

1 декабря 2026 года на AWS re:Invent компания AWS объявила о детализации расходов в Amazon Bedrock AgentCore по отдельным агентам и группам агентов, а также о снижении стоимости оценок. Детализация позволяет командам определять, какая часть расходов приходится на каждого агента и каждую группу агентов.[1][6][8]

Согласно документации по тарифам AWS, плата за эксплуатационные функции AgentCore, включая выполнение агентов, проверку соблюдения политик и проведение оценок, начисляется отдельно от платы за инференс базовых моделей.[4]

## AgentCore Policy и сторонние средства контроля

В отдельном объявлении от 1 декабря 2026 года AWS представила возможность подключать сторонние средства контроля непосредственно к **AgentCore Policy**. Это позволяет организациям во время работы агентов применять внешние политики безопасности, соблюдения требований и проверки содержимого наряду со встроенными средствами контроля AWS.[5]

## Доступность по регионам и различия в расходах

Доступность каждой новой функции AgentCore в регионах AWS, итоговые суммы счетов клиентов и фактическое снижение расходов в процентах зависят от архитектуры рабочих нагрузок, выбранных моделей и региональных тарифов. По объявлениям о запуске функций общие выводы об этих показателях сделать нельзя.[3][4]

## Частые вопросы

### Как AgentCore учитывает расходы по отдельным агентам и проверяет соблюдение внешних политик?

Обновления от 1 декабря 2026 года расширили учёт расходов до уровня отдельных агентов и групп агентов, снизили стоимость оценок и позволили подключать сторонние средства контроля непосредственно к AgentCore Policy для проверки соблюдения внешних требований безопасности и соответствия нормам. [1][5]

### Включена ли стоимость инференса базовых моделей в тарифы AgentCore?

Нет. Согласно документации по тарифам AWS, инференс моделей и эксплуатационные функции AgentCore оплачиваются отдельно. [4]

### Когда среда выполнения AgentCore нового поколения стала стандартной?

12 ноября 2026 года AWS объявила, что среда выполнения AgentCore нового поколения используется по умолчанию. [2]

### Доступны ли все функции AgentCore, объявленные в декабре 2026 года, во всех регионах AWS?

Доступность функций и фактическая экономия зависят от региона AWS, набора функций и рабочей нагрузки. Эти сведения нужно сверять с документацией AWS. [3][4]

## Фразы для цитирования

- Amazon Bedrock AgentCore представляет собой управляемую платформу AWS для развёртывания и выполнения ИИ-агентов, применения политик, наблюдения за работой агентов и её оценки. [3][7]
- 12 ноября 2026 года AWS сделала среду выполнения AgentCore нового поколения стандартной. [2]
- 1 декабря 2026 года на re:Invent AWS объявила о детализации расходов по отдельным агентам и группам агентов, снижении стоимости оценок и интеграции сторонних средств контроля в AgentCore Policy. [1][5][8]
- По тарифам AWS эксплуатационные функции AgentCore оплачиваются отдельно от инференса используемых моделей, а итоговые расходы зависят от региона и рабочей нагрузки. [4]

## Хронология

- 2026-11-12: AWS делает среду выполнения Amazon Bedrock AgentCore нового поколения стандартной. [2]
- 2026-12-01: На AWS re:Invent объявлено о детализации расходов по отдельным агентам и группам агентов, снижении стоимости оценок и поддержке сторонних средств контроля в AgentCore Policy. [1][5][6]

## Источники

1. Amazon Bedrock AgentCore Adds Cost Visibility for Every Agent and Fleet, Plus Lower-Cost Evaluations. Amazon Web Services (AWS). опубликовано 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/ (проверено 2026-12-05; tier 3: official site)
2. The Next Generation AgentCore Runtime Is Now the Default. Amazon Web Services (AWS). опубликовано 2026-11-12. https://aws.amazon.com/about-aws/whats-new/2026/11/new-agentcore-runtime-default/ (проверено 2026-12-05; tier 3: official site)
3. Amazon Bedrock AgentCore FAQs. Amazon Web Services (AWS). опубликовано 2026-12-01. https://aws.amazon.com/bedrock/agentcore/faqs/ (проверено 2026-12-05; tier 3: official site)
4. Amazon Bedrock AgentCore Pricing. Amazon Web Services (AWS). опубликовано 2026-12-01. https://aws.amazon.com/bedrock/agentcore/pricing/ (проверено 2026-12-05; tier 3: official site)
5. Amazon Bedrock AgentCore Now Brings Third-Party Guardrails to AgentCore Policy. Amazon Web Services (AWS). опубликовано 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/ (проверено 2026-12-05; tier 3: official site)
6. AWS re:Invent News and Updates. Amazon (About Amazon). опубликовано 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (проверено 2026-12-05; tier 3: official site)
7. What Is Amazon Bedrock AgentCore? (Developer Guide). Amazon Web Services (AWS Docs). опубликовано 2026-12-01. https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html (проверено 2026-12-05; tier 3: official site)
8. AWS Targets AI Savings With New Cost Controls and Smart Model Routing in Amazon Bedrock. ITPro. опубликовано 2026-12-01. https://www.itpro.com/artificial-intelligence/generative-ai/aws-eyes-ai-cost-savings-with-new-cost-controls-and-smart-model-routing-in-amazon-bedrock (проверено 2026-12-05; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Amazon Bedrock AgentCore." Версия 75656908, 2026-12-05. https://mimirwiki.com/ru/wiki/amazon-bedrock-agentcore
