# FoodLens — Analyse Alimentaire IA

PWA d'analyse alimentaire par intelligence artificielle (Claude API).

## Stack
- HTML/CSS/JS — fichier unique
- API Anthropic (claude-sonnet-4-6)
- PWA (manifest + service worker)
- Déploiement : Vercel (gratuit)

## Fichiers
| Fichier | Rôle |
|---|---|
| `index.html` | App complète |
| `manifest.json` | Config PWA |
| `sw.js` | Service Worker (offline) |
| `icon-192.png` | Icône PWA |
| `icon-512.png` | Icône PWA |
| `maskable-512.png` | Icône maskable Android |

## Déploiement Vercel
1. Push ce repo sur GitHub
2. Importer sur vercel.com
3. Framework : **Other**
4. Aucune config supplémentaire

## Fonctionnalités
- Analyse IA de n'importe quel produit alimentaire
- 4 modes : Équilibre, Budget, Poids, Sport
- Scores santé & budget /10
- 6 indicateurs nutritionnels avec barres visuelles
- Conseils et alternatives personnalisés
- Historique local (localStorage)
- Installable sur mobile (PWA)

## Auteur
Construit avec Claude IA
