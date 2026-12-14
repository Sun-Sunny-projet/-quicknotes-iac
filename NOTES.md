Question 1 :
Oui, pip install a été rejoué, parce que COPY . . est placé avant : en modifiant app.py, la copie change, et Docker refait toutes les étapes qui suivent, même pip install.

Question 2 : 
Si .env n'est pas exclu, COPY . . le copie dans l'image avec tous les
mots de passe. Quiconque récupère l'image peut les lire, et ils restent
dans les couches même si on les supprime ensuite. Le .dockerignore
empêche le fichier d'entrer dans le contexte de build, donc dans l'image.

Question 3 : 
Oui, la ligne « Servi par » change : elle alterne entre deux identifiants,
ceux des 2 conteneurs app. Nginx joue le rôle de reverse proxy et répartit
les requêtes entre les deux instances à tour de rôle (round-robin). Cela
répartit la charge et permet de continuer à répondre si une instance tombe.

Question 6 : 
Quand la base est arrêtée (`docker compose stop db`), `curl
http://localhost:8080/health` renvoie le code HTTP 503 (service
indisponible). L'application reste lancée mais signale qu'elle ne peut
plus joindre la base, et les conteneurs app finissent par passer en
unhealthy. Après `docker compose start db`, tout redevient healthy et
/health répond de nouveau 200, sans redémarrer l'application.