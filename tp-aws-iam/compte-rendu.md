# TP3 - AWS IAM : sécuriser l'accès à un bucket S3

**Nova Services** · Module IAM · Formateur : Mohammad Jabbari

| Projet | Compte | Région | Plan |
|---|---|---|---|
| `nova-iam-edouard` | `231390669555` | `eu-north-1` (Stockholm) | Free |

| Ressource du TP | Nom |
|---|---|
| Bucket | `nova-iam-231390669555-a7f29c` |
| Utilisateur technique | `tp-iamuser` (profil `tp-user`) |
| Rôle | `TPReadDocumentsRole` (profil `tp-role`) |
| Managed policy | `TPReadDocuments` |

---

## 1. Free plan

💡 100 USD de crédits + jusqu'à 100 USD à gagner, 6 mois max. Services utilisés : IAM, STS, S3 Standard.

> ❓ **Crédits AWS ≠ Free plan ?**
> Les crédits sont un solde qui paie la consommation. Le Free plan est un type de plan limité en durée et en services. Sur le Free plan, les ressources consomment quand même les crédits.

---

## 2. Création du projet

- Parcours **Sign up for AWS (new)**, inscription par mail de l'école.
- ✅ Plan Free, aucun root ni IAM admin créé.

![Projet](pictures/etape2-projet.png)

---

## 3. MFA Builder ID

- Paramètres AWS > Sécurité > Enregistrer un appareil : **TOTP**.

![MFA](pictures/etape3-mfa.png)

> ❓ **Le MFA Builder ID protège-t-il une access key IAM ?**
> Non. Deux mécanismes distincts : une access key s'utilise seule, sans MFA.

---

## 4. AWS CLI

- AWS CLI `2.42.1`, config isolée dans `.secrets/`.
- `aws login --profile tp-admin` : identifiants temporaires, aucune clé admin.

```
get-caller-identity (tp-admin) -> assumed-role/AccountFullAccessRole/...  ✅ bon compte
```

> ❓ **Pourquoi get-caller-identity avant de modifier des permissions ?**
> Pour être sûr du compte et de l'identité utilisés, et ne pas modifier le mauvais compte.

---

## 5. Bucket S3 privé

- General purpose, ACL désactivées, Block Public Access x4, SSE-S3, versioning et Object Lock off.
- `document.txt` déposé (SSE `AES256`, classe STANDARD).

![Bucket](pictures/etape5-bucket.png)

> 🧩 **Chiffré vs accessible aux seules identités autorisées ?**
> Le chiffrement protège les données au repos, mais S3 déchiffre pour toute requête autorisée. Ce sont les policies qui contrôlent l'accès.

---

## 6. Utilisateur technique

- `create-user tp-iamuser` : pas de console, pas de groupe, aucune permission.
- 1 seule access key, saisie dans `aws configure --profile tp-user`, fichiers en `chmod 600`.

```
get-caller-identity (tp-user) -> user/tp-iamuser  ✅ (identité, pas un droit S3)
```

---

## 7. Refus implicite

```
list / get (tp-user) -> AccessDenied "no identity-based policy allows..."
```

> ❓ **Authentification ou autorisation ?**
> Il manque l'autorisation : l'identité est reconnue, mais rien ne lui est accordé.

---

## 8. Identity-based policy

- [read-documents.json](policies/read-documents.json) : `ListBucket` sur le bucket, `GetObject` sur `bucket/*`.
- Managed policy `TPReadDocuments` attachée à `tp-iamuser` (groupes bloqués). Pas de `Principal`.

```
list ✅ autorisé (après propagation IAM) · get ✅ autorisé · put ❌ refusé
```

> 🧩 **Lire seulement document.txt ?**
> `"Resource": "arn:aws:s3:::nova-iam-231390669555-a7f29c/document.txt"`

---

## 9. Retrait de la policy

- `detach-user-policy` (la policy reste dans IAM).

```
get -> AccessDenied (après ~10 s de propagation)
```

---

## 10. Bucket policy

- [bucket-read.json](policies/bucket-read.json) : `Principal` = `user/tp-iamuser`, `ListBucket` + `GetObject`.

```
list ✅ autorisé · get ✅ autorisé · put ❌ refusé   (aucune policy S3 sur l'utilisateur)
```

> ❓ **Où est l'autorisation ?** Dans la bucket policy (resource-based).
>
> ❓ **Pourquoi un Principal ?** Une policy sur une ressource doit dire à qui elle s'applique.
>
> ❓ **Pourquoi garder Block Public Access ?** La policy vise un utilisateur précis, pas `*` : elle n'est pas publique.

---

## 11. Deny explicite

- [deny-read.json](policies/deny-read.json) : policy inline `TPDenyRead`, `Deny` sur `GetObject`.

```
get -> AccessDenied "with an explicit deny" · list ✅ autorisé · put ❌ refusé
Après suppression de TPDenyRead : get ✅ autorisé
```

💡 Inline = liée à l'identité. Managed = objet IAM réutilisable.

> ❓ **Aucun Allow = Deny explicite ?**
> Non. Le refus implicite est levé par un Allow ailleurs (étape 10). Le Deny explicite l'emporte sur tout Allow (étape 11).

---

## 12. Rôle et AssumeRole

| Document | Rôle |
|---|---|
| [trust-role.json](policies/trust-role.json) | **Qui** peut assumer : compte `:root` + condition `PrincipalArn = user/tp-iamuser` |
| `TPReadDocuments` | **Quoi** : liste + lecture du bucket |
| [assume-role.json](policies/assume-role.json) | Permission `sts:AssumeRole` de l'utilisateur (inline `TPAssumeReadRole`) |

```
Bucket policy supprimée          -> get direct ❌ refusé
assume-role sans TPAssumeReadRole -> AccessDenied  ✅ trust policy seule insuffisante
Avec TPAssumeReadRole            -> list / get / put directs ❌ refusés
```

---

## 13. Session de rôle

- Profil `tp-role` : `source_profile = tp-user`, session `nova-iam-lab`, 900 s.

```
get-caller-identity -> assumed-role/TPReadDocumentsRole/nova-iam-lab
direct get ❌ · rôle get ✅ · rôle list ✅ · rôle put ❌
```

> ❓ **Trust policy vs policy de permissions ?** Trust = **qui** peut assumer. Permissions = **ce que** la session peut faire.
>
> ❓ **Pourquoi les droits de l'utilisateur ne s'ajoutent pas ?** Assumer un rôle donne une nouvelle identité, avec les seules permissions du rôle.
>
> ❓ **Pourquoi une session STS reste un risque ?** Ses credentials restent valides jusqu'à expiration, même volés.
>
> ❓ **Pourquoi supprimer la clé ne révoque pas les sessions ?** Les sessions ont leurs propres credentials. Il faut aussi retirer les permissions du rôle.

---

## 14. Matrice de tests

| Configuration | Liste | Lecture | Dépôt |
|---|:---:|:---:|:---:|
| tp-user sans autorisation | ❌ | ❌ | ⚠️ |
| Managed policy attachée | ✅ | ✅ | ❌ |
| Policy détachée, sans bucket policy | ⚠️ | ❌ | ⚠️ |
| Bucket policy | ✅ | ✅ | ❌ |
| Bucket policy + TPDenyRead | ✅ | ❌ explicite | ❌ |
| Seulement TPAssumeReadRole | ❌ | ❌ | ❌ |
| Session tp-role | ✅ | ✅ | ❌ |

✅ Autorisé · ❌ Refusé · ⚠️ Non testé pendant que la configuration était active

Tous les résultats observés correspondent aux résultats attendus.

> 🧩 **Lire seulement rapports/rapport.csv**
> [rapport-read.json](policies/rapport-read.json) : un seul `GetObject` sur `bucket/rapports/rapport.csv`.
> `ListBucket` est inutile si la clé est connue (un objet absent renvoie alors `AccessDenied` au lieu de `NoSuchKey`).

---

## 15. Nettoyage

| Élément | Action | Preuve |
|---|---|---|
| Access key | Désactivée puis supprimée (console) | `list-access-keys` -> `[]` |
| Rôle, policies, utilisateur | `detach` / `delete` (CLI) | `NoSuchEntity` x3 |
| Bucket | Vidé puis supprimé (console) | `head-bucket` -> 404 |
| Session CLI | `aws logout`, session tp-role expirée | `get-caller-identity` échoue |
| Secrets locaux | `.secrets/` supprimé | |

![Clé supprimée](pictures/etape15-cle-supprimee.png)
![Bucket vidé](pictures/etape15-bucket-vide.png)
![Bucket supprimé](pictures/etape15-bucket-supprime.png)

✅ Plus aucune ressource du TP. MFA conservé, plan Free.

---

## Questions de compréhension

| # | Question | Réponse |
|---|---|---|
| 1 | Builder ID vs utilisateur IAM | Builder ID = la personne (console, MFA). Utilisateur IAM = identité du compte, ici par API. |
| 2 | Pourquoi plus de groupes IAM | La nouvelle expérience bloque `CreateGroup`, `AttachGroupPolicy`, `AddUserToGroup`. |
| 3 | Free plan et consommation S3 | Stockage et requêtes consomment les crédits, limités en durée et en solde. |
| 4 | Authentification vs autorisation | Reconnaître l'identité vs décider ce qu'elle peut faire. |
| 5 | ARN de ListBucket vs GetObject | La liste porte sur le bucket, la lecture sur un objet (`/*`). |
| 6 | Bucket policy sans policy S3 sur l'user | Dans le même compte, un Allow qui vise l'utilisateur dans la ressource suffit. |
| 7 | Allow + Deny explicite | Refus : le Deny explicite l'emporte. |
| 8 | Les 3 documents AssumeRole | Trust policy, `sts:AssumeRole` de l'utilisateur, policy S3 du rôle. |
| 9 | Pourquoi pas AmazonS3FullAccess | Moindre privilège : lire le seul bucket du TP suffit. |
| 10 | Quoi nettoyer | Clé, permissions, rôle, utilisateur, policy, objets/bucket, secrets locaux. |
