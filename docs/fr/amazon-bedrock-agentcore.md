---
title: "Amazon Bedrock AgentCore"
subtitle: "Plateforme gérée par AWS pour le déploiement, la gouvernance, l’observabilité et l’évaluation des agents d’IA"
canonical_url: https://mimirwiki.com/fr/wiki/amazon-bedrock-agentcore
language: fr
page_class: entity
revision_sha256: e13e01f82cc7e674cc2f919709b26d31258601b1f53ea00157333eac0c0da1f8
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/amazon-bedrock-agentcore.md
  txt: https://mimirwiki.com/fr/wiki/amazon-bedrock-agentcore.txt
  json: https://mimirwiki.com/fr/wiki/amazon-bedrock-agentcore.json
  jsonld: https://mimirwiki.com/fr/wiki/amazon-bedrock-agentcore.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-bedrock-agentcore
  ko: https://mimirwiki.com/ko/wiki/amazon-bedrock-agentcore
  ja: https://mimirwiki.com/ja/wiki/amazon-bedrock-agentcore
  zh: https://mimirwiki.com/zh/wiki/amazon-bedrock-agentcore
  es: https://mimirwiki.com/es/wiki/amazon-bedrock-agentcore
  de: https://mimirwiki.com/de/wiki/amazon-bedrock-agentcore
  pt: https://mimirwiki.com/pt/wiki/amazon-bedrock-agentcore
  ru: https://mimirwiki.com/ru/wiki/amazon-bedrock-agentcore
  it: https://mimirwiki.com/it/wiki/amazon-bedrock-agentcore
  hi: https://mimirwiki.com/hi/wiki/amazon-bedrock-agentcore
  ar: https://mimirwiki.com/ar/wiki/amazon-bedrock-agentcore
---

# Amazon Bedrock AgentCore

> Amazon Bedrock AgentCore fournit un environnement d’exécution, des fonctions d’application des politiques, des outils d’observabilité et des évaluations pour les agents d’IA. Le 12 novembre 2026, AWS a fait de l’environnement d’exécution de nouvelle génération l’environnement par défaut. Le 1er décembre, à re:Invent 2026, AWS a annoncé le suivi des coûts par agent et par parc d’agents, des évaluations moins coûteuses et l’intégration de garde-fous tiers à AgentCore Policy. AWS facture séparément les fonctions opérationnelles d’AgentCore et l’inférence des modèles de fondation.

Amazon Bedrock AgentCore est une plateforme gérée par Amazon Web Services (AWS) qui permet de déployer, d’exécuter, de superviser et d’évaluer des agents d’IA en production, ainsi que d’en encadrer le fonctionnement par des politiques.

**Aussi connu sous le nom de:** Bedrock AgentCore, AWS AgentCore

## Faits clés

- **Fournisseur:** Amazon Web Services (AWS) [7]
- **Principales fonctions:** Exécution, politiques, observabilité et évaluations [7]
- **Évolution de l’environnement d’exécution:** L’environnement de nouvelle génération est devenu celui par défaut le 12 novembre 2026 [2]
- **Coûts : mise à jour du 1er décembre 2026:** Suivi des coûts par agent et par parc, et évaluations moins coûteuses [1]
- **Politiques : mise à jour du 1er décembre:** Garde-fous tiers dans AgentCore Policy [5]
- **Facturation distincte:** L’inférence des modèles est facturée séparément d’AgentCore [4]

## Informations de base

- **Catégorie:** Plateforme gérée d’exploitation d’agents d’IA [7]
- **Service parent:** Amazon Bedrock (AWS) [3]
- **Événement de référence:** AWS re:Invent (décembre 2026) [6]
- **Couche de gouvernance:** AgentCore Policy (prise en charge des garde-fous tiers) [5]
- **Référence tarifaire:** aws.amazon.com/bedrock/agentcore/pricing [4]
- **Disponibilité et économies:** La disponibilité varie selon la région et les économies réelles peuvent varier [4]

## Périmètre de la plateforme et environnement d’exécution par défaut

Amazon Bedrock AgentCore est conçu pour exécuter des agents d’IA d’entreprise en production. La plateforme réunit un environnement d’exécution géré, des mécanismes de contrôle des identités et d’application des politiques, des fonctions de télémétrie et des processus d’évaluation.[3][7] Le 12 novembre 2026, AWS a fait de l’environnement d’exécution AgentCore de nouvelle génération l’environnement par défaut pour les nouveaux déploiements.[2]

## Suivi des coûts et évaluations en décembre 2026

Lors d’AWS re:Invent, le 1er décembre 2026, AWS a annoncé pour Amazon Bedrock AgentCore le suivi des coûts par agent et par parc d’agents, ainsi que des évaluations moins coûteuses. Les équipes peuvent ainsi attribuer les dépenses à un agent donné ou à un parc regroupant plusieurs agents.[1][6][8]

La documentation tarifaire d’AWS distingue les frais liés aux fonctions opérationnelles d’AgentCore, comme l’exécution des agents, la vérification des politiques et les évaluations, des frais d’inférence des modèles de fondation sous-jacents.[4]

## AgentCore Policy et garde-fous tiers

Dans une annonce distincte du 1er décembre 2026, AWS a annoncé la possibilité d’intégrer des garde-fous tiers directement à **AgentCore Policy**. Les organisations peuvent ainsi appliquer, au moment de l’exécution, des politiques externes de sécurité, de conformité et d’inspection des contenus en complément des contrôles natifs d’AWS.[5]

## Disponibilité régionale et variabilité des coûts

La disponibilité effective de chaque nouvelle fonctionnalité d’AgentCore dans les régions AWS, le montant final des factures et les pourcentages de réduction des coûts effectivement obtenus dépendent de l’architecture des charges de travail, des modèles choisis et des grilles tarifaires régionales. Les annonces de lancement ne permettent pas de généraliser ces données.[3][4]

## Questions fréquentes

### Comment AgentCore assure-t-il le suivi des coûts par agent et la vérification des politiques de tiers ?

Les mises à jour du 1er décembre 2026 ont ajouté le suivi des coûts par agent et par parc ainsi que des évaluations moins coûteuses. Elles ont également intégré des garde-fous tiers directement à AgentCore Policy pour effectuer des contrôles externes de sécurité et de conformité. [1][5]

### Les coûts d’inférence des modèles de fondation sont-ils inclus dans la tarification d’AgentCore ?

Non. La documentation tarifaire d’AWS distingue les frais d’inférence des modèles de la facturation des fonctions opérationnelles d’AgentCore. [4]

### Quand l’environnement d’exécution AgentCore de nouvelle génération est-il devenu celui par défaut ?

Le 12 novembre 2026, AWS a annoncé que l’environnement d’exécution AgentCore de nouvelle génération était désormais celui par défaut. [2]

### Toutes les fonctionnalités d’AgentCore annoncées en décembre 2026 sont-elles disponibles dans chaque région AWS ?

La disponibilité et les économies réelles pour les clients varient selon la région AWS, les fonctionnalités et la charge de travail. Ces éléments doivent être vérifiés dans la documentation d’AWS. [3][4]

## Phrases citables

- Amazon Bedrock AgentCore est une plateforme gérée par AWS qui permet de déployer et d’exécuter des agents d’IA, d’appliquer des politiques et de disposer de fonctions d’observabilité et d’évaluation. [3][7]
- Le 12 novembre 2026, AWS a fait de l’environnement d’exécution AgentCore de nouvelle génération l’environnement par défaut. [2]
- Le 1er décembre 2026, à re:Invent, AWS a annoncé le suivi des coûts par agent et par parc, des évaluations moins coûteuses et l’intégration de garde-fous tiers à AgentCore Policy. [1][5][8]
- AWS facture les fonctions opérationnelles d’AgentCore séparément de l’inférence des modèles sous-jacents. Le montant total varie selon la région et la charge de travail. [4]

## Chronologie

- 2026-11-12: AWS fait de l’environnement d’exécution Amazon Bedrock AgentCore de nouvelle génération l’environnement par défaut. [2]
- 2026-12-01: À re:Invent, AWS annonce le suivi des coûts par agent et par parc, des évaluations moins coûteuses et l’intégration de garde-fous tiers à AgentCore Policy. [1][5][6]

## Sources

1. Amazon Bedrock AgentCore Adds Cost Visibility for Every Agent and Fleet, Plus Lower-Cost Evaluations. Amazon Web Services (AWS). publié 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/ (consulté 2026-12-05; tier 3: official site)
2. The Next Generation AgentCore Runtime Is Now the Default. Amazon Web Services (AWS). publié 2026-11-12. https://aws.amazon.com/about-aws/whats-new/2026/11/new-agentcore-runtime-default/ (consulté 2026-12-05; tier 3: official site)
3. Amazon Bedrock AgentCore FAQs. Amazon Web Services (AWS). publié 2026-12-01. https://aws.amazon.com/bedrock/agentcore/faqs/ (consulté 2026-12-05; tier 3: official site)
4. Amazon Bedrock AgentCore Pricing. Amazon Web Services (AWS). publié 2026-12-01. https://aws.amazon.com/bedrock/agentcore/pricing/ (consulté 2026-12-05; tier 3: official site)
5. Amazon Bedrock AgentCore Now Brings Third-Party Guardrails to AgentCore Policy. Amazon Web Services (AWS). publié 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/ (consulté 2026-12-05; tier 3: official site)
6. AWS re:Invent News and Updates. Amazon (About Amazon). publié 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (consulté 2026-12-05; tier 3: official site)
7. What Is Amazon Bedrock AgentCore? (Developer Guide). Amazon Web Services (AWS Docs). publié 2026-12-01. https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html (consulté 2026-12-05; tier 3: official site)
8. AWS Targets AI Savings With New Cost Controls and Smart Model Routing in Amazon Bedrock. ITPro. publié 2026-12-01. https://www.itpro.com/artificial-intelligence/generative-ai/aws-eyes-ai-cost-savings-with-new-cost-controls-and-smart-model-routing-in-amazon-bedrock (consulté 2026-12-05; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Amazon Bedrock AgentCore." Version e13e01f8, 2026-12-05. https://mimirwiki.com/fr/wiki/amazon-bedrock-agentcore
