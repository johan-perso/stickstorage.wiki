TODO: mettre des hyperlien vers les pages du wiki


## Hébergement des fichiers

| Nom | [Firebase]() | [Supabase]() | Local |
|--|--|--|--|
| **Description** | Utilise Firebase Storage afin d’héberger tous les fichiers dans le cloud. | Utilise Supabase Storage afin d’héberger tous les fichiers (équivalent très similaire à Firebase). | Répertorie les fichiers et dossiers de l’appareil qui héberge StickStorage. |
| **Avantages** | • 5 GB gratuit, puis 0.026$/GB<br> • Taille max de fichier illimité<br> • Protection des dossiers par MDP | • 1 GB gratuit, ou 25$ par mois pour 100 GB<br> • Protection des dossiers par mot de passe | • Stockage maximum selon votre disque<br> • Protection des dossiers et fichier par mot de passe |
| **Inconvénients** | • Lien du fichier facile à deviner<br> • L'URL de base des fichiers est plutôt longue | • Maximum 2 projets gratuit par compte<br> • Taille max de fichier de 50 MB<br> • [Trafic gratuit mit en pause après une semaine d'inactivité](https://supabase.com/pricing#:~:text=Free%20projects%20are%20paused%20after%201%20week%20of%20inactivity.) | •	Vitesse en fonction de votre connexion (nécessite un bon débit en upload) |


## Hébergement du serveur web

| Nom | [Vercel]() | [Heroku]() | Local |
|--|--|--|--|
| **Description** | Vercel utilise les Serverless function pour démarrer le serveur web le temps de servir votre requête. |Heroku héberge votre serveur web, et le démarre quelques minutes au moment où vous lui envoyer une requête. | Vous héberger le serveur web vous-même, tout en ayant à gérer l’infrastructure. |
| **Avantages** | • Plan gratuit, 100 GB de bande passante<br> • Utiliser GitHub pour gérer les fichiers<br> • Ajouter un nom de domaine est gratuit | • Plan gratuit, 2 TB de bande passante<br> • Utiliser GitHub pour gérer les fichiers | • Permet de réutiliser un vieil appareil (vous pouvez aussi utiliser un VPS)<br> • Vos choix, vos limites, vos décisions |
| **Inconvénients** | • Fichier de maximum 5 MB (n'utiliser par le stockage local pour les fichiers)<br> • [Démarrage non instantané](expliquer-que-cest-du-serverless-ptdrr) et requis à chaque requête | • [Maximum de 500 MB](https://devcenter.heroku.com/articles/slug-compiler#slug-size) pour tout les fichiers du serveur<br> • Maximum de 550 heures/mois sur le plan gratuit, +450 si on vérifie son compte<br> • Vérification du compte requise pour ajouter un nom de domaine | •	Le débit en upload doit être plutôt bon, et les disques rapide<br> • Vous devez quasiment tout gérer par vous-même |