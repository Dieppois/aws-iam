# TP4 – Limiter les données DynamoDB avec IAM FGAC

## Compte rendu et livrables

**Formation :** EPSI – Gouvernance des identités et des habilitations  
**Année :** 2026–2027  
**Entreprise du cas :** Nova Services  
**Région AWS :** `eu-north-1`  
**Compte AWS :** `231390669555`  
**Table DynamoDB :** `NovaUsersTP2A`  
**Identité de support :** `tp2a-dynamo-reader`

---

## 1. Objectif et contexte

L'objectif de cet atelier est de mettre en place un contrôle d'accès fin (FGAC – Fine-Grained Access Control) sur une table DynamoDB à l'aide d'IAM.

Le support doit pouvoir consulter uniquement les informations suivantes :

- `id` : identifiant de l'utilisateur ;
- `username` : nom d'utilisateur ;
- `email` : adresse électronique.

Les attributs sensibles `ssn` et `internal_note` doivent rester inaccessibles.

Dans un second temps, l'accès doit être limité au seul enregistrement dont la clé primaire est `001`, grâce à la condition IAM `dynamodb:LeadingKeys`.

Le principe appliqué est celui du moindre privilège : une identité authentifiée ne dispose que des autorisations strictement nécessaires à sa mission.

## 2. Préparation de l'environnement AWS

Le projet a été préparé dans un répertoire local `tp2a-fgac`.

Les opérations suivantes ont été réalisées :

- Création des dossiers `policies`, `preuves` et `downloads`.
- Création du dossier `.secrets` pour isoler les fichiers de configuration AWS.
- Protection du dossier `.secrets` avec les permissions `700`.
- Création d'un fichier `.gitignore` excluant les secrets et les fichiers sensibles.
- Configuration de la région AWS `eu-north-1`.

La connexion administratrice a été effectuée avec :

```bash
aws login --profile tp2a-admin
aws sts get-caller-identity --profile tp2a-admin
```

L'identité retournée était un rôle assumé :

`arn:aws:sts::231390669555:assumed-role/AccountFullAccessRole/...`

Le compte AWS retourné était bien `231390669555`.

## 3. Création et vérification de la table DynamoDB

La table `NovaUsersTP2A` a été créée dans la région `eu-north-1`.

Sa configuration est la suivante :

| Paramètre | Valeur |
|---|---|
| Nom | `NovaUsersTP2A` |
| Clé de partition | `id` |
| Type de clé | String |
| Capacité | On-demand |
| État constaté | ACTIVE |

Deux enregistrements fictifs ont été créés.

| Attribut | Item 001 | Item 002 |
|---|---|---|
| `id` | 001 | 002 |
| `username` | alice | bob |
| `email` | alice@example.com | bob@example.com |
| `ssn` | FICTIF-001 | FICTIF-002 |
| `internal_note` | Demonstration interne | Demonstration interne |

Les commandes administrateur `describe-table` et `get-item` ont confirmé l'existence de la table et des deux enregistrements.

**Anomalie constatée :** la sortie CLI de l'item `001` affiche un saut de ligne initial dans la valeur de l'adresse électronique (`"\nalice@example.com"`).

## 4. Création et authentification de l'identité support

Un utilisateur IAM technique nommé `tp2a-dynamo-reader` a été créé sans autorisation initiale.

Une clé d'accès a été configurée localement dans le profil `tp2a-reader`.

La commande suivante a permis de vérifier son identité :

```bash
aws sts get-caller-identity --profile tp2a-reader
```

Résultat :

```text
arn:aws:iam::231390669555:user/tp2a-dynamo-reader
```

Un premier appel `GetItem` a ensuite été exécuté sans policy de lecture.

**Résultat :** `AccessDeniedException`.

Cette erreur démontre que l'identité est correctement authentifiée, mais qu'elle ne dispose pas encore des permissions nécessaires pour consulter DynamoDB.

L'authentification et l'autorisation sont donc deux mécanismes distincts.

## 5. Première policy FGAC : restriction des attributs

Une policy IAM inline nommée `TP2AFGAC` a été préparée pour l'utilisateur `tp2a-dynamo-reader`.

Elle autorise les actions suivantes :

- `dynamodb:GetItem`
- `dynamodb:Query`
- `dynamodb:Scan`

La policy utilise plusieurs conditions :

- `dynamodb:Attributes` : limite les attributs accessibles à `id`, `username` et `email`.
- `dynamodb:Select` : impose `SPECIFIC_ATTRIBUTES` lorsqu'il est présent.
- `Null` : impose la présence du contexte d'attributs.

La ressource est limitée à la table `NovaUsersTP2A`.

La clé primaire `id` est incluse dans la liste blanche afin de permettre l'identification des enregistrements.

### Résultats des tests de la version 1

| Test | Résultat observé | Statut |
|---|---|---|
| GetItem avec projection `id, username, email` | Les trois attributs sont retournés | Autorisé |
| GetItem avec projection `id, ssn` | AccessDeniedException | Refusé |
| GetItem sans projection | AccessDeniedException | Refusé |
| Query sur la clé `001` avec projection autorisée | Un enregistrement retourné | Autorisé |
| Scan avec projection autorisée | Deux enregistrements retournés | Autorisé |
| Scan avec `ALL_ATTRIBUTES` | AccessDeniedException | Refusé |
| PutItem sur l'id `999` | AccessDeniedException | Refusé |

Les résultats démontrent que la policy permet de consulter les attributs autorisés tout en interdisant les lectures complètes et les opérations d'écriture.

Le test `Scan` avec projection montre cependant que la première policy ne limite pas les enregistrements consultables : les deux utilisateurs restent accessibles.

### Analyse technique

La projection `--projection-expression` permet de demander uniquement certains attributs.

IAM contrôle cette demande grâce à `dynamodb:Attributes`.

À l'inverse, l'option CLI `--query` intervient après réception des données par le client. Elle ne constitue donc pas une protection des données côté AWS.

## 6. Deuxième policy FGAC : restriction à l'enregistrement 001

Une deuxième version de la policy a été préparée afin de répondre à la demande du responsable : limiter le support au seul dossier `001`.

Cette version introduit la condition :

`dynamodb:LeadingKeys`

La valeur autorisée est :

`001`

Les principales modifications sont les suivantes :

- Conservation des attributs autorisés `id`, `username` et `email`.
- Ajout de la condition `dynamodb:LeadingKeys` avec la valeur `001`.
- Conservation de `GetItem` et `Query`.
- Suppression de `Scan`.

Le retrait de `Scan` évite au support de disposer d'une capacité de parcours global de la table.

### Tests réalisés avec la version 2

Les quatre scénarios suivants ont été testés :

| Test | État du test | Preuve disponible |
|---|---|---|
| GetItem sur la clé `001` | Effectué | Traces CloudWatch non conservées |
| GetItem sur la clé `002` | Effectué | Traces CloudWatch non conservées |
| Query sur les clés `001` et `002` | Effectué | Traces CloudWatch non conservées |
| Scan | Effectué | Traces CloudWatch non conservées |

Les tests ont donc bien été effectués pendant l'atelier.

Cependant, les traces CloudWatch n'ayant pas été conservées, les résultats détaillés ne peuvent pas être reproduits ni vérifiés à partir des éléments disponibles.

Le comportement attendu de cette deuxième policy est :

- Autoriser les lectures ciblant la clé `001`, avec les attributs autorisés.
- Refuser les lectures ciblant la clé `002`.
- Refuser l'opération `Scan`.
- Continuer à refuser les lectures complètes et les attributs sensibles.

**Important :** les tests de la version 2 sont déclarés comme effectués, mais leurs résultats ne sont pas présentés comme des preuves vérifiables.

## 7. Réponses aux questions du TP

### 1. Pourquoi FGAC ne masque-t-il pas automatiquement une lecture complète ?

FGAC contrôle les requêtes autorisées. Il ne supprime pas automatiquement les attributs sensibles d'une lecture complète.

Si une requête demande des attributs non autorisés, DynamoDB doit refuser la requête entière.

C'est pourquoi la policy impose une projection contenant uniquement les attributs autorisés.

### 2. Quelle différence entre un attribut d'item et une permission IAM ?

Un attribut est une donnée stockée dans un élément DynamoDB, par exemple `email` ou `ssn`.

Une permission IAM est une autorisation accordée à une identité pour réaliser une action sur une ressource.

La condition `dynamodb:Attributes` permet de limiter les attributs demandés lors d'une opération DynamoDB.

### 3. Pourquoi inclure la clé primaire dans les attributs autorisés ?

La clé primaire `id` permet d'identifier les enregistrements.

Elle est nécessaire pour construire les requêtes ciblées et retourner l'identifiant du dossier consulté.

Elle doit donc être présente dans la liste blanche des attributs autorisés.

### 4. Pourquoi `--query` ne protège-t-il pas les données côté AWS ?

L'option `--query` filtre les résultats directement côté AWS CLI, après leur réception.

Les données ont donc déjà été transmises au client.

Cette option ne remplace pas une restriction IAM appliquée côté AWS.

### 5. Pourquoi tester l'absence de projection ?

Sans projection, une requête peut demander l'ensemble des attributs d'un item.

Le test permet de vérifier qu'un utilisateur ne peut pas contourner les restrictions en supprimant simplement `--projection-expression`.

Le résultat observé avec la première policy est un refus `AccessDeniedException`.

### 6. Pourquoi retirer Scan lors de la restriction au dossier 001 ?

L'action `Scan` permet de parcourir la table.

Elle n'est pas adaptée à une habilitation limitée à un seul dossier.

En supprimant cette action, on réduit la surface d'accès et on privilégie les opérations ciblées `GetItem` et `Query`, contrôlées par `dynamodb:LeadingKeys`.

### 7. Pourquoi un autre Allow peut-il élargir l'accès ?

Les permissions IAM sont évaluées en tenant compte de l'ensemble des policies applicables.

Un autre `Allow` peut accorder des droits supplémentaires à l'identité.

Il est donc nécessaire de contrôler les différentes policies attachées à l'utilisateur ainsi que les éventuelles limites supérieures et les refus explicites.

### 8. Comment remplacer la clé technique par une identité temporaire en production ?

En production, il est préférable d'utiliser un rôle IAM et des credentials temporaires délivrés par AWS STS.

Une application ou un utilisateur peut ainsi assumer un rôle sans conserver une clé d'accès permanente.

Cette approche réduit les risques liés au stockage et à la compromission des clés d'accès.

## 8. Vérification finale et nettoyage

À la fin de l'atelier, deux commandes administrateur ont retourné les erreurs suivantes :

| Commande | Résultat |
|---|---|
| `aws dynamodb describe-table` | ResourceNotFoundException |
| `aws iam get-user` | NoSuchEntity |

Ces résultats sont compatibles avec une suppression de la table et de l'utilisateur IAM.

Cependant, aucune commande de suppression n'apparaît dans les logs fournis.

De plus, ces résultats sont contradictoires avec les vérifications précédentes qui confirmaient l'existence de la table et de l'utilisateur dans le compte `231390669555`.

Il n'est donc pas possible de confirmer définitivement le nettoyage des ressources.

Un changement de contexte de projet, de compte ou d'environnement AWS est une explication possible.

Une vérification complémentaire dans la console AWS du bon projet et de la bonne région est nécessaire.

La commande `aws logout --profile tp2a-admin` ainsi que la suppression des variables d'environnement locales sont visibles dans les logs.

## 9. Conclusion générale

Cet atelier a permis de mettre en pratique le contrôle d'accès fin sur DynamoDB avec IAM.

La première policy a démontré qu'il est possible de limiter les attributs accessibles à une identité technique.

Les résultats CLI confirment que le support peut consulter `id`, `username` et `email`, mais ne peut pas accéder à `ssn`, effectuer une lecture complète ou écrire dans la table.

Les tests `Query` et `Scan` montrent également que la première version limite les attributs, mais pas les enregistrements consultables.

La deuxième version introduit `dynamodb:LeadingKeys` afin de restreindre les accès au seul enregistrement `001`. Elle supprime également l'action `Scan`.

Les tests de cette deuxième version ont été effectués, mais les traces CloudWatch n'ont pas été conservées. Il n'est donc pas possible de certifier leurs résultats à partir des preuves disponibles.

Enfin, la vérification finale des suppressions reste à clarifier en raison des incohérences constatées dans les résultats administrateur.

Cet atelier illustre l'importance du principe du moindre privilège, de la séparation entre authentification et autorisation, ainsi que de la conservation des preuves techniques dans une démarche de gouvernance des identités et des habilitations.

## 10. Sécurité et recommandations

Une partie de l'identifiant de la clé d'accès du profil `tp2a-reader` apparaît dans les logs partagés.

Même si la clé secrète est masquée, il est recommandé de désactiver puis supprimer cette clé dans IAM si elle existe encore.

Les fichiers suivants ne doivent jamais être transmis dans le rendu :

- `.secrets/config`
- `.secrets/credentials`
- Les éventuels tokens de session AWS.

Le dossier `.secrets` doit rester local et exclu du dépôt Git.

Il est également recommandé de conserver les captures d'écran et les résultats CLI utiles dans le dossier `preuves/`.

---

## 11. Organisation des livrables

Le projet est organisé de la manière suivante :

```text
tp2a-fgac/
│
├── .secrets/
│   ├── config
│   ├── credentials
│   └── login-cache/
│
├── downloads/
│
├── policies/
│   ├── policy-v1-attributs.json
│   └── policy-v2-attributs-et-cle-001.json
│
├── preuves/
│   ├── compte-rendu-tp4.md
│   └── matrice-resultats.md
│
└── .gitignore
```

Les deux policies JSON représentent les deux niveaux successifs de restriction :

- V1 : contrôle des attributs accessibles.
- V2 : contrôle des attributs et restriction à la clé `001`.

Le présent compte rendu et la matrice des résultats constituent les documents de synthèse de l'atelier.