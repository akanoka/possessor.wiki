# 🎭 SkinRestorer Implementation

Cette page détaille comment le mod **Possessor** interagit avec l'API de **SkinRestorer** pour permettre une usurpation d'identité visuelle parfaite lors de la possession d'un autre joueur ou d'un PNJ.

---

## ⚙️ Fonctionnement Technique

L'implémentation repose sur un système d'écouteur d'événements (*Event Listener*). Lorsqu'une possession est validée :
1. Le mod récupère l'UUID ou le nom de l'hôte ciblé.
2. Une requête est envoyée à l'API **SkinRestorer** pour obtenir le skin associé.
3. Le skin du "Possesseur" est mis à jour en temps réel sans nécessiter de reconnexion.

---

## 🛠️ Configuration Requise

Pour que l'implémentation fonctionne, assurez-vous d'avoir les éléments suivants installés sur votre serveur :

* **Mod SkinRestorer** (Version 2.5.0 ou supérieure recommandée).
* **Possessor Mod** (Version la plus récente).
* Un environnement **Forge** avec le bridge compatible.

