markdown
*III. Présentation de Docker*

*III-A. Introduction*
Docker est une *plateforme de conteneurisation* qui permet de développer, livrer et exécuter des applications rapidement et efficacement. Elle utilise des conteneurs pour empaqueter tout ce dont une application a besoin pour fonctionner, y compris le code, les bibliothèques et les dépendances [[1]] [[4]].

*III-B. Différence VM / Container*
Les *machines virtuelles (VM)* et les conteneurs sont deux technologies de virtualisation, mais elles fonctionnent différemment :

- *VM* : Chaque VM exécute un système d'exploitation complet, ce qui nécessite plus de ressources. Elles sont isolées les unes des autres et peuvent exécuter différents systèmes d'exploitation sur le même matériel.
- *Conteneurs* : Les conteneurs partagent le même noyau du système d'exploitation hôte, ce qui les rend plus légers et plus rapides à démarrer. Ils sont idéaux pour le déploiement d'applications car ils consomment moins de ressources [[2]] [[5]].

*III-C. Les Basiques (récupération, exécution, personnalisation)*
*Récupération d'une image Docker*
Pour récupérer une image Docker, vous pouvez utiliser la commande suivante :
bash
docker pull <nom_de_l_image>


*Exécution d'un conteneur*
Pour exécuter un conteneur à partir d'une image, utilisez :
bash
docker run -d -p 80:80 <nom_de_l_image>


*Personnalisation d'un conteneur*
Pour personnaliser un conteneur, vous pouvez créer un `Dockerfile` qui définit les étapes de construction de votre image. Voici un exemple simple :
dockerfile
FROM php:7.4-apache
COPY . /var/www/html/


*Outils Gratuits en Ligne*
Voici quelques outils gratuits en ligne pour travailler avec Docker :

- *Play with Docker* : Un environnement en ligne pour tester Docker sans installation. Play with Docker • https://labs.play-with-docker.com/
- *Docker Hub* : Un registre d'images Docker où vous pouvez trouver et partager des images. Docker Hub • https://hub.docker.com/

*Exemple de Docker Image à Runner*
Pour exécuter un serveur Apache et phpMyAdmin, vous pouvez utiliser les commandes suivantes :

*Exécution d'Apache*
bash
docker run -d -p 80:80 httpd


*Exécution de phpMyAdmin*
bash
docker run --name myadmin -d --link mysql_db:db -p 8080:80 phpmyadmin/phpmyadmin


Avec ces commandes, vous pouvez facilement mettre en place un environnement de développement avec Apache et phpMyAdmin.
