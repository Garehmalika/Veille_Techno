# Outil de Veille – Small Language Models pour la médecine

[![Licence](https://img.shields.io/badge/Licence-MIT-blue.svg)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-green.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.35%2B-red.svg)](https://streamlit.io/)

## 📌 Description

Cet outil de veille technologique a été développé dans le cadre du module **MOS 4.4 – Nouvelles Technologies de l'Information et de la Communication** à l’École Centrale de Lyon. Il permet d’agréger, filtrer et visualiser des informations issues de multiples sources (flux RSS, YouTube, LinkedIn, Google Scholar) sur le thème des **Small Language Models (SLMs)** appliqués à la médecine.

L’objectif est de fournir une interface unifiée, ergonomique et modulaire pour suivre l’actualité, les publications scientifiques et les contenus pédagogiques relatifs aux SLMs, à la distillation de connaissances, à la quantification, au fine‑tuning léger (LoRA) et à l’IA embarquée (« Edge AI ») dans le domaine de la santé.

## ✨ Fonctionnalités principales

- **Agrégation de flux RSS** : 64 flux issus d’un catalogue Data Science, filtrés par catégories (SLM, distillation, IA médicale, Edge AI, Green AI) et par mots‑clés. Badge `NEW` pour les articles récents (référence : 15/01/2025).
- **Veille vidéo YouTube** : Sélection de tutoriels, conférences et cours sur les SLMs, la compression de modèles et l’IA légère. Lecteur intégré ou lien direct.
- **Suivi d’experts LinkedIn** : Profils de chercheurs et praticiens clés (S. Ruder, T. Wolf, Y. LeCun, E. Strubell, P. Liang), groupes spécialisés et newsletters. Filtrage dynamique par nom et par type.
- **Recherche d’articles scientifiques** : Intégration de Google Scholar via la bibliothèque `scholarly`. Résultats triés par année décroissante avec liens directs.
- **Architecture modulaire** : Basée sur Streamlit, chaque page est un fichier Python indépendant, facile à étendre ou personnaliser.
- **Feuille de route intégrée** : Page dédiée aux améliorations prévues (API Gmail, enrichissement RSS, tableau de bord statistique, etc.).

## 🏗 Architecture technique

| Composant          | Technologie / Bibliothèque                              |
|--------------------|---------------------------------------------------------|
| Framework principal| [Streamlit](https://streamlit.io/)                     |
| Navigation         | `streamlit_option_menu`                                |
| Flux RSS           | `rss-parser` (Python) + fichier CSV de configuration   |
| YouTube            | Intégration via iframe (HTML)                          |
| LinkedIn           | Données statiques + filtrage dynamique en Python       |
| Google Scholar     | `scholarly` (bibliothèque Python)                      |
| Gestion des dates  | `datetime`                                             |

Le code est organisé de la manière suivante :
