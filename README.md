# 🌤️ Météo Data & IA Explorer

Application interactive d'exploration de données météorologiques avec visualisations et assistant IA conversationnel.

## 📋 Description

Ce projet permet d'explorer et d'analyser des données météorologiques enrichies à travers :
- **Visualisations interactives** : cartes géographiques, graphiques de prévisions, indicateurs clés
- **Assistant IA** : chatbot intelligent capable de répondre aux questions sur les données météo
- **Deux interfaces** : Streamlit (interface web complète) et Gradio (alternative légère)

## ✨ Fonctionnalités

### 📊 Visualisations
- **Carte interactive** : visualisation des températures par ville sur une carte de France
- **Graphiques de prévisions** : évolution des températures max/min par ville
- **Indicateurs clés (KPIs)** : nombre de villes, températures moyennes et maximales
- **Filtres dynamiques** : sélection par ville et par date

### 🤖 Assistant IA
- Répond aux questions sur les données météorologiques
- Utilise un modèle hybride : Gemini (cloud) avec fallback Ollama (local)
- Contexte temporel dynamique basé sur la date du jour
- Historique de conversation

### 🗃️ Exploration des données
- Affichage des données brutes en tableau
- Filtrage par ville
- Chargement optimisé avec DuckDB

## 🛠️ Technologies utilisées

- **Streamlit** : interface web principale
- **Gradio** : interface alternative
- **Plotly** : visualisations interactives
- **DuckDB** : chargement et traitement des données Parquet
- **LiteLLM** : abstraction pour les modèles de langage
- **Pandas** : manipulation des données
- **Python 3.9+**

## 📦 Installation

### Prérequis
- Python 3.9 ou supérieur
- `uv` (gestionnaire de paquets) ou `pip`

### Installation des dépendances

Avec `uv` (recommandé) :
```bash
uv sync
```

Avec `pip` :
```bash
pip install -r requirements.txt
```

### Configuration

1. **Clé API Gemini** (optionnel, pour l'assistant IA cloud) :
   - Créez un fichier `.env` à la racine du projet :
   ```bash
   GEMINI_API_KEY=votre_cle_api
   ```
   - Ou configurez-la dans `.streamlit/secrets.toml` pour Streamlit :
   ```toml
   GEMINI_API_KEY = "votre_cle_api"
   ```

2. **Ollama** (optionnel, pour le mode local) :
   - Installez [Ollama](https://ollama.ai/)
   - Téléchargez un modèle (ex: `ollama pull mistral`)
   - Le chatbot basculera automatiquement sur Ollama si Gemini n'est pas disponible

3. **Données** :
   - Placez vos fichiers Parquet dans le dossier `data/processed/`
   - L'application charge automatiquement le fichier le plus récent

## 🚀 Utilisation

### Interface Streamlit

```bash
streamlit run app_streamlit.py
```

L'application s'ouvrira dans votre navigateur à l'adresse `http://localhost:8501`

**Fonctionnalités** :
- **Onglet Visualisations** : cartes, graphiques et KPIs
- **Onglet Données** : exploration des données brutes
- **Onglet Assistant IA** : conversation avec le chatbot

### Interface Gradio

```bash
python app_gradio.py
```

L'application s'ouvrira dans votre navigateur à l'adresse `http://localhost:7860`

**Fonctionnalités similaires** avec une interface Gradio.

## 📁 Structure du projet

```
tp3_chatbot/
├── app_streamlit.py          # Application Streamlit principale
├── app_gradio.py             # Application Gradio alternative
├── main.py                   # Point d'entrée (si applicable)
├── pyproject.toml            # Configuration du projet et dépendances
├── README.md                 # Ce fichier
├── utils/
│   ├── data.py              # Chargement et filtrage des données
│   ├── charts.py            # Fonctions de visualisation (Plotly)
│   └── chatbot.py           # Classe DataChatbot (IA)
├── data/
│   └── processed/           # Fichiers Parquet de données météo
└── .streamlit/
    └── secrets.toml         # Configuration Streamlit (clés API)
```

## 🔧 Modules

### `utils/data.py`
- `load_data()` : charge les données Parquet via DuckDB
- `filter_data()` : applique des filtres au DataFrame

### `utils/charts.py`
- `create_meteo_map()` : génère une carte interactive des températures
- `create_line_chart()` : crée un graphique de prévisions par ville
- `create_histogram()` : histogramme générique

### `utils/chatbot.py`
- `DataChatbot` : classe principale du chatbot
  - Modèle principal : Gemini (cloud)
  - Modèle de secours : Ollama (local)
  - Contexte dynamique avec date du jour
  - Historique de conversation

## 💡 Exemples d'utilisation

### Questions pour l'assistant IA

- "Quelle ville sera la plus chaude demain ?"
- "Quelle est la température moyenne à Paris ?"
- "Affiche les données pour Avignon"
- "Quelles sont les villes avec les températures les plus basses ?"

### Filtres disponibles

- **Par ville** : sélection multiple de villes à analyser
- **Par date** : sélection d'une date pour la visualisation sur carte

## 🔄 Mode hybride (Cloud + Local)

Le chatbot utilise une approche hybride :

1. **Tentative avec Gemini** (cloud) : rapide et puissant
2. **Fallback sur Ollama** (local) : si Gemini n'est pas disponible (quota, connexion, etc.)

Cela garantit que l'application fonctionne même sans connexion internet ou clé API.

## 📝 Format des données

Les données doivent être au format Parquet avec au minimum les colonnes suivantes :
- `date` : date de la prévision
- `original_city_name` : nom de la ville
- `latitude` / `longitude` : coordonnées géographiques
- `temperature_max` / `temperature_min` : températures

## 🐛 Dépannage

### Erreur : "Aucun fichier de données trouvé"
- Vérifiez que des fichiers `.parquet` sont présents dans `data/processed/`

### Le chatbot ne répond pas
- Vérifiez votre clé API Gemini dans `.env` ou `.streamlit/secrets.toml`
- Ou installez Ollama pour le mode local

### Erreur de chargement des données
- Vérifiez que le fichier Parquet est valide
- Vérifiez que DuckDB est correctement installé

## 📄 Licence

Ce projet est un travail académique (TP3 - IPSSI OpenData).

## 👤 Auteur

Aymane Hajli

## 🙏 Remerciements

- Données météorologiques enrichies du TP2
- Modèles IA : Google Gemini et Mistral (via Ollama)

