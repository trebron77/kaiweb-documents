# État du projet WaveFi — point d'entrée

> **Dernière mise à jour : 22 novembre 2026.**
> À lire en premier. Si une information contredit ce fichier, ce fichier est probablement en retard :
> mets-le à jour avant de continuer.

---

## 1. Situation

- **Aucun client en production.** Aucun abonné, aucune facture émise, aucune donnée client sur le VPS.
- Projets Lovable : **Pixel Perfect Clone** (vitrine `wavefi.tech`), **WaveFi Marketing Cloud** (app
  `app.wavefi.tech`), **Fenua Voice Quotes** (projet distinct — ne pas confondre).
- Société : SASU KaiWeb Marketing en cours d'immatriculation. Siège 38 rue du Maréchal Foch, Papeete.
  Franchise en base de TVA.

## 2. Ce qui est fait

| Domaine | État |
|---|---|
| **Infrastructure** | VPS `31.220.21.53` monté à **8 Go / 96 Go / 2 vCPU** le 21/11. Portail et RADIUS vérifiés. |
| **Supervision** | `check_vps.py` toutes les 6 h, silencieux sauf incident. |
| **Grille tarifaire** | 9 990 / 26 900 / 79 900 · Enterprise dès 149 000 · lieux 1/3/10 · invités 1 000/3 000/10 000. |
| **Vitrine** | Tarifs publiés et vérifiés (CGU, SLA, pack, mention XPF). |
| **Application** | Grille en source unique, textes alignés, jauges et journal de support — **non publiée**. |
| **Documents légaux** | CGU-CGV **v1.4** (effet 22/11/2026), remboursement **v1.2**, Annexe 5 SLA **v1.2**. |
| **Dodo** | 7 produits (3 mensuels, 2 annuels, pack), libellé `DODO_PAY_WAVEFI`, 3D Secure activé. |
| **WhatsApp** | Numéro **+689 89 63 73 06** déjà sur l'API Cloud — test envoyé depuis l'app le 23/10/2026. |

## 3. Ce qui reste ouvert

| Sujet | Où c'est bloqué |
|---|---|
| **Business 12 mois** (Dodo) | plafond relevé à **10 000 USD** le 24/11 → produit à **publier** puis à mapper dans l'app |
| **Vérification d'entreprise Meta** | en cours |
| **Modèles WhatsApp** | à déposer : `bienvenue_wifi`, `offre_du_mois`, `demande_avis` |
| **Envoi de campagnes** | à construire — c'est la valeur du produit, et elle n'existe pas encore |
| **Compteurs** | jauges en place, base d'événements à câbler sur l'envoi réel |
| **Le port** (8 Grands Comptes) | devis envoyé, attend la copie de la transmission au service informatique |
| **UniFi** | ✅ contrôleur installé le 22/11 (`https://31.220.21.53:8443`) — reste à adopter la borne mardi |
| **CGU v1.4 sur le site** | la vitrine publie encore la v1.3 avec des prix neufs |

## 3 bis. Compte de test — à ne pas confondre avec un défaut

Le compte de test de Norbert affiche **« Lieux 3 / 1 »** alors qu'il est en Starter. Ces trois lieux
sont des **données de démonstration**, créées avant le changement de grille et **gardées volontairement**
pour les rendez-vous. Ce n'est pas un dépassement de quota à signaler.

## 4. Les pièges à ne pas répéter

| Piège | La vérité |
|---|---|
| Numéros WhatsApp | **WaveFi = 89 63 73 06** · **FenuaFact = 87…**. Ne jamais mélanger. |
| Le numéro WaveFi serait « à migrer » | **Faux.** Il est déjà sur l'API Cloud depuis octobre. |
| Devise | Le code est **XPF**. « XFP » n'existe pas. |
| Facture Dodo | Toujours en **USD** — Dodo ne sait pas émettre en XPF (confirmé le 24/11). D'où la note de conversion. |
| Devise du checkout | S'ouvre **en USD par défaut** — Dodo ne peut pas fixer XPF. Le client doit choisir XPF lui-même. |
| Taxe pour un client polynésien | **0 %**. Les 10 % d'un aperçu ne concernent pas nos clients. |
| Identifiant du pack | `pdt_0NsX5JzIGjhO3pETsGFX0` — finit par le **chiffre zéro**. |
| Renommer un produit Dodo | Sans risque sur les prix ; **jamais** sur ce que le produit donne (créer un nouveau). |
| « Enregistré » chez Lovable | ≠ « publié ». Vérifier sur `wavefi.tech`, jamais dans l'aperçu. |

## 5. Où trouver quoi

| Besoin | Fichier |
|---|---|
| Grille et application | `02_Produit_WaveFi/2026-11-22-application-grille-tarifaire.md` |
| Documents légaux | `01_Administratif_et_Juridique/7_Documents_Legaux_SaaS/` |
| Meta / WhatsApp | `ops/meta-whatsapp-etat.md` |
| Serveur | `ops/MAINTENANCE_VPS.md` |
| Grands comptes | `03_Commercial_et_Prospection/8_Grands_Comptes/` |
| Journal | `06_Suivi_Projet_et_Journal/` |
| Tests de paiement Dodo | `04_Finance_et_Comptabilite/5_Tests_Paiement_Dodo/` |

---

**Règle de tenue :** toute décision prise dans une conversation doit atterrir ici ou dans un fichier
cité ci-dessus, le jour même. Une décision qui ne vit que dans un chat est une décision perdue.

## 5 bis. Sécurité de la base — audit RLS du 24/11/2026

Audit des **26 tables** de la base WaveFi Marketing Cloud. Toutes les tables clients filtrent sur
`revendeur_id` appartenant à `auth.uid()` : **aucune fuite inter-comptes**.

| Point | Constat | Action |
|---|---|---|
| `pack_options`, `plan_limites` | `auth.uid() IS NOT NULL` — catalogue global, aucune donnée de compte | rendre la règle explicite, colonnes publiques seulement |
| **`support_entries`** | le revendeur peut lire **la ligne entière**, donc la note interne réservée au Super Admin. RLS filtre les lignes, pas les colonnes | vue publique sans la colonne de note, ou `REVOKE SELECT` sur la colonne |
| `cron_jetons`, `revendeur_brevo`, `system_events`, `whatsapp_webhook_events` | aucune politique → accès client bloqué, serveur uniquement | rien à faire |
| `revendeurs` | pas de politique Super Admin, contrairement à `audit_logs` et `support_entries` | vérifier que l'interface admin passe par le service role |

**Règle retenue :** masquer un champ dans l'interface ne le protège pas. Toute donnée à ne pas exposer
doit l'être au niveau de la base — vue restreinte ou privilège de colonne.

---

## 6. Contacts, boîtes et numéros — à ne pas confondre

| Élément | Valeur | Usage / piège |
|---|---|---|
| `contact@wavefi.tech` | boîte principale | contact général, expéditeur des e-mails, adresse de secours |
| `dpo@wavefi.tech` | **redirige vers `contact@wavefi.tech`** *(vérifié le 28/11/2026)* | adresse citée dans les Mentions légales et la Confidentialité |
| `support@wavefi.tech` | **fonctionnelle** *(vérifié le 28/11/2026)* | canal de support cité dans l'Annexe 5 (SLA) — le SLA promet donc un canal réel |
| **Numéro WaveFi `89 63 73 06`** | **API WhatsApp uniquement** | ⚠️ **non joignable par téléphone** : un numéro de l'API Cloud est mobilisé par la plateforme. Ne jamais le publier comme contact humain, et aucune redirection n'est possible |
| **Mobile Norbert `87 07 70 19`** | joignable | **c'est ce numéro qui figure dans les Mentions légales v1.2 et la Confidentialité v1.2** |
| Numéro FenuaFact `87 04 51 05` | joignable | produit distinct — ne pas mélanger |

**Règle :** un numéro publié dans un document légal doit être **réellement joignable**. Publier un
numéro d'API est pire que ne rien publier : le client appelle, personne ne décroche.

---

## 7. Produits Dodo — état vérifié le 28/11/2026

| Produit | Identifiant | Prix | Type | Remarque |
|---|---|---|---|---|
| WaveFi Starter | `pdt_0Nr6slWtU9ADTw47cvZhN` | 9 990 XPF | abonnement mensuel | |
| WaveFi Pro | `pdt_0Nr6t27lv63qk6WvSBddY` | 26 900 XPF | abonnement mensuel | |
| WaveFi Business | `pdt_0Nr6tGhdGGNYuaqx0lZO5` | 79 900 XPF | abonnement mensuel | |
| Starter — 12 mois | `pdt_0NsX2RTJhtoNegWB40Liq` | 107 892 XPF | abonnement **1 an** | remise 10 % incluse |
| Pro — 12 mois | `pdt_0NsX2psrlXtirqXBNi2CC` | 290 520 XPF | abonnement **1 an** | remise 10 % incluse |
| **Business — 12 mois** | **`pdt_0NseKgpbrsyb0vQr8XKyn`** | **862 920 XPF** | **abonnement 1 an** | créé le 24/11 — **intervalle vérifié : 1 année**, taxes incluses |
| Pack +1 000 invités | `pdt_0NsX5JzIGjhO3pETsGFX0` | 7 990 XPF | abonnement mensuel | option, pas un plan |
| WaveFi Free | `pdt_0Nr6sH…` *(à compléter)* | 0 XPF | abonnement | plan gratuit, créé le 02/11 |
| **FenuaFact Essentiel** | `pdt_0NseEqzCyY…` *(à compléter)* | 7 950 XPF | abonnement | **produit FenuaFact dans le compte WaveFi** — 18/11 |
| **FenuaFact Pro** | `pdt_0NseErah…` *(à compléter)* | 12 900 XPF | abonnement | **produit FenuaFact dans le compte WaveFi** — 18/11 |

**À retenir sur Business 12 mois :** la crainte d'un prélèvement mensuel de 862 920 XPF est écartée — le champ « Répéter le paiement tous les » est bien réglé sur **1 Année**. La taxe de 10 % affichée dans l'aperçu vient du **pays de référence de la prévisualisation** : un acheteur polynésien paie **0 %** (vérifié sur deux factures les 23/10 et 23/11).

**Reste à confirmer :** le produit est-il **actif** ou en brouillon ? Le tableau de bord affichait « 2 produits actifs » sur 14 — à contrôler avant de le proposer.

**Inventaire du 28/11/2026 — 14 produits au total, 4 archivés, 10 restants.** Les identifiants marqués
« à compléter » sont tronqués sur la capture : à relever avec le bouton de copie Dodo.

**Point d'attention :** les produits **FenuaFact** (Essentiel 7 950, Pro 12 900) sont créés dans le
**même compte Dodo** que WaveFi. Si FenuaFact devient une entité ou une offre distincte, il faudra
les isoler — sinon un client FenuaFact apparaîtra dans les revenus WaveFi, et inversement.

**Angle mort restant :** le tableau de bord affiche « 2 produits actifs » sur 10, sans dire lesquels.
Le bouton **Filtres** de la liste permet de filtrer par statut et de les identifier. À faire et à
consigner ici : savoir quels produits sont réellement vendables conditionne tout le tunnel d'achat.
