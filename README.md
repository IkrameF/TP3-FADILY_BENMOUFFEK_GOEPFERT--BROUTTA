# La boîte à excuses du dev

TP3 Automatisation — BUT INFO 3. Suivez l'énoncé du TP.

> **À compléter par l'équipe** (voir l'énoncé du TP).

## Équipe

| Nom | Rôle |

| Fadily | Proprietaire |

| Benmouffek | Membre |

| Goepfert-Broutta | Membre |

## Production

URL : https://github.com/IkrameF/TP3-FADILY_BENMOUFFEK_GOEPFERT--BROUTTA.git

Production (Vercel) : https://tp3automatisationfadilygoepfert-bro.vercel.app

Point de santé : https://tp3automatisationfadilygoepfert-bro.vercel.app/api/health

## Lancer le projet en local

_À compléter : commandes Podman (volume, conteneur, scripts SQL), `.env.local`, `npm install`, `npm run dev`._

## Tests à la main

Pour chaque fonctionnalité : « conforme » ou « écart constaté » (décrivez l'écart).

| Fonctionnalité           | Local | Production |
|--------------------------|-------|------------|
| F1 — Lister les excuses  | OK    | OK         |
| F2 — Ajouter une excuse  | OK    | OK         |
| F3 — Voter               | OK    | OK         |
| F5 — Dégainer une excuse | OK    | OK         |
| F6 — Filtrer par catégorie | OK    | OK         |
| F7 — Point de santé      | OK    | OK         |

## Réponses aux questions de la partie 1

## 1
_Les excuses sont toujours là car les données ne sont pas stockées dans le conteneur.

## 2
.env.local n'apparait pas dans git status car il est mis dans le gitignore, a la place env.example est commité car il sert d'exemple et ne contient pas de secret_

## Capture : fusion bloquée par la CI

https://github.com/IkrameF/TP3-FADILY_BENMOUFFEK_GOEPFERT--BROUTTA/pull/3
