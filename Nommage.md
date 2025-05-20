Welcome to the TTPC-GES wiki!

# 🧭 Norme de Nommage — Branches & Versions

## 🌿 Branches Git

### Branche principale
| Nom    | Rôle                                    |
|--------|-----------------------------------------|
| `main` | Dernière version stable en production   |
| `dev`  | Intégration des développements en cours |

### Branches de fonctionnalité
- **Format** : `feat/nom-fonctionnalite`
- **Exemples** :
  - `feat/authentification-jwt`
  - `feat/page-profil-utilisateur`

### Branches de correction de bug
- **Format** : `fix/nom-bug`
- **Exemples** :
  - `fix/formulaire-inscription`
  - `fix/erreur-affichage-dashboard`

### Branches de refactoring ou maintenance
- **Format** : `refacto/zone-impactee` ou `chore/tache-technique`
- **Exemples** :
  - `refacto/api-utilisateurs`
  - `chore/maj-dependances`

### Branches de tests ou expérimentations
- **Format** : `test/nom-experimentation` ou `exp/idee`
- **Exemples** :
  - `test/nouvelle-lib-upload`
  - `exp/ui-alternatif-darkmode`

---

## 🏷️ Nommage des Versions (Tags)

On suit la convention [SemVer](https://semver.org/lang/fr/) :  
**`MAJEUR.MINEUR.CORRECTIF`**

- **MAJEUR** : changement incompatible avec les versions précédentes
- **MINEUR** : ajout de fonctionnalité rétrocompatible
- **CORRECTIF** : correction de bug rétrocompatible

### Format de tag
- `v1.0.0` : version initiale
- `v2.1.3` : deuxième refonte majeure, 1 ajout mineur, 3 correctifs

### Pré-versions (optionnel)
- `v2.0.0-alpha.1`
- `v2.0.0-beta.2`
- `v2.0.0-rc.1`

---

## ✅ Bonnes pratiques

- Noms **en minuscules**, mots séparés par `-`
- Pas de noms vagues : `fix/bug` ❌ → `fix/image-non-affichee` ✅
- Toujours créer une **pull request vers `dev`**
- Taguer chaque version stable mergée dans `main`

[Norme_Nommage_Branches_Versions.pdf](https://github.com/user-attachments/files/20355476/Norme_Nommage_Branches_Versions.pdf)

