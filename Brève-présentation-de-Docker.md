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
```bash
docker run -d -p 80:80 <nom_de_l_image>
```

*Outils Gratuits en Ligne*
Voici quelques outils gratuits en ligne pour travailler avec Docker :

- *Play with Docker* : Un environnement en ligne pour tester Docker sans installation. Play with Docker • https://labs.play-with-docker.com/
- *Docker Hub* : Un registre d'images Docker où vous pouvez trouver et partager des images. Docker Hub • https://hub.docker.com/

# Exemple basique d'une image Docker légère avec Play with Docker

Voici un exemple simple avec l'image **Alpine Linux**, une image minimaliste et légère disponible sur Docker Hub.

---

## Étape 1 : Tirer et exécuter l'image Alpine

1. Accédez à [Play with Docker](https://labs.play-with-docker.com) et démarrez une session en cliquant sur **Start**.
2. Une fois dans le terminal, exécutez les commandes suivantes pour tirer et exécuter l'image Alpine :

   ```bash
   docker pull alpine
   docker run --name alpine-container -it alpine sh
   ```
* `docker pull alpine` : Télécharge l'image Alpine depuis Docker Hub.
* `docker run --name alpine-container -it alpine sh` : Lance un conteneur interactif basé sur Alpine avec un shell (sh).

Une fois la commande exécutée, vous serez directement connecté au shell du conteneur Alpine. Voici quelques commandes simples à exécuter pour vérifier son fonctionnement :

1. **Vérifier la version d'Alpine** :
```
cat /etc/alpine-release
```
**Résultat attendu** : La version d'Alpine, par exemple, 3.18.4.

2. **Lister les fichiers dans le conteneur** :
```
ls -l
```
**Résultat attendu** : Une liste minimale de fichiers et dossiers du conteneur.
3. **Tester une commande de base comme echo** :
```
echo "Hello, Play with Docker!"
```
Pourquoi utiliser Alpine ?
* **Taille réduite** : Seulement 5 MB, idéale pour les tests rapides.
* **Simplicité**: Fournit un environnement minimaliste parfait pour expérimenter avec Docker.
* **Compatibilité** : Fonctionne bien sur des plateformes limitées comme Play with Docker.
