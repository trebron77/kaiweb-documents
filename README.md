# KaiWeb — documents

Dépôt privé des **documents** de KaiWeb Marketing (SASU en constitution, Papeete).
Il ne contient **aucun code applicatif** — celui-ci vit dans trois dépôts séparés (voir plus bas).

## Carte du dépôt

| Dossier | Contenu |
|---|---|
| `wavefi/` | Projet **WaveFi** — administratif, produit, commercial, finance, marketing, ops |
| `fenuafact/` | Projet **FenuaFact** — produit, ops, marketing, pages légales |
| `outils/` | Sauvegarde Git du dépôt d'outils (agents, carrousels, skill) |
| `JOURNAL.md` | Journal daté des sessions |

### Les points d'entrée utiles

| Besoin | Fichier |
|---|---|
| **Que faire à la prochaine session WaveFi** | `wavefi/ops/SESSION_SUIVANTE.md` |
| **Que faire à la prochaine session FenuaFact** | `fenuafact/ops/SESSION_SUIVANTE.md` |
| Journal des décisions et productions | `JOURNAL.md` |
| Où en est le projet WaveFi | `wavefi/ops/ETAT_DU_PROJET.md` |
| Où en sont Facebook, Instagram, Messenger | `wavefi/ops/facebook-instagram-etat.md` |
| Où en est WhatsApp (webhook, tarifs Meta) | `wavefi/ops/meta-whatsapp-etat.md` |
| Quelles commandes, et comment les lancer | `wavefi/ops/COMMANDES_TECHNIQUES.md` |
| Versions des documents légaux | `wavefi/01_Administratif_et_Juridique/7_Documents_Legaux_SaaS/JOURNAL_VERSIONS_LEGALES.md` |
| État technique FenuaFact | `fenuafact/ops/ETAT_TECHNIQUE.md` |

## Les autres dépôts

| Dépôt | Rôle |
|---|---|
| `trebron77/kaiweb-documents` | **ce dépôt** — les documents |
| `trebron77/wavefi-marketing-cloud` | code de l'application WaveFi |
| `trebron77/kaiweb-outils` *(à créer)* | outils : agents, carrousels, skill |
| *(vitrine)* | code du site `wavefi.tech` |
| *(FenuaFact)* | code de l'application FenuaFact |

**Trois rôles, trois dépôts.** Les documents ne vont pas dans le code, le code ne va pas dans les
documents.

## Règles

1. **Aucun secret dans ce dépôt.** Pas de clé API, pas d'URL de webhook, pas de mot de passe. Les
   `.env` réels sont ignorés par Git ; seuls les `.env.example` sont versionnés.
2. **Un seul dossier `fenuafact` fait foi** — celui qui est **dans** ce dépôt. Il existe une copie
   obsolète à côté (`projets-clients/fenuafact`) : ne rien y modifier, les changements n'arriveraient
   jamais ici.
3. **Documents légaux : on modifie dans `A_CGU_CGV_Clients_Finaux/`, jamais dans
   `C_Versions_HTML_Site_Web/`** — voir le `LISEZ-MOI.md` de ce dossier.
4. **Pièces d'identité et procurations : jamais versionnées** (voir `.gitignore`).

## Synchronisation

- Serveur → PC : `Fetch origin` puis `Pull origin` dans GitHub Desktop
- PC → serveur : commit puis `Push origin`
