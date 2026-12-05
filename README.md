# TP : Multibranch Pipeline

**Étudiant :** Karim El Ouahabi  
**Date :** 5 décembre 2026

Application Java de calcul avec Maven et tests JUnit. Jenkins est exécuté dans Docker et accessible localement sur le port 8083.

## Exécution locale

```bash
mvn clean verify
```

## Configuration

Maven : `Maven3`. Le fichier `Jenkinsfile` se trouve à la racine du dépôt. Le job Multibranch Pipeline utilise GitHub comme source et détecte `main`, `develop` et `feature/demo`. La validation supplémentaire est réservée à `main`.
Le webhook GitHub utilise le chemin `/github-webhook/` via ngrok.

## Captures d’exécution

### Conteneur Jenkins existant dans Docker Desktop (avant démarrage).

![docker](captures/docker.png)

### Plugins GitHub installés et activés.

![plugins](captures/plugins.png)

### Deux requêtes POST reçues avec une réponse HTTP 200 ; l’écran ne distingue pas les dépôts.

![ngrok](captures/ngrok.png)

### Détection des Jenkinsfiles et planification des trois branches.

![scan](captures/scan.png)

### Les trois branches présentent un build #1 réussi.

![branches](captures/branches.png)

### Lancement du build #2 de develop.

![develop-build](captures/develop-build.png)

### Vue de develop : build #1 avec deux tests réussis ; build #2 encore en cours au moment de la capture.

![pipeline](captures/pipeline.png)

### Build #2 de develop terminé avec succès

![Build #2 réussi](captures/develop-success.png)

La validation réservée à main est ignorée sur develop.

### Livraison initiale de type ping réussie sur GitHub.

![webhook](captures/webhook.png)

[Consulter le rapport](rapport.md).
