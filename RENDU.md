## Partie 9 : Questions de synthèse

### 1. Pourquoi le fichier du modèle n'est-il pas dans le dépôt Git ? Qu'est-ce qui y est à la place ?

Le fichier du modèle GGUF est volumineux (environ 2 Go). Il est stocké dans Amazon S3 pour éviter d'alourdir le dépôt Git.

À sa place, le dépôt contient le fichier `deploy/modele.env`, qui indique le nom du modèle, son chemin S3 et son empreinte SHA-256.

### 2. À quoi sert l'empreinte SHA-256 ? Que se passerait-il si quelqu'un remplaçait le fichier dans S3 sans changer `deploy/modele.env` ?

L'empreinte SHA-256 permet de vérifier l'intégrité du fichier téléchargé.

Si le fichier dans S3 est modifié, son empreinte ne correspondra plus à celle enregistrée dans `deploy/modele.env`. Lors du téléchargement et de la vérification, le pipeline échouera et empêchera le déploiement du modèle modifié.

### 3. Pourquoi générer une URL d'envoi dans CloudShell plutôt que de coller des identifiants AWS dans Colab ?

Une URL présignée permet d'envoyer temporairement un fichier vers S3 sans partager les identifiants AWS.

Elle limite l'autorisation à une opération précise, sur un objet précis et pendant une durée limitée. Cela réduit les risques de fuite des identifiants AWS.

### 4. Le chemin S3 contient déjà la version (v1, v2). À quoi sert alors le versionnage du bucket ?

Les chemins v1 et v2 permettent de distinguer les différentes versions du modèle.

Le versionnage du bucket S3 permet de conserver les anciennes versions d'un même objet, même lorsqu'il est remplacé ou supprimé accidentellement. Il facilite ainsi la restauration des fichiers.

### 5. Pourquoi le retour à v1 a-t-il été si rapide ? Que faudrait-il prévoir si l'on déployait 20 versions successives ?

Le retour à `eps-assistant:v1` a été rapide, car le modèle était déjà installé dans Ollama. Il n'était donc pas nécessaire de le télécharger depuis S3 ni de le recréer.

Avec 20 versions successives, il faudrait surveiller l'espace disque de l'instance EC2, supprimer les anciens modèles inutilisés dans Ollama et conserver les versions nécessaires dans S3 pour permettre un rollback.
## Bonus A - Bascule directe entre v1 et v2

La bascule directe entre eps-assistant:v1 et
mon-assistant:v2 a été réalisée depuis l'instance EC2,
sans nouveau commit ni reconstruction de l'image Docker.

Les deux modèles ont répondu à la même question
sur la procédure d'inscription.
Le nom du modèle est affiché sous chaque réponse.
### 10.5 - Bascule directe ou bascule par commit ?

**Quel modèle était en service après le dernier commit,
et pourquoi ?**

Le modèle mon-assistant:v2 était en service après
le dernier commit, car le pipeline CI/CD utilise
la configuration définie dans deploy/modele.env.

**Pourquoi préfère-t-on la bascule par commit
en production ?**

La bascule par commit garantit la traçabilité,
l'automatisation, la reproductibilité et l'exécution
des tests avant le déploiement. Elle facilite également
le rollback et la synchronisation entre GitHub et EC2.
