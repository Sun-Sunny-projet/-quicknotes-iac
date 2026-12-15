TP 1 :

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

TP 2 : 

Question 1 :
Son utilité dans les 2 groupes est de pouvoir les connecter facilement et aussi une question de sécurité 

Question 2 : 
il y a 3 bonjours en tout, /tmp/test.txt contient 2 bonjour et l'autre 1 bonjour. il est déclaratif, il est idempotent car quand on rejoue l'opération il donne le résultat une fois ou plusieurs fois.

Question 3 : 
il contient : 
# {{ ansible_managed }}
APP_ENV={{ app_env }}
APP_VERSION={{ app_version }}
DB_HOST={{ db_host }}
DB_NAME={{ db_name }}
DB_USER={{ db_user }}
DB_PASSWORD={{ db_password }}

qui permet de lui donner des possibilté de manager avec ansible d'ou le 
# {{ ansible_managed }}

Question 4 : 
elle est marqué à chaque execution car elle ne sait pas ce qu'elle fait (command) et pour l'éviter on ajoute la commande changed_when: false 

Question 5 : 
Valider un changement avant de l'appliquer. On modifie un rôle, on lance --check --diff, et on relit exactement ce qui sera touché sur les serveurs. C'est utile pour une relecture par un collègue ou une validation avant une mise en production.

