# ASCEND

Application perso de musculation et de nutrition, avec un système de progression façon RPG.

## Fonctions

- **Statut** : niveau, XP, rang (E → S), stats FOR / END / VIT / DIS et série de jours.
- **Quête quotidienne** : objectif protéines, calories dans la cible, 3 repas enregistrés, séance (ou jour de repos déclaré).
- **Nutrition** :
  - scan photo de l'assiette ou d'une étiquette par IA (Claude) ;
  - recherche dans une base intégrée et dans Open Food Facts ;
  - code-barres, saisie manuelle et aliments récents.
- **Training** :
  - programme Haut/Bas sur 4 jours, modifiable ;
  - séance guidée avec les charges de la dernière fois, un minuteur de repos et la détection des records ;
  - import de l'historique depuis les notes iPhone.
- **Stats** : poids, 1RM estimé par exercice, séries par groupe musculaire sur 7 jours, calories sur 14 jours.
- **Sauvegarde** : export et import JSON.

## Mise en ligne (GitHub Pages)

1. Crée un dépôt public `ascend`.
2. Envoie `index.html`, `icon.png`, `manifest.json` et `README.md` (Add file → Upload files → Commit changes).
3. Va dans Settings → Pages, puis choisis Branch `main` et `/ (root)` → Save.
4. Ouvre `https://<ton-pseudo>.github.io/ascend/` dans Safari, puis Partager → « Sur l'écran d'accueil ».

## Scan IA

- Crée une clé sur console.anthropic.com (paiement à l'usage, quelques centimes par photo).
- Colle-la dans Profil → Scan IA.
- La clé reste dans le navigateur du téléphone et n'est jamais exportée.
- Modèle par défaut : `claude-sonnet-5-5` (modifiable dans le Profil).

## Données

Tout est stocké dans le navigateur (localStorage). Rien n'est envoyé ailleurs, sauf dans deux cas :

- la photo, à l'API d'Anthropic, quand tu utilises le scan ;
- les recherches et codes-barres, à Open Food Facts.

Les données ne se synchronisent pas entre appareils : utilise l'export JSON.
