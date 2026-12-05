# Outils KaiWeb — sauvegarde

Ce dossier contient une **sauvegarde Git** du dépôt d'outils (agents, générateur de carrousels,
skill `social-content`), en attendant la création du dépôt GitHub dédié.

| Élément | Valeur |
|---|---|
| Bundle | `kaiweb-outils-2026-12-05.bundle` |
| Commit | `bf19168` |
| Taille | 66 Ko |
| Contenu | `agents/`, `carousels/`, `skills/social-content/`, `install.sh` |

## Récupérer sur le PC

Depuis un clone de `kaiweb-documents` :

```bash
git clone outils/kaiweb-outils-2026-12-05.bundle kaiweb-outils
cd kaiweb-outils
git log --oneline -1
```

Puis, sur le serveur, `./install.sh` installe les sources aux emplacements live.

## Dépôt dédié (à créer)

Dépôt prévu : `trebron77/kaiweb-outils` (privé).
Clé de déploiement à ajouter : voir `/root/workspace/.ssh/outils_push.pub` sur le serveur.
Une fois le dépôt créé et la clé ajoutée avec accès en écriture :

```bash
cd /root/workspace/outils-kaiweb
git push -u origin main
```

Le bundle pourra alors être supprimé de ce dossier.
