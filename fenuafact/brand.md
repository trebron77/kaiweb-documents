---
client: fenuafact
statut: actif
derniere-mise-a-jour: 2026-12-05
sources:
  - README.md
  - marketing/calendrier-decembre-2026.md
  - marketing/facebook-instagram-procedure.md
  - ops/ETAT_TECHNIQUE.md
---

# FenuaFact — brief de marque

> Fichier lu par les agents de contenu avant toute production. Il fixe le ton, les personas,
> les interdits et les coordonnées. Il ne remplace pas les documents produit.

## Identité

- **Marque** : FenuaFact, produit de **KaiWeb Marketing** (SASU en constitution, Papeete).
- **Activité** : SaaS de **devis et factures par dictée WhatsApp** pour les artisans et TPE de
  Polynésie française. L'artisan envoie un vocal ; FenuaFact transcrit, comprend, chiffre,
  génère un PDF conforme et le renvoie.
- **État** : produit **en production** sur `https://fenuafact.com` (novembre 2026).
- **Extension prévue** : Nouvelle-Calédonie et Wallis-et-Futuna.
- **Promesse** : « Ton devis en 2 minutes, sans quitter le chantier. »

## Positionnement

- **Ce que ça remplace** : le carnet, Word, Excel, le soir après le chantier.
- **Ce que ça change** : l'artisan dicte pendant que l'information est fraîche ; le devis est
  chiffré, numéroté et prêt à envoyer avant qu'il reparte.
- **Ce que ça n'est pas** : un logiciel de compta, un CRM, un outil multi-utilisateurs (v0.1),
  un service de signature électronique ou de paiement en ligne.

## Personas

> **« Patenté » est un statut administratif, pas un persona.** On cible des métiers et des
> situations d'achat ; le statut sert au ciblage (listes, institutions), jamais au message.

### Primaire — l'artisan du bâtiment (solo ou 2-5 salariés)

Plombier, électricien, menuisier, maçon, peintre, carreleur. Il travaille sur chantier, décide
seul, consulte son téléphone entre deux tâches, utilise déjà WhatsApp tous les jours.

- **Moment de douleur** : fin de journée, le client attend son devis, il faut tout retaper.
- **Peur** : perdre une ligne, se tromper de TVA, oublier de relancer.
- **Objections** : « je n'ai pas le temps », « je ne suis pas doué en informatique »,
  « mon carnet me suffit », « encore un abonnement ».
- **Déclencheurs** : un devis demandé sur place, un gros chantier, une échéance fiscale.
- **Preuve à montrer** : un vocal de 30 secondes, un PDF propre, aucune nouvelle app à installer.

### Secondaires

| Segment | Ce qui change dans le message |
|---|---|
| **Espaces verts / paysagistes** | contrats d'entretien récurrents, facturation mensuelle, saisonnalité |
| **Mécanique auto / garages** | devis pièces + main-d'œuvre, client qui attend, chiffrage rapide |

### Plus tard — TPE/PME

Le v0.1 est **mono-utilisateur**. Les PME demandent des rôles, un import comptable, plusieurs
utilisateurs : ne pas les cibler dans la communication tant que ces fonctions n'existent pas.
Le discours « TPE/PME » est trop large et crée une attente que le produit ne couvre pas encore.

## Ton

- **Tutoiement**, direct, concret, ton « chantier ».
- Une idée par phrase. Pas de jargon : digitalisation, transformation, productivité, synergie.
- Parler du quotidien de l'artisan, pas de technologie.
- Français ; noms locaux exacts (Tahiti, Papeete, Moorea…).

## Palette et visuels

- **Bleu nuit** `#1F3A5F` + **or** `#C9A227`, fond sombre (`#0D1B2A`).
- **Typographie** : sans-serif (Inter), titres serrés.
- **Style** : visuels **typographiques** composés, pas de photo, pas d'image générée par IA.
- Logo et visuels : `marketing/visuels/`.

## Interdictions

1. Aucun chiffre, aucune statistique, aucun témoignage inventé.
2. Pas de superlatifs non prouvés : révolutionnaire, unique, garanti, leader.
3. Ne pas promettre ce que le v0.1 ne fait pas : multi-utilisateurs, signature, paiement en ligne,
   import comptable, relances automatiques.
4. Ne pas annoncer « gratuit » : les offres sont payantes (Essentiel 7 950 XPF, Pro 12 900 XPF).
5. Ne pas mélanger avec la voix WaveFi (vouvoiement, établissements, WiFi) : ce sont deux marques.
6. Ne pas exposer de données personnelles dans un visuel ou une légende.

## Canaux et rythme

| Canal | Adresse | Rythme |
| --- | --- | --- |
| Facebook | `facebook.com/fenuafact` | mardi et jeudi, 18h00 (Tahiti) |
| Instagram | `instagram.com/fenuafact` | mardi et jeudi, 18h00 |
| WhatsApp | `https://fenuafact.com/wa` | lien direct, message pré-rempli |

- Facebook : lien en **premier commentaire épinglé**.
- Instagram : lien en bio (`fenuafact.com/wa`, titre « Essayer FenuaFact »).

## Contacts

- Site : `https://fenuafact.com`
- Essai / WhatsApp : `https://fenuafact.com/wa`
- Téléphone public : `+689 87 04 51 05`
- Facebook : `facebook.com/fenuafact` · Instagram : `instagram.com/fenuafact`

## Offres (à date)

| Offre | Prix | Périmètre |
| --- | --- | --- |
| Essentiel | 7 950 XPF | devis/factures par vocal, PDF conforme |
| Pro | 12 900 XPF | + relances réservées au Pro |

Prix publics constatés en production au 2026-11-17. À revérifier avant toute communication.

## Formats éditoriaux

- Post court Facebook/Instagram (600-1 200 signes), tutoiement.
- Carrousel 5-7 slides (1:1), typographique, bleu nuit/or.
- Script Reel/TikTok (20-45 s), hook ≤ 10 mots.
- Légende + hashtags (3-8, mix large + local).

## Liens de production

- Générateur : `tools/carousels/` — `--theme fenuafact --brand FenuaFact --handle @fenuafact`.
- Calendrier et visuels existants : `marketing/`.
