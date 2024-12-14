# Présentation de GitHub et Commandes de Base

GitHub est une plateforme de gestion de code source et de collaboration qui permet de travailler sur des projets de développement logiciel en équipe. Ce guide vous présente les bases de GitHub à travers un exemple concret : la création et la gestion d'une application Single Page Application (SPA) basique en Bootstrap 5 pour le cours de Cloud Computing.

---

## Objectifs
- Comprendre les bases de Git et GitHub.
- Apprendre les commandes essentielles de Git.
- Appliquer ces connaissances pour gérer un projet SPA en Bootstrap 5.

---

## Prérequis
- Un compte GitHub.
- Git installé sur votre machine.
- Connaissances de base en HTML, CSS et JavaScript.

---

## Étape 1 : Initialisation d'un projet Git

### 1.1. Créez le projet localement
1. Créez un dossier nommé `bootstrap5-spa` sur votre machine.
2. Ajoutez un fichier `index.html` avec le contenu suivant :

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bootstrap 5 SPA</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
    <div class="container text-center mt-5">
        <h1>Bienvenue sur notre SPA!</h1>
        <p>Cette page utilise Bootstrap 5.</p>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### 1.2. Initialisez Git
Dans le terminal, accédez au dossier du projet et exécutez :

```bash
cd bootstrap5-spa
git init
```

Cela crée un dépôt Git local.

---

## Étape 2 : Ajout et Validation des Fichiers

### 2.1. Vérifiez l'état du dépôt
Utilisez la commande :

```bash
git status
```

Cela affiche les fichiers non suivis.

### 2.2. Ajoutez les fichiers au suivi
Ajoutez le fichier `index.html` :

```bash
git add index.html
```

### 2.3. Faites une première validation (commit)
Enregistrez vos modifications dans l'historique :

```bash
git commit -m "Initial commit: Added index.html"
```

---

## Étape 3 : Publiez sur GitHub

### 3.1. Créez un dépôt GitHub
1. Connectez-vous à GitHub.
2. Cliquez sur **New Repository**.
3. Nommez-le `bootstrap5-spa` et cliquez sur **Create Repository**.

### 3.2. Liez le dépôt local au dépôt distant
Dans le terminal, exécutez :

```bash
git remote add origin https://github.com/<votre-utilisateur>/bootstrap5-spa.git
git branch -M main
git push -u origin main
```

Remplacez `<votre-utilisateur>` par votre nom d'utilisateur GitHub.

---

## Étape 4 : Collaboration et Commandes Avancées

### 4.1. Récupérer des modifications (pull)
Si un collaborateur apporte des modifications, utilisez :

```bash
git pull origin main
```

### 4.2. Créer une nouvelle branche
Pour travailler sur une fonctionnalité spécifique :

```bash
git checkout -b nouvelle-fonctionnalite
```

### 4.3. Fusionner une branche dans `main`
Après avoir terminé une fonctionnalité :

```bash
git checkout main
git merge nouvelle-fonctionnalite
```

---

## Étape 5 : Déploiement sur GitHub Pages

1. Activez GitHub Pages dans les paramètres du dépôt GitHub.
2. Définissez la branche `main` comme source.
3. Accédez à votre site à l'adresse : `https://<votre-utilisateur>.github.io/bootstrap5-spa/`.

---

## Commandes Résumées

| Commande                  | Description                                      |
|---------------------------|--------------------------------------------------|
| `git init`               | Initialise un dépôt Git local.                  |
| `git status`             | Affiche l'état des fichiers dans le dépôt.      |
| `git add <fichier>`      | Ajoute un fichier au suivi.                     |
| `git commit -m "msg"`   | Enregistre les modifications avec un message.   |
| `git remote add origin`  | Lie le dépôt local au dépôt GitHub.             |
| `git push`               | Envoie les modifications au dépôt distant.      |
| `git pull`               | Récupère les dernières modifications distantes. |
| `git checkout -b <nom>`  | Crée et passe à une nouvelle branche.           |
| `git merge <nom>`        | Fusionne une branche dans la branche courante.  |

---

## Conclusion
En suivant ces étapes, vous avez appris à utiliser Git et GitHub pour gérer un projet SPA basique. Vous êtes maintenant prêt à collaborer efficacement dans des environnements cloud et à gérer vos projets de manière professionnelle.
