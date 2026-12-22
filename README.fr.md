![Bannière MoroccoData Copilot](assets/banners/moroccodata.svg)

# MoroccoData Copilot

[Read in English](README.md)

**Explorer les statistiques socio-économiques marocaines en langage naturel, avec des résultats traçables et une IA générative locale.**

![Projet académique](https://img.shields.io/badge/Projet_académique-EMSI-751c30)
![Code source privé](https://img.shields.io/badge/Code_source-Privé-444)
![État](https://img.shields.io/badge/État-Prototype_intégré-22734d)
![React](https://img.shields.io/badge/React-19-087ea4?logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)

[Projet](#présentation) · [Fonctionnalités](#fonctionnalités) · [Données](#données-et-sources) · [Architecture](#architecture) · [Résultats](#résultats-et-performances) · [Auteurs](#auteurs)

## Présentation

MoroccoData Copilot est un projet de fin d’année en IA et Data Engineering à l’EMSI Casablanca. Il associe un catalogue de statistiques du marché du travail, un explorateur interactif et un assistant conversationnel. Le périmètre initial couvre l’emploi, le chômage et l’activité au Maroc, avec des comparaisons internationales selon les données disponibles.

### Problème

Les données publiques sont réparties entre classeurs, publications et notes méthodologiques. Avant de comparer deux valeurs, il faut retrouver leurs définitions, unités, périodicités et ventilations. Ce travail manuel ralentit les analyses et rend les indicateurs difficiles à interpréter pour les publics non techniques.

### Solution

Un pipeline ETL harmonise les séries et conserve leur provenance dans PostgreSQL. L’explorateur React filtre les données publiées et construit des graphiques. L’assistant interprète les questions à l’aide d’un LLM local optionnel et exécute les demandes validées via LangGraph. Les résultats affichent leurs sources, périodes et unités.

## Fonctionnalités

| Fonction | Périmètre | Statut |
| --- | --- | --- |
| Catalogue et exploration | Recherche, filtres, tableaux, graphiques et export CSV | Implémenté |
| Analyse du marché du travail | Emploi, chômage strict et main-d’œuvre, avec ventilations disponibles | Implémenté |
| Comparaison et évolution | Comparaisons compatibles et séries par période | Implémenté |
| Chat et suivi | Questions libres, clarification et reprise de la dernière recherche résolue | Implémenté |
| LLM et RAG | Interprétation structurée et passages sourcés. Recherche sémantique et reformulation configurables | Implémenté, selon configuration |
| Traçabilité | Version des jeux, références sources et pages des documents | Implémenté |
| Prévision et autres domaines | Perspectives d’extension | Prévu |

## Données et sources

Le socle historique de l’*Enquête sur la main-d’œuvre* (EMO) du HCP couvre **2017–2025**. Le passage de 36 trimestres et 48 séries au format long produit **1 728 observations**. Le catalogue étendu comprend aussi des publications HCP de 2026, un historique régional et des séries internationales. La couverture dépend du jeu, de la période et de la ventilation. [Sources et contrôles du pipeline](docs/data-engineering.md).

## Architecture

React communique avec l’API FastAPI via Nginx. PostgreSQL conserve les séries et leurs versions. Docker Compose coordonne les services. LangGraph enchaîne l’interprétation, la validation, la découverte, l’exécution, le contrôle des preuves et la réponse. [Architecture technique et diagrammes UML](docs/architecture.md).

### Pipeline Data Engineering

Collecte → audit du schéma → nettoyage et normalisation → validation → import versionné → consultation analytique → visualisation et références.

### IA générative et orchestration

Le LLM local propose l’intention et les paramètres. La validation Pydantic et les contrôles métier précèdent le choix des outils. Les chiffres proviennent de lectures SQL contrôlées et de calculs sur les observations. Le RAG exploite les passages documentaires. Les embeddings locaux et pgvector permettent une recherche sémantique configurable. [Orchestration et validation](docs/architecture.md#tool-orchestration) · [Technologies et versions](docs/technologies.md).

## Aperçu de l’application

L’interface intégrée comprend une vue d’ensemble, un explorateur, une vue des observations et un espace Copilot. Elle associe des filtres, des tableaux, des graphiques et des réponses sourcées. FastAPI fournit une documentation interactive. Le [diagramme de séquence](docs/architecture.md#request-sequence) montre le parcours d’une question.

## Exemples de questions

- Quel était le taux de chômage strict au T1 2025 au Maroc ?
- Comment le taux de chômage strict a-t-il évolué du T1 2017 au T4 2025 ?
- Compare le taux de chômage strict en milieu urbain et rural au T1 2025.
- Quelle est l’évolution du taux d’activité au Maroc du T1 2020 au T4 2025 ?
- Que signifie le chômage strict et quel était le taux national au T1 2017 ?

## Défis techniques

Les formats hétérogènes nécessitent une préparation par source, puis un modèle commun. Les contrôles de période, d’unité et de ventilation protègent la comparabilité. Les réponses chiffrées conservent une référence aux observations, tandis que la validation du plan et la clarification limitent les erreurs d’interprétation du modèle. Les relances reprennent la dernière recherche résolue et tiennent compte des nouveaux filtres explicites.

## Résultats et performances

La recette interne documente **6 036 587 observations dans 82 jeux pour 52 pays**, dont **34 144 observations marocaines**, ainsi que **1 239 entrées d’indicateurs** dans le catalogue. Elle couvre les tests historiques, l’API, le navigateur et le modèle local. [Résultats documentés et limites des mesures](docs/results.md).

## Compétences

ETL, modélisation et qualité des données, analyse statistique, bases PostgreSQL, API REST, conteneurisation, intégration de LLM, RAG, orchestration de workflows, intégration frontend et backend, développement collaboratif sous Git.

## Feuille de route

Les perspectives comprennent l’élargissement à d’autres domaines économiques, l’évaluation multilingue, l’observabilité, l’évaluation automatique des réponses et l’étude d’un déploiement cloud ou d’une brique prédictive.

## Auteurs

| Auteur | Formation | Profil |
| --- | --- | --- |
| Adam ELMERABET | Étudiant en IA et Data Engineering · EMSI Casablanca | [adamovic](https://github.com/adamovic) |
| Anwar EZZIRANI | Étudiant en IA et Data Engineering · EMSI Casablanca | [AnwarEzzy](https://github.com/AnwarEzzy) |

## Disponibilité du code source

Ce dépôt présente MoroccoData Copilot, un projet académique réalisé conjointement par Adam ELMERABET et Anwar EZZIRANI. Le code source original est conservé dans un dépôt privé. Une demande d’accès peut être examinée sous réserve de l’accord des deux auteurs.
