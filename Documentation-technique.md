# ⚙️ Documentation Technique

Cette page s'adresse aux développeurs souhaitant comprendre l'architecture de CINÉ-GENESIS.

## 🏗️ Architecture globale
L'application est un fichier **HTML unique** (`index.html`) contenant le CSS et le JavaScript (Vanilla JS). Il n'y a pas de backend, pas de framework (comme React ou Vue), et pas de compilation nécessaire.
Le déploiement peut se faire sur n'importe quel serveur de fichiers statiques (GitHub Pages, Netlify, Vercel).

## 🌐 API externes utilisées (xAI)
L'application communique exclusivement avec l'API de xAI (`https://api.x.ai/v1`) :
*   **Texte** : Modèles `grok-4.6` ou `grok-3` pour le synopsis, scénario et dialogues.
*   **Image** : Modèle `grok-imagine-image-2.0` via l'endpoint `/images/generations` (configuré en `b64_json` pour contourner l'expiration des URLs).
*   **Vidéo** : Modèle `grok-imagine-video-1.5` via l'endpoint `/videos/generations`, avec un système de polling sur `/videos/{request_id}`.

## 💾 Stockage des données (Local-First)
Aucune donnée personnelle n'est envoyée sur nos serveurs.
*   **IndexedDB** (avec fallback sur `localStorage`) : Stocke les sessions de films (textes, paramètres).
*   **Base64** : Les images générées sont stockées directement dans la base de données sous forme de texte, ce qui permet de recharger le projet sans dépendre des liens temporaires de xAI.
*   **Clés API** : Stockées localement dans le navigateur (`localStorage`), elles ne sont jamais transmises à un tiers autre que xAI.

## ⚙️ Système de file d'attente (Rate Limiting)
Pour gérer les limitations de l'API vidéo (qui sature souvent), l'application utilise un système de file d'attente intelligent :
*   Envoi des vidéos une par une.
*   Si l'API renvoie une erreur (503 ou 429), l'application attend en utilisant des paliers exponentiels (3, 6, 12, 24 minutes...).
*   Répartition dynamique sur plusieurs clés API si l'utilisateur en a fourni plusieurs.