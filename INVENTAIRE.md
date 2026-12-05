# Inventaire des fichiers produits

> Dernière mise à jour : 2026-12-05. Ce fichier recense ce qui a été créé ou modifié depuis le
> début, avec le chemin serveur et le chemin GitHub.

## Les trois dépôts

| Dépôt | Rôle | URL |
|---|---|---|
| `kaiweb-documents` | documents WaveFi + FenuaFact + journal | https://github.com/trebron77/kaiweb-documents |
| `kaiweb-outils` | agents, générateur de carrousels, skill | https://github.com/trebron77/kaiweb-outils |
| `wavefi-prospection` | code du pipeline de prospection (historique) | https://github.com/trebron77/wavefi-prospection |

**Attention aux chemins :** sur le serveur, le dépôt de documents est dans
`/root/workspace/projets-clients/wavefi/`. Sur GitHub, sa racine correspond directement à
`wavefi/` et `fenuafact/`. Il y a donc un niveau de moins.

## WaveFi

| Élément | Chemin serveur | Chemin GitHub |
|---|---|---|
| Brief de marque | `/root/workspace/projets-clients/wavefi/wavefi/brand.md` | `wavefi/brand.md` |
| Session suivante | `.../wavefi/ops/SESSION_SUIVANTE.md` | `wavefi/ops/SESSION_SUIVANTE.md` |
| Carrousel « Votre WiFi connecte » | `.../wavefi/05_Marketing_et_Communication/2_Reseaux_Sociaux/carrousels/2026-12-05-wifi-qui-raconte/` | `wavefi/05_Marketing_et_Communication/2_Reseaux_Sociaux/carrousels/2026-12-05-wifi-qui-raconte/` |
| Étude SaaS prospection | `.../wavefi/03_Commercial_et_Prospection/etude-saas-prospection/` | `wavefi/03_Commercial_et_Prospection/etude-saas-prospection/` |
| Audit agent historique | `.../wavefi/ops/audit-agent-legacy-2026-11-14.md` | `wavefi/ops/audit-agent-legacy-2026-11-14.md` |
| Runbook prospection | `.../wavefi/ops/runbook-prospection.md` | `wavefi/ops/runbook-prospection.md` |
| Notification Discord | `.../wavefi/ops/notify-prospection.py` | `wavefi/ops/notify-prospection.py` |
| Agent de code archivé | `.../wavefi/Archives/legacy-agent/` | `wavefi/Archives/legacy-agent/` |
| Archive WaveFi d'origine | `.../wavefi/Archives/projet_wavefi_propre_2026-11-14.zip` | `wavefi/Archives/projet_wavefi_propre_2026-11-14.zip` |

L'archive d'origine avait aussi importé 156 fichiers dans les catégories
`wavefi/01_Administratif_et_Juridique/` à `wavefi/06_Suivi_Projet_et_Journal/` et `wavefi/Archives/`.

## FenuaFact

| Élément | Chemin serveur | Chemin GitHub |
|---|---|---|
| Brief de marque | `/root/workspace/projets-clients/wavefi/fenuafact/brand.md` | `fenuafact/brand.md` |
| Session suivante | `.../fenuafact/ops/SESSION_SUIVANTE.md` | `fenuafact/ops/SESSION_SUIVANTE.md` |
| Carrousel « Ton devis » | `.../fenuafact/marketing/carrousels/2026-12-05-devis-whatsapp/` | `fenuafact/marketing/carrousels/2026-12-05-devis-whatsapp/` |

## Journal et index

| Élément | Chemin serveur | Chemin GitHub |
|---|---|---|
| Journal des sessions | `/root/workspace/projets-clients/wavefi/JOURNAL.md` | `JOURNAL.md` |
| Carte du dépôt | `.../wavefi/README.md` | `README.md` |
| Cet inventaire | `.../wavefi/INVENTAIRE.md` | `INVENTAIRE.md` |

## Outils (dépôt `kaiweb-outils`)

| Élément | Chemin serveur | Chemin GitHub |
|---|---|---|
| Dépôt local | `/root/workspace/outils-kaiweb/` | — |
| README | `.../outils-kaiweb/README.md` | `README.md` |
| Prompts d'agents | `.../outils-kaiweb/agents/` | `agents/` |
| Générateur de carrousels | `.../outils-kaiweb/carousels/` | `carousels/` |
| Skill social-content | `.../outils-kaiweb/skills/social-content/SKILL.md` | `skills/social-content/SKILL.md` |
| Installation | `.../outils-kaiweb/install.sh` | `install.sh` |

## Outils déployés sur le serveur (non versionnés)

| Élément | Chemin |
|---|---|
| Générateur actif (avec `node_modules` et Chromium) | `/root/workspace/tools/carousels/` |
| Agents consolidés | `/root/workspace/agents/` |
| Skill chargé par DSH | `/root/workspace/.dsh/skills/social-content/SKILL.md` |
| Pipeline de prospection cloné | `/root/workspace/projets-clients/wavefi/wavefi/ops/legacy-agent/prospection_wifi/` |
| Environnement Python du pipeline | `.../ops/legacy-agent/.venv/` (410 Mo, ignoré par Git) |

## Fichiers racine

| Élément | Chemin |
|---|---|
| Guide global | `/root/workspace/README.md` |
| Identité de l'agent | `/root/workspace/persona-hotumana.md` |
| Lien `ops` (compatibilité cron) | `/root/workspace/ops` → `projets-clients/wavefi/wavefi/ops` |

## Sur le PC

```bash
git clone git@github.com:trebron77/kaiweb-documents.git
git clone git@github.com:trebron77/kaiweb-outils.git
```

Puis, dans `kaiweb-documents/`, les chemins sont ceux de la colonne « Chemin GitHub ».
Pour réinstaller les outils sur un serveur : `cd kaiweb-outils && ./install.sh`.
