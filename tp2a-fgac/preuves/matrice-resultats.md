# Matrice des résultats – TP4

| Opération / scénario | Résultat observé | Statut |
|---|---|---|
| Admin : `describe-table` au début | Table `NovaUsersTP2A`, `ACTIVE`, clé `id` | Réussi |
| Admin : `GetItem` `001` et `002` | Items présents avec tous les attributs | Réussi |
| Support : `GetCallerIdentity` | ARN IAM `tp2a-dynamo-reader` | Réussi |
| Support : `GetItem` avant policy | `AccessDeniedException` | Refus attendu |
| Support : `GetItem` projection `id,username,email` | Attributs autorisés retournés | Autorisé |
| Support : `GetItem` projection `id,ssn` | `AccessDeniedException` | Refus attendu |
| Support : `GetItem` sans projection | `AccessDeniedException` | Refus attendu |
| Support : `Query` clé `001`, projection autorisée | 1 item retourné | Autorisé |
| Support : `Scan` projection autorisée | 2 items retournés | Autorisé en v1 |
| Support : `Scan ALL_ATTRIBUTES` | `AccessDeniedException` | Refus attendu |
| Support : `PutItem` id `999` | `AccessDeniedException` | Refus attendu |
| Admin : `describe-table` en fin de séance | `ResourceNotFoundException` | À clarifier |
| Admin : `iam get-user` en fin de séance | `NoSuchEntity` | À clarifier |
Version 2 : GetItem clé 001	Test effectué. Traces CloudWatch non conservées.
Version 2 : GetItem clé 002	Test effectué. Traces CloudWatch non conservées.
Version 2 : Query clé 001 / 002	Test effectué. Traces CloudWatch non conservées.
Version 2 : Scan	Test effectué. Traces CloudWatch non conservées.

**Note :** les erreurs de fin de séance sont compatibles avec une suppression, mais aucune commande de suppression n'apparaît dans les traces et les résultats contredisent les contrôles antérieurs. Ne pas déclarer le nettoyage confirmé sans vérification dans le bon projet AWS.
