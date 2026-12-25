# Installation de Thim Patch Shield

## Prérequis

- Un serveur Nova-Life fonctionnel.
- Un accès au dossier `Plugins` du serveur.
- Des droits d'écriture sur le dossier du plugin.
- Un espace disque suffisant pour conserver les sauvegardes.
- Le fichier `ThimPatchShield.dll` téléchargé depuis une Release officielle.

## Installation

1. Arrêtez le serveur.
2. Placez `ThimPatchShield.dll` directement dans le dossier `Plugins`.
3. Redémarrez le serveur.

Au premier lancement, le plugin crée automatiquement son dossier de travail :

```text
Plugins/ThimoutePatchShield/
```

Le fichier principal est ensuite disponible ici :

```text
Plugins/ThimoutePatchShield/config.json
```

Le dossier contenant l'historique des sauvegardes est créé dans le même répertoire.

## Configuration initiale

Avant d'utiliser le plugin sur un serveur en production, vérifiez dans `config.json` :

- l'intervalle des sauvegardes automatiques ;
- les déclenchements liés aux redémarrages ;
- les catégories et les fichiers sauvegardés ;
- le nombre maximal de sauvegardes conservées ;
- l'activation de la compression ;
- les niveaux d'administration ;
- le nom de la commande ;
- les notifications Discord et le webhook facultatif.

Ne publiez jamais un fichier `config.json` contenant un webhook Discord actif.

## Première sauvegarde

1. Connectez-vous avec un compte administrateur.
2. Exécutez `/patchshield backup`.
3. Attendez le message de fin de sauvegarde.
4. Ouvrez `/patchshield`.
5. Vérifiez que la sauvegarde apparaît dans l'historique avec une date et une taille cohérentes.
6. Vérifiez que les fichiers attendus sont présents dans le dossier de sauvegarde.

## Test de restauration

Effectuez le premier test sur un serveur de développement ou sur une copie des données.

1. Placez le serveur en maintenance.
2. Vérifiez qu'aucun joueur n'est connecté.
3. Créez une sauvegarde récente.
4. Ouvrez `/patchshield`.
5. Sélectionnez la sauvegarde à restaurer.
6. Validez les deux confirmations.
7. Attendez la fin de l'opération.
8. Redémarrez le serveur si cela est demandé.
9. Contrôlez les fichiers et le fonctionnement des plugins restaurés.

## Mise à jour

1. Créez une sauvegarde complète.
2. Arrêtez le serveur.
3. Sauvegardez `Plugins/ThimoutePatchShield/` sur un autre emplacement.
4. Remplacez uniquement `ThimPatchShield.dll`.
5. Redémarrez le serveur.
6. Consultez les notes de version et vérifiez `config.json`.

Ne supprimez pas l'historique ou la configuration pendant une mise à jour.

## Désinstallation

1. Arrêtez le serveur.
2. Retirez `ThimPatchShield.dll` du dossier `Plugins`.
3. Déplacez les sauvegardes importantes vers un emplacement externe.
4. Conservez ou supprimez `Plugins/ThimoutePatchShield/` selon vos besoins.
5. Redémarrez le serveur.

## Problèmes courants

### Le plugin ne démarre pas

- Vérifiez que `ThimPatchShield.dll` se trouve directement dans `Plugins`.
- Vérifiez les droits de lecture et d'écriture.
- Consultez la console du serveur.

### La sauvegarde échoue

- Vérifiez l'espace disque disponible.
- Vérifiez les chemins et les catégories dans `config.json`.
- Vérifiez qu'aucun autre programme ne verrouille les fichiers.
- Consultez le journal du plugin.

### La sauvegarde n'apparaît pas dans l'historique

- Vérifiez que l'opération est terminée.
- Vérifiez le dossier de sauvegarde.
- Vérifiez la limite de rétention configurée.

### La restauration est inaccessible

- Vérifiez le niveau d'administration du joueur.
- Vérifiez que la sauvegarde existe encore.
- Vérifiez que la restauration est activée dans la configuration.

## Crédits

Développé par Thimoute.

Proposé et mis en avant par CookYourServ.

Support : https://discord.gg/4T2pZX9kYu
