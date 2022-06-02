TODO: mettre des hyperlien vers les pages du wiki


## Hébergement des fichiers

| Nom | [Firebase](https://github.com/johan-perso/stickstorage/wiki/M%C3%A9thode-d'h%C3%A9bergement-des-fichiers#firebase) | [Supabase](https://github.com/johan-perso/stickstorage/wiki/M%C3%A9thode-d'h%C3%A9bergement-des-fichiers#supabase) | Local |
|--|--|--|--|
| **Description** | Utilise Firebase Storage afin d’héberger tous les fichiers dans le cloud. | Utilise Supabase Storage afin d’héberger tous les fichiers (équivalent très similaire à Firebase). | Répertorie les fichiers et dossiers de l’appareil qui héberge StickStorage. |
| **Avantages** | • 5 GB gratuit, puis 0.026$/GB<br> • Taille max de fichier illimité<br> • Protection des dossiers par MDP | • 1 GB gratuit, ou 25$ par mois pour 100 GB<br> • Protection des dossiers par mot de passe | • Stockage maximum selon votre disque<br> • Protection des dossiers et fichier par mot de passe |
| **Inconvénients** | • Lien du fichier facile à deviner<br> • L'URL de base des fichiers est plutôt longue | • Maximum 2 projets gratuit par compte<br> • Taille max de fichier de 50 MB<br> • [Trafic gratuit mit en pause après une semaine d'inactivité](https://supabase.com/pricing#:~:text=Free%20projects%20are%20paused%20after%201%20week%20of%20inactivity.) | •	Vitesse en fonction de votre connexion (nécessite un bon débit en upload) |


## Hébergement du serveur web

| Nom | [Vercel](https://github.com/johan-perso/stickstorage/wiki/H%C3%A9berger-StickStorage#h%C3%A9berger-sur-vercel) | [Heroku](https://heroku.com) | Local |
|--|--|--|--|
| **Description** | Vercel utilise les Serverless function pour démarrer le serveur web le temps de servir votre requête. |Heroku héberge votre serveur web, et le démarre quelques minutes au moment où vous lui envoyer une requête. | Vous hébergez le serveur web vous-même, tout en ayant à gérer l’infrastructure. |
| **Avantages** | • Plan gratuit, 100 GB de bande passante<br> • Utiliser GitHub pour gérer les fichiers<br> • Ajouter un nom de domaine est gratuit | • Plan gratuit, 2 TB de bande passante<br> • Utiliser GitHub pour gérer les fichiers | • Permet de réutiliser un vieil appareil (vous pouvez aussi utiliser un VPS)<br> • Vos choix, vos limites, vos décisions |
| **Inconvénients** | • Fichier de maximum 5 MB (n'utiliser par le stockage local pour les fichiers)<br> • [Démarrage non instantané](https://github.com/johan-perso/stickstorage/wiki/H%C3%A9berger-StickStorage#h%C3%A9berger-sur-vercel:~:text=Remarque%20%3A%20Pour%20les%20serveurs%20web%2C%20Vercel%20utilise%20les%20serverless%20function.%20Le%20but%20est%20d%27allumer%20un%20serveur%20uniquement%20dans%20le%20but%20de%20servir%20une%20requ%C3%AAte%2C%20puis%20de%20l%27%C3%A9teindre%20automatiquement%20apr%C3%A8s.%20Le%20temps%20requis%20pour%20d%C3%A9marrer%20le%20serveur%20reste%20n%C3%A9amoins%20plut%C3%B4t%20rapide.) et requis à chaque requête | • [Maximum de 500 MB](https://devcenter.heroku.com/articles/slug-compiler#slug-size) pour tout les fichiers du serveur<br> • Maximum de 550 heures/mois sur le plan gratuit, +450 si on vérifie son compte<br> • Vérification du compte requise pour ajouter un nom de domaine | •	Le débit en upload doit être plutôt bon, et les disques rapide<br> • Vous devez quasiment tout gérer par vous-même |