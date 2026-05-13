# 🕸️ Enterprise GraphRAG : Architecture & R&D Case Study

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-018bff?style=for-the-badge&logo=neo4j&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Apache AGE](https://img.shields.io/badge/Apache_AGE-D22128?style=for-the-badge&logo=apache&logoColor=white)
![LLMs](https://img.shields.io/badge/LLMs-Agentic_RAG-8A2BE2?style=for-the-badge)

> **⚠️ Avertissement de Confidentialité** : Ce dépôt est une vitrine architecturale. Le code source original a été développé dans le cadre de mon Projet de Fin d'Études en tant qu'Ingénieur R&D IA chez **Groupe ADP** et est la propriété intellectuelle de l'entreprise. Ce repo présente la structure, les concepts R&D, les choix architecturaux et les leçons apprises, sans divulguer de code propriétaire ou de données sensibles.

---

## 📖 Résumé du Projet

L'objectif de ce projet R&D était de concevoir un système **GraphRAG de bout en bout** capable de répondre à des questions complexes sur des documents métiers massifs et interconnectés. 
Face aux limites du RAG vectoriel classique (perte de contexte global, difficulté sur le raisonnement "multi-hop"), j'ai conçu et implémenté une architecture hybride (Vectoriel + Graphes de Connaissances) pilotée par des agents autonomes.

### 📊 Données & Contexte Métier
Le système a été conçu pour ingérer et réconcilier un corpus d'entreprise complexe et hétérogène :
- Documents de projets internes et de marchés.
- Manuels de maintenance.
- Documents de procédures aéroportuaires.

### 📈 Chiffres Clés & Résultats
- **Précision (Multi-hop QA)** : Passage de **55%** (RAG vectoriel classique) à **80%** (GraphRAG hybride).
- **Déploiement Souverain** : Implémentation 100% on-premise (PostgreSQL + pgvector / Apache AGE, modèles auto-hébergés sur architecture NVIDIA).
- **Évaluation** : Création d'un pipeline de benchmark automatisé sur des datasets de type HotpotQA.

---

## 🏗️ Structure Globale de l'Architecture (Mockup)

Le projet a été architecturé de manière modulaire, séparant l'ingestion, le stockage, le raisonnement et l'évaluation :

```text
graph-rag-core/
├── data/ & storage/      # Gestion de l'ingestion massive, parsers personnalisés et chunking visuel
├── embedding/            # Pipeline de vectorisation (textes et entités)
├── graph/                # Cœur du Knowledge Graph 
│   ├── _neo4j/           # Prototypage : Implémentation pour itération rapide en local
│   └── _apache_age/      # Pré-production : Implémentation via l'extension PostgreSQL
├── retriever/            # Moteurs de recherche hybride
│   ├── text2cypher/      # Traduction NLP vers requêtes graphes par LLM
│   ├── fusion/           # Algorithmes de fusion de recherche (Vector + Graph)
│   └── algorithms/       # Traversal algorithms (PageRank, Shortest Path)
├── llm/ & agent/         # Moteur de raisonnement
│   ├── prompts/          # Gestion dynamique des prompts
│   ├── memory/           # Gestion du contexte conversationnel
│   └── core/             # Agents autonomes (Chain-of-Thought, ReAct)
├── evaluation/           # Pipeline de benchmarking (Latence, Précision)
└── interface/            # Points d'entrée API et UI de test


## 🔬 Axe R&D et Use Cases

### 1. Ingestion et Extraction Sémantique
Le découpage classique par tokens détruit les relations logiques dans les documents procéduraux (marchés, maintenance). J'ai développé des `parsers` et des algorithmes capables d'extraire les entités et relations lors de l'ingestion pour peupler simultanément la base vectorielle et la base graphe.

### 2. Le défi du Text-to-Graph (Text2Cypher)
Pour interroger le graphe, j'ai développé un module traduisant le langage naturel en requêtes graphes exactes. Bien que particulièrement complexe à fiabiliser (gestion des hallucinations de schémas, validation stricte), ce module s'apparente aux problématiques très prisées du **Text-to-SQL**. C'est une brique fondamentale pour l'automatisation d'outils d'interrogation de bases de données par des LLMs.

### 3. Le basculement Agentique (ReAct)
L'une des itérations les plus riches du projet a été la transition d'un pipeline séquentiel vers une architecture **agentique (ReAct)**. Pour les requêtes nécessitant des sauts logiques, le système s'appuie sur un agent capable de :
1. Décomposer la question.
2. Interroger les bases (Vector ou Graph).
3. Évaluer si l'information récupérée est suffisante.
4. Relancer une recherche de manière autonome si nécessaire.

---

## 🛑 Les Défis Techniques et Leçons Apprises (Post-Mortem)

Dans tout projet R&D, l'ingénierie se heurte à la réalité de la production. Voici les principaux défis relevés :

* **Prototypage vs Production (Neo4j vers Apache AGE) :** Pour garantir une itération rapide et visuelle en local au début du projet, le développement a été fait sur **Neo4j**. Cependant, pour répondre aux contraintes de centralisation et de souveraineté en pré-production, j'ai dû basculer l'infrastructure sur **Apache AGE** (extension de graphe pour PostgreSQL). Cette migration a été un défi technique majeur, nécessitant d'adapter les requêtes et de pallier la jeunesse de l'écosystème AGE par rapport à Neo4j.
* **Maîtriser les Agents Autonomes :** L'implémentation d'agents ReAct a été une excellente école. J'y ai découvert la puissance de l'autonomie, mais aussi ses limites critiques en production : explosion potentielle de la latence, risques de boucles infinies de raisonnement, et complexité du prompt engineering dynamique.
* **La Fusion des Données :**
  Réconcilier les scores de similarité cosinus (Vector) avec les résultats de parcours de graphes (Graph) a nécessité la création d'algorithmes de fusion (dossier `fusion`) pour présenter au LLM le contexte le plus pertinent sans saturer sa fenêtre de contexte.

---

## 🎯 Bilan
Ce projet R&D m'a permis de prendre en main l'intégralité du cycle de vie d'un produit IA complexe. De la recherche de pointe (GraphRAG, RAG Agentique) jusqu'aux choix architecturaux de déploiement (migration AGE/PostgreSQL), j'ai pu transformer des concepts novateurs en un outil robuste adapté aux exigences d'un environnement industriel exigeant.