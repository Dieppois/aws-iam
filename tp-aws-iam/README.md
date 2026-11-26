# TP3 - AWS IAM / S3

Sécuriser l'accès d'une identité technique à un bucket S3 privé, sur le Free plan AWS.

## Prérequis

- Projet AWS « Sign up for AWS (new) », Free plan, MFA Builder ID actif
- AWS CLI v2 >= 2.32.0
- Git Bash

## Lancer l'environnement (depuis `tp-aws-iam/`)

```bash
export AWS_CONFIG_FILE="$(pwd -W)/.secrets/config"
export AWS_SHARED_CREDENTIALS_FILE="$(pwd -W)/.secrets/credentials"
export AWS_LOGIN_CACHE_DIRECTORY="$(pwd -W)/.secrets/login-cache"
export AWS_PAGER=""
aws login --profile tp-admin
aws sts get-caller-identity --profile tp-admin
```

## Contenu

| Fichier | Rôle |
|---|---|
| `compte-rendu.md` | Étapes, résultats, matrice, réponses |
| `policies/` | Policies JSON IAM / S3 |
| `pictures/` | Captures |
