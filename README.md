<p align="center"><img src="assets/banner.svg" width="100%" alt="Thim Patch Shield"></p>

<p align="center"><a href="https://github.com/ThimDev/Thim-Patch-Shield/releases/latest/download/ThimPatchShield.dll"><img src="assets/download.svg" height="56" alt="Télécharger ThimPatchShield.dll"></a></p>

Thim Patch Shield est un plugin de sauvegarde et de restauration pour les serveurs Nova-Life. Il automatise la création des sauvegardes, conserve un historique et permet au staff de restaurer une version antérieure depuis un panneau en jeu.

<p align="center"><img src="assets/features.svg" width="100%" alt="Fonctionnalités"></p>

## Commandes

| Commande | Fonction |
| --- | --- |
| `/patchshield` | Ouvrir le panneau de gestion |
| `/patchshield backup` | Créer immédiatement une sauvegarde |

Le nom `patchshield` peut être remplacé dans la configuration.

## Permissions

Les niveaux d'administration sont configurables séparément pour :

- créer une sauvegarde ;
- consulter l'historique ;
- supprimer une sauvegarde ;
- restaurer une sauvegarde ;
- modifier les réglages du plugin.

La restauration doit être réservée au niveau d'administration le plus élevé du serveur.

## Configuration

Le fichier principal est créé au premier démarrage :

```text
Plugins/ThimoutePatchShield/config.json
```

Il permet notamment de régler les déclencheurs automatiques, la rétention, la compression, les catégories sauvegardées, les permissions, le nom de la commande et les notifications Discord.

## Restauration contrôlée

La restauration est accessible depuis le panneau `/patchshield`. Elle demande deux confirmations successives avant de démarrer afin de limiter les erreurs de manipulation.

Le niveau d'administration nécessaire à une restauration peut être différent de celui utilisé pour consulter l'historique ou lancer une sauvegarde.

Une restauration doit être effectuée pendant une période de maintenance, sans joueur connecté. Redémarrez le serveur lorsque le plugin le demande afin que les fichiers restaurés soient correctement rechargés.

## Recommandation importante

Les sauvegardes locales ne protègent pas contre une panne complète du disque ou la perte de la machine. Conservez régulièrement une copie externe des sauvegardes importantes.

## Installation

1. Arrête le serveur.
2. Place `ThimPatchShield.dll` dans le dossier `Plugins`.
3. Redémarre le serveur.

La procédure complète est dans [INSTALLATION.md](INSTALLATION.md).

## Compatibilité

- Nova-Life Amboise
- Plugin serveur autonome, aucune dépendance

## Distribution

La DLL compilée est disponible dans les [Releases](../../releases). Le code source n'est pas publié.

---

<p align="center"><sub>Créé &amp; imaginé par Thimoute · Propulsé par CookYourServ · <a href="https://discord.gg/8DG7AsMDC">Support Discord</a></sub></p>
