# Journal — KaiWeb

> Une entrée par session de travail. Ce journal raconte **ce qui a été décidé et produit**, pas
> l'état courant (voir les `SESSION_SUIVANTE.md` de chaque projet). Il commence le 5 décembre 2026.

## 2026-12-05 — Agents NAIOM, briefs de marque et premiers carrousels

### Contexte

Norbert a acheté six packs d'agents NAIOM (Léa, Emma, Nina, Sacha, Victor, Jules) et a demandé
d'auditer leur contenu avant de choisir quoi intégrer. Les packs ont été transférés sur le serveur,
extraits et lus sans être exécutés.

### Ce qui a été décidé

- **Adopter Léa** : son prompt est le plus complet (formats, frameworks, carrousels).
- **Adapter Jules et Victor** quand des calls seront disponibles.
- **Ne pas adopter le pipeline de Sacha** : `prospection_wifi` est plus complet (10 étapes,
  scoring, Hunter, Brevo, terrain).
- **Différer Emma** (Arcads payant, aucune publication réelle) et **Nina** (scraping fragile).
- **Ne pas faire tourner la plateforme Next.js** comme cœur du système : Anthropic uniquement,
  pas de licence, pas de publication Meta/Brevo/commentaires.
- **FenuaFact** : persona principal = artisan BTP seul/2-5 ; espaces verts et mécanique auto en
  secondaires ; TPE/PME plus tard (v0.1 mono-utilisateur) ; « patenté » = statut, pas persona.

### Ce qui a été produit

| Élément | Emplacement |
|---|---|
| Six prompts consolidés + matrice | `agents/` (dépôt outils, hors dépôt de documents) |
| Skill DSH de rédaction sociale | `.dsh/skills/social-content` (hors dépôt) |
| Générateur markdown → PNG, thèmes WaveFi/FenuaFact | `/root/workspace/tools/carousels/` (hors dépôt) |
| Brief de marque WaveFi | [`wavefi/brand.md`](wavefi/brand.md) |
| Brief de marque FenuaFact | [`fenuafact/brand.md`](fenuafact/brand.md) |
| Carrousel WaveFi + légende | [`wavefi/05_Marketing…/carrousels/2026-12-05-wifi-qui-raconte/`](wavefi/05_Marketing_et_Communication/2_Reseaux_Sociaux/carrousels/2026-12-05-wifi-qui-raconte/) |
| Carrousel FenuaFact + légende | [`fenuafact/marketing/carrousels/2026-12-05-devis-whatsapp/`](fenuafact/marketing/carrousels/2026-12-05-devis-whatsapp/) |
| Dépôt d'outils dédié | `github.com/trebron77/kaiweb-outils` (commit `af8d87c`) |

### État

- Documents commités et poussés : `600c1b3`.
- Outils : dépôt `outils-kaiweb` poussé sur `trebron77/kaiweb-outils` (commit `af8d87c`), clé de déploiement `outils_push`.
- **Aucune publication** : les carrousels sont des brouillons soumis à validation.
- Point ouvert : le téléphone de WaveFi diverge entre le README (`87 70 01 79`) et la page
  Facebook (`87 07 70 19`).

### Prochaine session

Lire le `SESSION_SUIVANTE.md` du projet concerné :
[WaveFi](wavefi/ops/SESSION_SUIVANTE.md) · [FenuaFact](fenuafact/ops/SESSION_SUIVANTE.md).

## 2026-12-05 — Étude du SaaS de prospection B2B

- Positionnement retenu pour l'étude : vertical BTP/artisans, puis agences/installateurs.
- Trois documents produits dans `wavefi/03_Commercial_et_Prospection/etude-saas-prospection/` :
  modèle de coûts/marge, guide d'entretiens (5 artisans + 2 agences), grille tarifaire testable.
- Modèle : abonnement + crédits, pas d'illimité. Scénario de base : 74-79 % de marge de
  contribution ; 59-67 % si le support double.
- Prochaine étape : 7 entretiens, 3 pilotes payants, puis décision go/no-go avant l'interface.
