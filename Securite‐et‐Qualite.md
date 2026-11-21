# 🛡️ Sécurité et Qualité

CINÉ-GENESIS est conçu comme une application "Local-First" (priorité au local). Cette page détaille les mesures mises en place pour garantir la sécurité de vos données et la qualité des générations, même face aux imprévus de l'API.

---

## 🔒 1. Sécurité et Confidentialité

### Où vont mes données ?
- **Aucun serveur intermédiaire** : L'application est un fichier statique. Elle communique **directement** avec les serveurs de xAI. Aucune donnée (texte, image, clé API) ne transite par un serveur tiers contrôlé par le développeur.
- **Clés API** : Vos clés xAI sont stockées **uniquement** dans le stockage local de votre navigateur (`localStorage`). Elles ne sont jamais partagées.
- **Vie privée** : L'application ne contient aucun traceur (tracker), aucun script d'analyse (Analytics) et ne collecte aucune statistique d'utilisation.

### Sécurisation du code
- **Protection contre les failles XSS** : Toutes les entrées utilisateur (synopsis, descriptions, dialogues) sont systématiquement échappées via des fonctions dédiées (`esc()`, `san()`) avant d'être affichées. Cela empêche l'injection de code malveillant dans l'interface.
- **Isolation des requêtes** : Les requêtes vers l'API xAI sont envoyées avec les bons en-têtes (`Content-Type: application/json`) pour éviter les attaques de type CSRF.

### ⚠️ Bonnes pratiques pour l'utilisateur
1. N'utilisez pas l'application sur un ordinateur partagé ou public si vous y stockez vos clés API.
2. Si vous videz le cache de votre navigateur, vos clés et vos projets locaux seront effacés.
3. Ne partagez jamais votre fichier `index.html` s'il a été modifié pour y intégrer vos clés en dur (bien que l'application utilise un champ de saisie sécurisé pour éviter cela).

---

## ⚙️ 2. Qualité et Fiabilité (Robustesse)

### Gestion des erreurs de l'API (Résilience)
Les API d'IA (surtout vidéo) sont souvent surchargées. CINÉ-GENESIS intègre un système de défense automatique :
- **File d'attente intelligente** : En cas d'erreur `503 Service Unavailable` ou `429 Too Many Requests`, l'application ne plante pas. Elle met le plan en attente et réessaie automatiquement avec des délais progressifs (3, 6, 12, 24 minutes).
- **Rotation multi-clés** : Si vous avez fourni plusieurs clés API, l'application bascule automatiquement sur une autre clé si l'une d'elles atteint sa limite de requêtes ou est invalide.
- **Repli (Fallback)** : Si le stockage principal du navigateur (`IndexedDB`) échoue (par exemple en navigation privée), l'application bascule automatiquement sur un stockage de secours (`localStorage`) pour ne pas perdre votre travail.

### Optimisation des images et des requêtes
- **Compression automatique** : Avant d'envoyer une image de référence à l'API vidéo, l'application analyse son poids (Base64). Si elle dépasse une certaine taille (6 Mo), elle est redimensionnée via un `<canvas>` HTML. Cela évite les erreurs de type "Load failed" ou "HTTP 422".
- **Génération asynchrone** : Les conversions d'images (URL vers Base64) se font en arrière-plan, garantissant que l'interface ne gèle jamais pendant que l'IA travaille.

### Assurance Qualité (QA) de l'interface
- **Sauvegarde continue** : Chaque modification (changement de texte, génération d'image) est sauvegardée automatiquement dans la base de données locale, avec un système anti-rebond (debounce) pour éviter d'écrire sur le disque à chaque frappe au clavier.
- **Compatibilité multiplateforme** : L'interface est entièrement "responsive" (adaptée aux mobiles). Le mécanisme de téléchargement détecte spécifiquement les appareils iOS (iPhone/iPad) pour utiliser l'API native de partage d'Apple (`navigator.share`), contournant les blocages de Safari.

---

## 🧪 3. Comment vérifier la qualité de vos générations ?

1. **Cohérence des personnages** : L'application utilise un système de "Référence Image". Le portrait du personnage est envoyé avec les prompts des scènes et des plans pour que l'IA garde le même visage.
2. **Résolution des vidéos** : Les vidéos sont générées en résolution 720p. Si vous constatez une qualité visuelle dégradée, vérifiez que le plan (l'image de départ) est bien net et de bonne qualité avant de lancer la génération vidéo.
3. **Journal technique** : En cas de doute, ouvrez le panneau "Journal" en haut à droite de l'application. Toutes les requêtes, les temps de réponse et les erreurs de l'API y sont consignés en temps réel pour faciliter le débogage.