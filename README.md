# TP : Multibranch Pipeline

Étudiant : Nom Prénom (à remplacer)

Application Java de calcul avec Maven et deux tests JUnit. Jenkins exécute Checkout, Compile, Test et Package. La validation supplémentaire est réservée à main. Les branches main, develop et feature/demo sont à créer.

## Exécution locale

```bash
mvn clean verify
```

## Configuration Jenkins

Configurer Maven sous le nom `Maven3` dans Manage Jenkins > Tools. Le Jenkinsfile est à la racine. Créer un Multibranch Pipeline avec GitHub comme source.

## Captures réelles à ajouter après exécution

<!-- Décommenter les liens après ajout des images. -->
<!-- ![Pipeline](captures/pipeline.png) -->
<!-- ![Console](captures/console.png) -->
<!-- ![Webhook](captures/webhook.png) -->
<!-- ![Branches](captures/branches.png) -->

Le rapport est disponible dans `rapport.md`.
