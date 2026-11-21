# ❓ FAQ & Dépannage

Retrouvez ici les réponses aux questions les plus fréquentes et les solutions aux problèmes courants.

### Où sont stockées mes clés API et mes vidéos ?
Tout est stocké **localement dans votre navigateur** (IndexedDB et LocalStorage). Vos clés ne transitent que vers les serveurs de xAI. Si vous videz le cache de votre navigateur, les projets et les clés seront effacés.

### Pourquoi mes vidéos disparaissent au bout de quelques jours ?
Les vidéos sont hébergées sur les serveurs de xAI, et les liens fournis expirent au bout de 24 heures. **Il est impératif de télécharger vos vidéos sur votre appareil** (bouton `⬇`) dès qu'elles sont générées.

### Comment télécharger les vidéos sur iPhone ?
iOS bloque le téléchargement direct des fichiers. Notre bouton `⬇` utilise l'API Web Share. Lorsque vous cliquez dessus, un menu s'ouvre : choisissez **"Enregistrer la vidéo"** pour la mettre dans votre galerie Photos.

### J'ai l'erreur "HTTP 422" ou "Load failed" lors de la génération vidéo
Cette erreur se produit si l'image de départ est trop volumineuse ou mal encodée. L'application intègre désormais un système de compression (`shrinkDataUri`) qui réduit automatiquement le poids des images avant l'envoi. Si l'erreur persiste, essayez de régénérer l'image du plan.

### La génération de vidéo est bloquée sur "File saturée"
Les serveurs de xAI sont très sollicités. L'application gère cela automatiquement en attendant (3, 6, 12 minutes...). Ne fermez pas l'onglet, l'application réessaiera toute seule.

### L'application a planté, ai-je perdu mon travail ?
Non. CINÉ-GENESIS sauvegarde automatiquement votre progression à chaque modification. Si vous rechargez la page, vous retrouverez votre projet là où vous l'aviez laissé.