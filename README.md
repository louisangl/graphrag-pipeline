# 🕸️ Enterprise GraphRAG : Architecture & R&D Case Study

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-018bff?style=for-the-badge&logo=neo4j&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Apache AGE](https://img.shields.io/badge/Apache_AGE-D22128?style=for-the-badge&logo=apache&logoColor=white)
![LLMs](https://img.shields.io/badge/LLMs-Agentic_RAG-8A2BE2?style=for-the-badge)

> **⚠️ Avertissement de Confidentialité** : Ce dépôt est une vitrine architecturale. Le code source original a été développé dans le cadre de mon Projet de Fin d'Études en tant qu'Ingénieur R&D IA chez **Groupe ADP** et est la propriété intellectuelle de l'entreprise. Ce repo présente la structure, les concepts R&D, les choix architecturaux et les leçons apprises, sans divulguer de code propriétaire ou de données sensibles.

---

## 📖 Résumé du Projet

L'objectif de ce projet R&D était de concevoir un système **GraphRAG** capable de traiter des requêtes complexes sur des corpus documentaires massifs et interconnectés. 

Au lieu d'un pipeline linéaire, l'architecture est **orchestrée par un pipeline de raisonnement itératif (ReAct)**. Cette approche de *tool-augmented retrieval* permet au système de naviguer dynamiquement dans le graphe de connaissances pour résoudre des problèmes de type "multi-hop" que le RAG vectoriel classique ne peut adresser.

### 📊 Données & Contexte Métier
Le système a été conçu pour ingérer et réconcilier un corpus d'entreprise complexe et hétérogène :
- Documents de projets internes et de marchés.
- Manuels de maintenance.
- Documents de procédures aéroportuaires.

---

## 🏗️ Architecture & Flux de Données

Le schéma ci-dessous illustre le flux exact, de la requête utilisateur à la génération augmentée :

```mermaid
graph TD
    A[Utilisateur : Requête Complexe] --> B{Orchestrateur ReAct}
    B -->|1. Analyse & Planification| C[Génération de Cypher / SQL]
    C --> D[Graph Traversal - Apache AGE]
    D --> E[Récupération des Voisinages & Entités]
    B -->|2. Recherche Parallèle| F[Vector Search - pgvector]
    E & F --> G[Reranking & Fusion des Contextes]
    G --> H[Construction du Contexte Augmenté]
    H --> I[Génération LLM Finale]
    I --> J[Réponse Utilisateur]
    J -.->|Feedback / Loop| B 

```

### Exemple de Flux : Requête "Multi-hop"
**Requête :** *"Quelles sont les procédures de maintenance impactées par le nouveau marché de signalisation du Terminal 2 ?"*

1.  **Retrieval Itératif** : L'orchestrateur identifie les entités pivots : `Marché Signalisation` et `Terminal 2`.
2.  **Graph Traversal** : Le pipeline parcourt les relations `APPLICABLE_À` et `DÉPEND_DE` dans le graphe pour lier le marché aux équipements spécifiques, puis aux manuels de maintenance associés.
3.  **Context Building** : Fusion intelligente des extraits textuels (RAG Vectoriel) et de la topologie des dépendances (RAG Graphe) pour construire un prompt enrichi.

---

## 📈 Évaluation & Benchmarking

Pour valider l'apport du graphe par rapport à une approche "Naïve RAG", une procédure d'évaluation rigoureuse a été menée sur un **Golden Dataset Multi-hop** (construit à partir de cas d'usages métiers réels).

### Méthodologie d'Évaluation
Chaque réponse est soumise à un pipeline de scoring automatisé (LLM-as-a-judge) mesurant la fidélité et la précision du raisonnement.

| Métrique | RAG Vectoriel (Baseline) | GraphRAG (Final) | Impact |
| :--- | :---: | :---: | :---: |
| **Précision (Correctness)** | 55% | **80%** | **+25%** |
| **Faithfulness** (Grounding) | 62% | **88%** | **+26%** |
| **Context Recall** | 48% | **75%** | **+27%** |
| **Latence Moyenne** | 2.2s | **10.5s** | *Trade-off R&D* |

**Métriques clés détaillées :**
- **Correctness** : Capacité à extraire la chaîne de causalité exacte à travers plusieurs documents.
- **Answer Relevancy** : Pertinence de la réponse par rapport à l'intention métier initiale.
- **Graph Density Impact** : Mesure de la corrélation entre la profondeur du parcours de graphe et la qualité de la réponse.

---

## 🔬 Axe R&D et Use Cases

### 1. Ingestion et Extraction Sémantique
Le découpage classique par tokens détruit les relations logiques dans les documents procéduraux. J'ai développé des `parsers` et des algorithmes de `chunking` capables d'extraire les entités et les prédicats lors de l'ingestion pour peupler simultanément la base vectorielle et le graphe de connaissances.

### 2. Le défi du "Text-to-Graph" (Text2Cypher)
Pour interroger le graphe, j'ai implémenté un module de **traduction NLP-to-Cypher**. Ce composant gère une validation de schéma en temps réel pour éviter les hallucinations de types de relations, une problématique technique très proche du **Text-to-SQL**.

### 3. Orchestration du Raisonnement (Pipeline ReAct)
Le passage à une **boucle itérative de récupération** (*Iterative Retrieval Loop*) a été le pivot majeur. L'orchestrateur ne se contente pas de chercher des documents ; il "raisonne" sur la nécessité de retourner dans le graphe si les premières informations sont incomplètes, garantissant une complétude de réponse bien supérieure.

---

## 🛑 Les Défis Techniques et Leçons Apprises (Post-Mortem)

* **Industrialisation (Neo4j vers Apache AGE) :** Si Neo4j a permis une itération rapide en local, le basculement vers **Apache AGE** sur PostgreSQL a été nécessaire pour les besoins de pré-production. Cela a impliqué de redévelopper la couche d'abstraction des requêtes et d'optimiser les performances sur une extension plus jeune mais plus intégrée à la stack SQL souveraine.
* **Maîtrise du Tool-Augmented Retrieval :** L'implémentation du pipeline ReAct a montré l'enjeu crucial de la latence. Le défi a été de limiter les appels inutiles au LLM tout en conservant la capacité de l'orchestrateur à explorer le graphe en profondeur.
* **Fusion des Contextes :** Réconcilier les scores de similarité (Vector) avec la centralité des nœuds (Graph) a nécessité la création d'un module de `reranking` hybride pour présenter au LLM un contexte concis mais complet.

---

## 🎯 Bilan
Ce projet R&D m'a permis de piloter l'intégralité du cycle de vie d'une solution d'IA complexe. Du prototypage rapide à la migration vers une infrastructure de production souveraine, j'ai pu démontrer que l'ajout d'une structure de graphe permet de transformer un simple chatbot documentaire en un véritable **outil d'aide à la décision industrielle**.