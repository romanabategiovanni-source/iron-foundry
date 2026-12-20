# Iron Foundry · Hangar 07

Jeu de gestion en 3D à la troisième personne. Développez six installations, assemblez 18 modèles de robots et choisissez parmi 15 adversaires dans trois divisions WRB.

## Jouer

Téléchargez et ouvrez `index.html` dans un navigateur compatible WebGL 2. Le fichier contient le jeu complet, sans dépendance externe. Pour le servir en local avec Python, lancez `python3 -m http.server 8000` dans le dossier du jeu et ouvrez http://localhost:8000.

## Commandes

- ZQSD, WASD ou flèches pour marcher, Maj pour courir.
- Glisser pour tourner la caméra, molette pour zoomer.
- E pour interagir, B pour la base, R pour les robots et Échap pour fermer un menu.
- Sur téléphone, utilisez le joystick et les boutons en bas de l’écran.

## Progression

L’atelier produit des crédits en continu. Le laboratoire augmente les chances de tirage et les doublons renforcent les robots. Les contrats WRB durent 15 secondes et se poursuivent pendant la gestion du hangar.

La sauvegarde est locale au navigateur et au site utilisé. Les gains hors ligne sont plafonnés à huit heures.

## Mises à jour

La version mobile hébergée séparément vérifie le fichier autonome `index.html` de la branche `main` toutes les 60 secondes lorsque le jeu est visible. Conservez ce fichier autonome et la compatibilité des sauvegardes. Une copie téléchargée directement reste à la version téléchargée.
