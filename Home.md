# 🐾 TTPC-GES — Gestion de Pension Canine & Féline

Bienvenue sur le dépôt officiel de **TTPC-GES**, l'application de gestion dédiée à la pension **Tendres Truffes**.  
Cette application permet de suivre les animaux accueillis, leurs mouvements d'entrée et de sortie, ainsi que d'importer/exporter les données au format CSV.

---

## ✨ Fonctionnalités principales

- 🐶 Gestion des animaux : ajout, modification, suppression
- 📅 Suivi des mouvements : entrée, sortie, décès
- 🔍 Recherche rapide dans les tableaux
- 📁 Import/export des données au format CSV
- 🖥️ Interface graphique intuitive en Java Swing
- 🧠 Champs de saisie intelligents : dates, listes déroulantes, validations

---

## 🛠️ Technologies utilisées

- **Java** — Application de bureau
- **Java Swing** — Interface graphique
- **Maven** — Gestionnaire de projet
- **Inno Setup** — Création de l'installateur Windows

---

## 🚀 Installation

### Utilisateurs

1. Téléchargez et exécutez le fichier `TTPC-GES-Setup.exe` (installateur Windows généré avec Inno Setup)
2. Suivez les instructions à l’écran
3. Un raccourci vers TTPC-GES sera placé sur le bureau

### Développeurs

Pour lancer l’application sans l’installateur :

```bash
git clone https://github.com/LePaulM/TTPC-GES.git
cd TTPC-GES
mvn clean package
java -jar target/ttpc-ges-1.0.jar
```
---
## 📂 Structure du projet
```
TTPC-GES/
├── src/                # Code source Java
├── target/             # Fichiers compilés
├── .gitignore
├── pom.xml             # Fichier de configuration Maven
└── README.md           # Page d’accueil
```
## 📄 Licence
Ce projet est sous licence MIT. Voir le fichier LICENSE pour plus d’informations.