# Legal AI Chatbot – Assistant juridique intelligent

## Présentation du projet

Legal AI Chatbot est une application web basée sur l'intelligence artificielle générative, développée dans le cadre d'un projet collaboratif à l'EPF Engineering School.

L'objectif du projet est de concevoir un assistant conversationnel spécialisé dans le domaine juridique, capable de répondre aux questions des utilisateurs en s'appuyant sur une base documentaire.

L'application combine un modèle de langage (LLM) accessible via l'API Mistral AI et une architecture RAG (Retrieval-Augmented Generation) afin de générer des réponses contextualisées à partir de documents pertinents.

## Fonctionnalités principales

- Assistant conversationnel basé sur l'intelligence artificielle générative.
- Traitement des questions en langage naturel.
- Recherche d'informations dans une base documentaire juridique.
- Génération de réponses contextualisées.
- Intégration de l'API Mistral AI.
- Communication entre le frontend, le backend et la base de données.
- Interface conversationnelle développée avec React.

## Architecture RAG

L'application repose sur une architecture Retrieval-Augmented Generation permettant d'enrichir les réponses du modèle de langage avec des informations issues d'une base documentaire.

### Principe de fonctionnement

1. L'utilisateur formule une question depuis l'interface conversationnelle.
2. Le système recherche les documents pertinents dans la base documentaire.
3. Les informations récupérées enrichissent le contexte transmis au modèle de langage.
4. Le modèle Mistral génère une réponse à partir de la question et du contexte fourni.
5. La réponse est affichée dans l'interface utilisateur.

Cette approche vise à améliorer la pertinence des réponses et à limiter les hallucinations du modèle de langage.

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| React.js | Développement du frontend |
| JavaScript | Logique applicative côté client |
| Mistral AI API | Génération de réponses |
| RAG | Recherche documentaire et enrichissement du contexte |
| LLM | Compréhension et génération de langage naturel |
| NLP | Traitement du langage naturel |
| Base de données | Stockage et exploitation des données |
| Create React App | Configuration de l'environnement frontend |
| Git / GitHub | Gestion de versions et collaboration |

## Objectifs du projet

- Développer une application intégrant un modèle de langage génératif.
- Concevoir et mettre en œuvre une architecture RAG.
- Exploiter une base documentaire pour contextualiser les réponses.
- Intégrer une API d'intelligence artificielle dans une application web.
- Assurer la communication entre les différentes couches de l'application.
- Concevoir une interface conversationnelle intuitive.
- Développer une solution d'intelligence artificielle appliquée à un domaine métier spécifique.

## Installation et lancement

### Prérequis

- Node.js
- npm
- Git


### Installer les dépendances

Depuis le répertoire contenant le fichier package.json :

    npm install

### Lancer le frontend en mode développement

    npm start

L'application frontend est accessible à l'adresse :

http://localhost:3000

### Exécuter les tests

    npm test

### Générer une version de production

    npm run build

La version optimisée de l'application est générée dans le dossier build.

## Compétences mobilisées

- Intelligence artificielle générative.
- Large Language Models (LLM).
- Retrieval-Augmented Generation (RAG).
- Natural Language Processing (NLP).
- Intégration d'API d'intelligence artificielle.
- Développement web full-stack.
- Gestion de bases de données.
- Architecture logicielle.
- Travail en équipe et développement collaboratif.

## Contexte

Projet académique collaboratif réalisé dans le cadre de la formation d'ingénieur en informatique à l'EPF Engineering School.

Ce projet illustre l'application de l'intelligence artificielle générative à une problématique métier concrète, en combinant recherche documentaire, modèles de langage et développement web.


## Avertissement

Cette application est un projet à vocation pédagogique. Les réponses générées par l'intelligence artificielle ne constituent pas des conseils juridiques professionnels et ne remplacent pas la consultation d'un spécialiste du droit.
