# TP2B – Piloter les accès S3 avec IAM ABAC

**Formateur :** Mohammad Jabbari  
**Année :** 2026-2027  
**Module :** Gouvernance des identités et des habilitations  
**Entreprise :** Nova Services  
**Étudiant :** EDiep  
**Date de réalisation :** 26 novembre 2026

---

# 1. Contexte et objectifs

L'objectif de ce TP est de mettre en place une gestion des habilitations AWS reposant sur le modèle ABAC (*Attribute-Based Access Control*).

L'entreprise Nova Services possède deux espaces documentaires privés :

- Un bucket S3 dédié au développement.
- Un bucket S3 dédié à la production.

Deux utilisateurs techniques sont créés :

- `tp2b-tom` : affecté à l'environnement de développement.
- `tp2b-alice` : affectée à l'environnement de production.

L'objectif est de permettre à chaque utilisateur de consulter uniquement les documents correspondant à son environnement, sans autorisation de modification.

Le contrôle d'accès repose sur la comparaison entre le tag `environment` de l'utilisateur IAM et celui du bucket S3.

# 2. Environnement AWS utilisé

| Élément | Valeur |
|---|---|
| Fournisseur cloud | Amazon Web Services |
| Service d'identité | AWS IAM |
| Service de stockage | Amazon S3 |
| Outil d'administration | AWS CLI |
| Région | `eu-north-1` |
| Compte AWS | `231390669555` |
| Utilisateur administrateur | `AccountFullAccessRole` |
| Profil Tom | `tp2b-tom` |
| Profil Alice | `tp2b-alice` |

## 2.1. Préparation de la CLI

Le dossier de travail `tp2b-abac` a été créé avec les sous-dossiers suivants :

- `policies/` : stockage des policies IAM.
- `preuves/` : conservation des preuves.
- `downloads/` : réception des documents téléchargés.
- `.secrets/` : stockage local des configurations AWS.

Les permissions du dossier sensible ont été restreintes avec :

```bash
umask 077
mkdir -p .secrets
chmod 700 .secrets
```

La connexion administratrice a été réalisée avec :

```bash
aws login --profile tp2b-admin
```

La vérification de l'identité a retourné :

- Compte AWS : `231390669555`
- Rôle utilisé : `AccountFullAccessRole`

La CLI a ensuite été configurée avec trois profils distincts : administrateur, Tom et Alice.

## 2.2. Vérification des identités

Les commandes suivantes ont été exécutées :

```bash
aws sts get-caller-identity --profile tp2b-tom
aws sts get-caller-identity --profile tp2b-alice
```

Résultats :

| Utilisateur | ARN IAM |
|---|---|
| Tom | `arn:aws:iam::231390669555:user/tp2b-tom` |
| Alice | `arn:aws:iam::231390669555:user/tp2b-alice` |

Les deux identités ont été correctement reconnues par AWS.

Au départ, les deux utilisateurs ne disposaient d'aucune autorisation S3. Les commandes `list-buckets` ont retourné `AccessDenied`, conformément au principe du moindre privilège.

# 3. Création des identités et des attributs IAM

Deux utilisateurs IAM ont été créés depuis la console AWS :

- `tp2b-tom`
- `tp2b-alice`

Aucun accès à la console AWS ne leur a été accordé.

Les attributs suivants ont été définis :

| Utilisateur | Tag `admin` | Tag `environment` |
|---|---|---|
| Tom | `true` | `dev` |
| Alice | `false` | `prod` |

Chaque utilisateur disposait de sa propre clé d'accès pour les tests CLI.

Les commandes `aws iam list-user-tags` ont ensuite confirmé les valeurs des tags.

# 4. Première expérience : contrôle avec le tag admin

## 4.1. Création de la policy

Une première policy IAM nommée `TP2BListBucketsIfAdminTag` a été créée.

Son objectif était d'autoriser l'action `s3:ListAllMyBuckets` uniquement lorsque le tag IAM `admin` de l'utilisateur était égal à `true`.

### JSON de la policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListIfApprovedTag",
      "Effect": "Allow",
      "Action": "s3:ListAllMyBuckets",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalTag/admin": "true"
        }
      }
    }
  ]
}
```

La même policy a été attachée directement aux deux utilisateurs.

## 4.2. Vérification des accès

Commandes exécutées :

```bash
aws s3api list-buckets --profile tp2b-tom
aws s3api list-buckets --profile tp2b-alice
```

Résultats observés :

| Utilisateur | Tag admin | Résultat |
|---|---|---|
| Tom | `true` | Autorisé |
| Alice | `false` | AccessDenied |

Pour Tom, AWS a retourné une réponse contenant :

```json
{
  "Buckets": []
}
```

Cette réponse signifie que l'opération a réussi, même si aucun bucket n'était encore présent à ce moment-là.

## 4.3. Test de modification du tag

La policy a ensuite été testée en inversant les valeurs :

- Tom : `admin=false`
- Alice : `admin=true`

Les résultats observés ont confirmé l'inversion des autorisations :

| Utilisateur | Nouveau tag admin | Résultat |
|---|---|---|
| Tom | `false` | AccessDenied |
| Alice | `true` | Autorisé |

Aucune modification de la policy n'a été nécessaire.

Cette expérience démontre qu'un changement d'attribut peut modifier les habilitations sans modifier la règle IAM.

## 4.4. Test d'auto-promotion

La commande suivante a été exécutée avec le profil de Tom :

```bash
aws iam tag-user \
  --user-name tp2b-tom \
  --tags Key=admin,Value=true \
  --profile tp2b-tom
```

Résultat :

`AccessDenied`

Tom ne possédait pas l'autorisation `iam:TagUser`.

Ce test confirme qu'un utilisateur ne doit pas pouvoir modifier lui-même un attribut utilisé dans une condition d'autorisation.

La première policy a ensuite été détachée des deux utilisateurs afin de préparer la seconde expérience.

# 5. Création des buckets S3

Deux buckets ont été créés dans la région `eu-north-1`.

| Environnement | Nom du bucket |
|---|---|
| Développement | `nova-tp2b-dev` |
| Production | `nova-tp2b-prod` |

Les paramètres de sécurité appliqués étaient :

- Accès public bloqué.
- ACL désactivées.
- Chiffrement SSE-S3 activé.
- Versioning désactivé.
- Object Lock désactivé.

Deux fichiers fictifs ont été créés :

**Développement :**

```text
Document fictif DEV
```

**Production :**

```text
Document fictif PROD
```

Chaque fichier a été déposé à la racine du bucket correspondant sous la clé `document.txt`.

## 5.1. Vérification des objets

La commande suivante a été exécutée pour chaque bucket :

```bash
aws s3api head-object \
  --bucket nova-tp2b-dev \
  --key document.txt \
  --profile tp2b-admin

aws s3api head-object \
  --bucket nova-tp2b-prod \
  --key document.txt \
  --profile tp2b-admin
```

Résultats :

| Bucket | Taille | Chiffrement |
|---|---:|---|
| `nova-tp2b-dev` | 20 octets | AES256 |
| `nova-tp2b-prod` | 21 octets | AES256 |

Les deux objets existaient et leur taille était non nulle.

# 6. Activation de l'ABAC natif des buckets S3

L'ABAC a été activé depuis les propriétés de chacun des buckets S3.

La commande de vérification utilisée était :

```bash
aws s3api get-bucket-abac \
  --bucket nova-tp2b-dev \
  --profile tp2b-admin

aws s3api get-bucket-abac \
  --bucket nova-tp2b-prod \
  --profile tp2b-admin
```

Résultat obtenu pour les deux buckets :

```json
{
  "AbacStatus": {
    "Status": "Enabled"
  }
}
```

Les deux buckets possèdent donc bien l'ABAC activé.

## 6.1. Correction du tagging des buckets

Une difficulté a été rencontrée après l'activation de l'ABAC.

La commande classique `put-bucket-tagging` a retourné :

`BadRequest`

AWS a indiqué que, pour les buckets ayant l'ABAC activé, les opérations de tagging doivent passer par les opérations S3 Control.

La correction a été effectuée avec :

```bash
aws s3control tag-resource \
  --account-id 231390669555 \
  --resource-arn arn:aws:s3:::nova-tp2b-dev \
  --tags '[{"Key":"environment","Value":"dev"},{"Key":"lab","Value":"tp2b"}]' \
  --profile tp2b-admin
```

Pour la production :

```bash
aws s3control tag-resource \
  --account-id 231390669555 \
  --resource-arn arn:aws:s3:::nova-tp2b-prod \
  --tags '[{"Key":"environment","Value":"prod"},{"Key":"lab","Value":"tp2b"}]' \
  --profile tp2b-admin
```

La commande `get-bucket-tagging` a ensuite confirmé les tags :

| Bucket | Tag environment | Tag lab |
|---|---|---|
| `nova-tp2b-dev` | `dev` | `tp2b` |
| `nova-tp2b-prod` | `prod` | `tp2b` |

Cette correction a permis de disposer des attributs nécessaires à la comparaison ABAC.

# 7. Deuxième expérience : policy ABAC sur l'environnement

## 7.1. Création de la policy commune

Une policy IAM appelée `TP2BReadMatchingEnvironment` a été créée.

Elle autorise deux actions :

- `s3:ListBucket` : consulter le contenu d'un bucket.
- `s3:GetObject` : télécharger un objet.

Les ressources autorisées sont explicitement limitées aux deux buckets du TP.

### JSON de la policy réellement déployée

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadMatchingEnvironment",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::nova-tp2b-dev",
        "arn:aws:s3:::nova-tp2b-dev/*",
        "arn:aws:s3:::nova-tp2b-prod",
        "arn:aws:s3:::nova-tp2b-prod/*"
      ],
      "Condition": {
        "StringEquals": {
          "s3:BucketTag/environment": "${aws:PrincipalTag/environment}"
        },
        "Null": {
          "aws:PrincipalTag/environment": "false"
        }
      }
    }
  ]
}
```

Cette policy a été attachée directement à Tom et Alice.

La commande `get-policy-version` a permis de vérifier que la policy déployée correspondait bien au JSON attendu.

L'ARN de la policy était :

```text
arn:aws:iam::231390669555:policy/TP2BReadMatchingEnvironment
```

Son compteur d'attachements était de deux.

## 7.2. Principe de fonctionnement

La condition principale est :

```json
"StringEquals": {
  "s3:BucketTag/environment": "${aws:PrincipalTag/environment}"
}
```

Elle compare :

- Le tag `environment` du bucket S3.
- Le tag `environment` de l'utilisateur IAM.

L'accès est accordé lorsque les deux valeurs sont identiques.

La condition complémentaire :

```json
"Null": {
  "aws:PrincipalTag/environment": "false"
}
```

vérifie que l'attribut de l'identité est présent.

En l'absence de cet attribut, la condition ne peut pas être satisfaite.

# 8. Résultats des tests d'accès S3

Après correction des tags des buckets et vérification de l'attachement de la policy, les tests ont été exécutés avec les deux profils CLI.

Commandes :

```bash
aws s3api list-objects-v2 \
  --bucket nova-tp2b-dev \
  --profile tp2b-tom

aws s3api list-objects-v2 \
  --bucket nova-tp2b-prod \
  --profile tp2b-alice
```

Les téléchargements ont également été effectués avec `get-object`.

## 8.1. Matrice des autorisations

| Utilisateur | Bucket DEV | Bucket PROD |
|---|---|---|
| Tom (`environment=dev`) | Autorisé | Refusé |
| Alice (`environment=prod`) | Refusé | Autorisé |

Les quatre combinaisons ont été testées.

Résultats constatés :

- Tom a pu lister et télécharger `document.txt` dans le bucket DEV.
- Tom a reçu `AccessDenied` sur le bucket PROD.
- Alice a reçu `AccessDenied` sur le bucket DEV.
- Alice a pu lister et télécharger `document.txt` dans le bucket PROD.

Les tailles des objets téléchargés correspondaient aux objets originaux :

| Utilisateur | Bucket | Résultat du téléchargement |
|---|---|---|
| Tom | DEV | 20 octets |
| Tom | PROD | AccessDenied |
| Alice | DEV | AccessDenied |
| Alice | PROD | 21 octets |

Les tests confirment le fonctionnement de la condition ABAC.

## 8.2. Vérification du moindre privilège

Une tentative d'écriture a été effectuée :

```bash
aws s3api put-object \
  --bucket nova-tp2b-dev \
  --key test-interdit.txt \
  --body fixtures/dev/document.txt \
  --profile tp2b-tom
```

Résultat :

`AccessDenied`

Tom ne possède pas l'autorisation `s3:PutObject`.

Une tentative de découverte globale des buckets a également été réalisée :

```bash
aws s3api list-buckets --profile tp2b-tom
```

Résultat :

`AccessDenied`

Tom peut donc consulter les documents de son environnement sans disposer d'un droit de découverte globale des buckets du compte.

Ces deux tests confirment la limitation des permissions accordées.

# 9. Modification de l'attribut d'environnement de Tom

Une expérience supplémentaire a été réalisée pour vérifier que l'affectation métier pouvait modifier les accès sans changer la policy.

La situation initiale était :

```text
tp2b-tom : environment=dev
```

## 9.1. Modification de l'affectation

L'attribut `environment` de Tom a été temporairement modifié dans IAM pour correspondre à la production.

Les tests ont produit les résultats suivants :

| Bucket | Résultat |
|---|---|
| DEV | AccessDenied |
| PROD | Autorisé |

Tom ne pouvait donc plus consulter les documents de développement, mais pouvait accéder à ceux de production.

## 9.2. Restauration

L'attribut de Tom a ensuite été restauré à :

```text
environment=dev
```

Le test suivant a confirmé le retour de l'autorisation sur le bucket de développement :

```bash
aws s3api list-objects-v2 \
  --bucket nova-tp2b-dev \
  --profile tp2b-tom
```

La policy IAM est restée identique pendant cette expérience.

**Conclusion :** la modification d'un attribut d'identité suffit à modifier le périmètre d'accès lorsque la policy utilise une condition ABAC.

# 10. Gouvernance des tags et responsabilités

Les expériences réalisées montrent que les tags utilisés dans les conditions IAM constituent des attributs de sécurité.

Un utilisateur capable de modifier son propre tag `environment` pourrait potentiellement changer son périmètre d'accès.

Il est donc nécessaire de séparer les responsabilités.

| Responsabilité | Acteur recommandé |
|---|---|
| Demande d'affectation | Responsable métier |
| Validation de l'environnement | Propriétaire des données |
| Application du tag IAM | Administrateur IAM habilité |
| Modification du tag de bucket | Administrateur S3 habilité |
| Contrôle et audit | Équipe sécurité / gouvernance |

Les utilisateurs métier ne doivent pas pouvoir :

- Modifier leurs propres tags d'autorisation.
- Modifier les tags de sécurité des buckets.
- Modifier les policies IAM.
- S'attacher des permissions supplémentaires.
- Désactiver les mécanismes de contrôle.

Une source de vérité doit permettre de garantir la cohérence des affectations.

# 11. Comparaison entre RBAC et ABAC

| Approche | Principe | Avantage |
|---|---|---|
| RBAC | Les permissions sont attribuées selon des rôles. | Gestion simple des fonctions métier. |
| ABAC | Les permissions dépendent d'attributs. | Gestion dynamique et ciblée des accès. |
| Combinaison | Les rôles définissent les actions et les attributs limitent le périmètre. | Gouvernance plus précise. |

Dans le contexte de Nova Services :

**Avec RBAC :**

Il faudrait potentiellement créer des rôles ou groupes distincts pour les utilisateurs de développement et de production.

**Avec ABAC :**

Une seule policy commune permet de gérer les deux environnements grâce à la comparaison des attributs.

**Avec une combinaison RBAC et ABAC :**

Un rôle pourrait définir les permissions de lecture S3, tandis que le tag `environment` déterminerait les buckets accessibles.

Cette dernière approche est particulièrement adaptée à une architecture d'entreprise.

# 12. Réponses aux questions de compréhension

## 12.1. Pourquoi admin=true ne donne-t-il pas un accès administrateur ?

Parce que `admin` est simplement un tag d'identité.

Il ne possède aucun privilège intrinsèque dans AWS.

Dans la première policy, ce tag est uniquement utilisé comme condition pour autoriser l'action `s3:ListAllMyBuckets`.

Les droits réels dépendent des actions, des ressources et des conditions définies dans les policies IAM.

## 12.2. Quelle différence entre ListAllMyBuckets et ListBucket ?

- `s3:ListAllMyBuckets` permet de consulter la liste globale des buckets du compte.
- `s3:ListBucket` permet de consulter le contenu d'un bucket précis.

La seconde action est donc beaucoup plus ciblée.

## 12.3. Pourquoi faut-il activer l'ABAC du bucket ?

L'activation de l'ABAC natif des buckets S3 est nécessaire pour exploiter les conditions de contrôle d'accès fondées sur les tags de bucket, notamment `s3:BucketTag/environment`.

Ajouter un tag sans activer cette fonctionnalité ne suffit pas pour ce scénario.

## 12.4. Quelle variable est résolue dans la policy ?

La variable :

```text
${aws:PrincipalTag/environment}
```

est remplacée par la valeur du tag `environment` de l'identité IAM qui effectue la requête.

Elle permet de comparer dynamiquement l'attribut de l'utilisateur avec celui du bucket.

## 12.5. Que se passe-t-il si le tag de l'identité est absent ?

La condition `Null` empêche l'autorisation lorsque le tag est absent.

L'utilisateur ne satisfait donc pas la condition de la policy et ne bénéficie pas de cet accès.

## 12.6. Pourquoi faut-il protéger la modification des tags ?

Parce que les tags peuvent directement déterminer les autorisations.

Un utilisateur qui pourrait modifier son propre environnement pourrait potentiellement accéder à des ressources qui ne correspondent pas à son affectation initiale.

La modification des attributs doit donc être contrôlée, approuvée et journalisée.

## 12.7. Quelle limite empêche l'accès automatique à un troisième bucket ?

La policy contient une liste explicite de ressources :

```json
"Resource": [
  "arn:aws:s3:::nova-tp2b-dev",
  "arn:aws:s3:::nova-tp2b-dev/*",
  "arn:aws:s3:::nova-tp2b-prod",
  "arn:aws:s3:::nova-tp2b-prod/*"
]
```

Un troisième bucket ne sera pas automatiquement accessible, même s'il possède le tag `environment=dev` ou `environment=prod`.

## 12.8. Comment combiner RBAC et ABAC en entreprise ?

Je mettrais en place des rôles RBAC définissant les actions possibles, puis des conditions ABAC pour limiter les ressources accessibles.

Par exemple :

- Un rôle développeur autorise la lecture de documents.
- Un attribut `environment=dev` limite cet accès aux ressources de développement.
- Un rôle production peut appliquer les mêmes actions dans l'environnement de production.

Cette architecture permet de limiter la multiplication des policies tout en conservant une séparation claire des responsabilités.

# 13. Nettoyage des ressources AWS

Le nettoyage a été effectué depuis la console AWS.

Les opérations suivantes ont été réalisées :

- Suppression du contenu des deux buckets.
- Suppression des buckets `nova-tp2b-dev` et `nova-tp2b-prod`.
- Désactivation et suppression des clés d'accès.
- Suppression des utilisateurs IAM `tp2b-tom` et `tp2b-alice`.
- Détachement et suppression des policies de laboratoire.

## 13.1. Vérification CLI

La commande suivante a été exécutée :

```bash
aws s3api list-buckets \
  --query 'Buckets[].Name' \
  --profile tp2b-admin
```

Résultat :

```json
[]
```

Aucun bucket du compte n'était présent dans le résultat.

La vérification des utilisateurs :

```bash
aws iam get-user \
  --user-name tp2b-tom \
  --profile tp2b-admin

aws iam get-user \
  --user-name tp2b-alice \
  --profile tp2b-admin
```

Résultat :

`NoSuchEntity`

La vérification de la policy :

```bash
aws iam get-policy \
  --policy-arn arn:aws:iam::231390669555:policy/TP2BReadMatchingEnvironment \
  --profile tp2b-admin
```

Résultat :

`NoSuchEntity`

Ces réponses confirment que les ressources IAM et S3 concernées ont été supprimées.

Enfin, la session administratrice a été déconnectée :

```bash
aws logout --profile tp2b-admin
```

La commande a confirmé la suppression des identifiants de connexion mis en cache pour ce profil.

# 14. Bilan du TP

Ce TP a permis de mettre en œuvre deux expériences complémentaires de contrôle d'accès fondées sur les attributs IAM.

La première expérience a démontré qu'un tag d'identité pouvait conditionner une autorisation spécifique, sans accorder de privilèges administrateur.

La deuxième expérience a permis de mettre en place un contrôle d'accès dynamique entre deux utilisateurs et deux buckets S3.

Les tests ont confirmé que :

- Tom pouvait lire uniquement les documents de développement.
- Alice pouvait lire uniquement les documents de production.
- Les deux utilisateurs étaient empêchés de modifier les documents.
- Les deux utilisateurs ne pouvaient pas découvrir globalement les buckets.
- La modification du tag d'environnement de Tom modifiait son périmètre d'accès sans changement de policy.
- Un utilisateur ne pouvait pas s'auto-promouvoir avec `iam:TagUser`.
- Les ressources de laboratoire ont été supprimées et leur disparition vérifiée.

## Points de vigilance

L'expérience a également montré que la sécurité ABAC dépend fortement de la qualité des attributs.

Il est indispensable de :

1. Protéger les modifications des tags IAM.
2. Protéger les modifications des tags S3.
3. Définir une source de vérité pour les affectations.
4. Mettre en place des validations et des audits.
5. Vérifier les autres policies susceptibles d'accorder des autorisations indépendantes.

Une policy ABAC contenant un `Allow` conditionnel ne constitue pas une interdiction universelle. D'autres autorisations peuvent éventuellement permettre un accès supplémentaire.

## Conclusion générale

L'ABAC représente une solution pertinente pour gérer des habilitations dynamiques dans un environnement cloud.

Contrairement au RBAC, qui repose principalement sur l'attribution de rôles, l'ABAC permet de prendre des décisions d'accès en fonction du contexte et des attributs associés aux utilisateurs et aux ressources.

Dans le cas de Nova Services, une seule policy commune a permis de gérer les accès aux environnements de développement et de production.

Le TP démontre ainsi qu'il est possible de modifier une habilitation simplement en modifiant un attribut contrôlé, sans devoir modifier la policy IAM.

**La principale leçon de gouvernance est que la maîtrise des attributs est aussi importante que la maîtrise des permissions.**

---

# 15. État des preuves et livrables

| Livrable demandé | État |
|---|---|
| Matrice Tom/Alice × DEV/PROD | Réalisé |
| Policy `TP2BListBucketsIfAdminTag` | JSON documenté |
| Policy `TP2BReadMatchingEnvironment` | JSON vérifié dans AWS |
| Activation ABAC des deux buckets | Confirmée par CLI |
| Tags des deux buckets | Confirmés par CLI |
| Tests de lecture et refus croisés | Réalisés |
| Test d'auto-promotion | AccessDenied confirmé |
| Test d'écriture | AccessDenied confirmé |
| Modification du tag d'identité | Résultats de basculement observés |
| Modification du tag de ressource | Non suffisamment documentée |
| Proposition de responsabilités | Réalisée |
| Nettoyage AWS | Réalisé et vérifié |

**Remarque sur les preuves :** les sorties CLI reproduites dans ce compte rendu proviennent de l'historique d'exécution. Les captures d'écran originales de la console AWS ne sont pas incluses. Le test de modification du tag de ressource, qui devait inverser temporairement l'accès au bucket DEV, reste à documenter pour pouvoir le considérer comme entièrement validé.