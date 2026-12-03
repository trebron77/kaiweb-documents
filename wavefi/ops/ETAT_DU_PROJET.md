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

> **Facebook / Instagram / Messenger** : voir `facebook-instagram-etat.md`.

## 7. Produits Dodo — inventaire vérifié par l'API, 28/11/2026

> Relevé par `GET https://live.dodopayments.com/products` le 28/11/2026 à 11 h 15 (Tahiti).
> **C'est cette liste qui fait foi** : elle vient de l'API, pas du tableau de bord.
> Tous les produits sont en devise **XPF**, **taxes incluses**.

| # | Produit | Identifiant | Prix | Facturation |
|---|---|---|---|---|
| 1 | WaveFi Starter | `pdt_0Nr6slWtU9ADTw47cvZhN` | 9 990 XPF | mensuelle |
| 2 | WaveFi Pro | `pdt_0Nr6t27lv63qk6WvSBddY` | 26 900 XPF | mensuelle |
| 3 | WaveFi Business | `pdt_0Nr6tGhdGGNYuaqx0lZO5` | 79 900 XPF | mensuelle |
| 4 | WaveFi Starter — 12 mois | `pdt_0NsX2RTJhtoNegWB40Liq` | 107 892 XPF | **annuelle** |
| 5 | WaveFi Pro — 12 mois | `pdt_0NsX2psrlXtirqXBNi2CC` | 290 520 XPF | **annuelle** |
| 6 | **WaveFi Business — 12 mois** | **`pdt_0NseKgpbrsyb0vQr8XKyn`** | **862 920 XPF** | **annuelle** |
| 7 | Pack +1 000 invités | `pdt_0NsX5JzIGjhO3pETsGFX0` | 7 990 XPF | mensuelle |
| 8 | WaveFi Free | `pdt_0Nr6sSH3UF18vsOrb9VXd` | 0 XPF | mensuelle |
| 9 | **FenuaFact Essentiel** | `pdt_0NsEqzCgYeffcqEO2uWgz` | 7 950 XPF | mensuelle |
| 10 | **FenuaFact Pro** | `pdt_0NsEraHrapqMl6mlvENVD` | 12 900 XPF | mensuelle |

**14 produits au total, 4 archivés, donc 10 actifs.** Le compteur du tableau de bord annonce
« 2 produits actifs » : il ne mesure pas ce que l'on croit, et **il ne signale aucun blocage**.
Les 10 produits ci-dessus sont tous proposables à l'achat.

**Deux points à retenir :**

1. **Les abonnements annuels sont bien annuels.** `payment_frequency_interval` = `Year` pour les
   trois offres 12 mois — aucun risque de prélèvement mensuel de 862 920 XPF.
2. **Les produits FenuaFact sont dans le compte Dodo de WaveFi — et c'est voulu.**
   **Décision de Norbert, 28/11/2026 :** FenuaFact et WaveFi appartiennent tous deux à
   **KaiWeb Marketing**, et les regrouper dans un seul compte Dodo est **préférable d'un point de vue
   comptable** pour l'entité. Ne pas proposer de les séparer, ne pas relancer la question.

**Méthode à retenir :** pour connaître l'état réel du catalogue, interroger l'API — pas le tableau de
bord. Commande dans `COMMANDES_TECHNIQUES.md`.

---

## 8. Mapping des produits Dodo dans l'application — relevé du 28/11/2026

> Source : `src/lib/billing.ts` du projet WaveFi Marketing Cloud. **11 identifiants** connus.

| Identifiant | Plan | Durée |
|---|---|---|
| `pdt_0Nr6slWtU9ADTw47cvZhN` | Starter | mensuel |
| `pdt_0Nr6t27lv63qk6WvSBddY` | Pro | mensuel |
| `pdt_0Nr6tGhdGGNYuaqx0lZO5` | Business | mensuel |
| `pdt_0NsX2RTJhtoNegWB40Liq` | Starter | **annuel, engagement 12 mois** |
| `pdt_0NsX2psrlXtirqXBNi2CC` | Pro | **annuel, engagement 12 mois** |
| `pdt_0NseKgpbrsyb0vQr8XKyn` | Business | **annuel, engagement 12 mois** |
| `pdt_0NsX5JzIGjhO3pETsGFX0` | Pack +1 000 invités | option mensuelle |
| `pdt_0Nr6tVcOw8pIBOcw9o84W` | ancien pack +10 000 | archivé, reconnu, non proposé |
| `pdt_0NqLFkSuJbgNFhWt2m2T0` | ancien Starter | abonnés existants |
| `pdt_0NqLFkVJu7X70MlLc8ddF` | ancien Pro | abonnés existants |
| `pdt_0NqLFkXfhUQnpLCLVKcks` | ancien Business | abonnés existants |

`PRODUCT_TO_PLAN` donne le plan, `PRODUITS_ANNUELS` la durée, et le webhook conserve l'identifiant dans
`abonnements.dodo_product_id`.

### Les deux failles fermées le 28/11/2026

1. **Activation par étiquette.** Un produit inconnu pouvait activer un plan via `metadata.plan`
   (`starter`, `pro`, `business`). Désormais : **activation par identifiant du catalogue uniquement**.
2. **Produits étrangers.** Les produits **FenuaFact** (`pdt_0NsEqzCgYeffcqEO2uWgz`,
   `pdt_0NsEraHrapqMl6mlvENVD`) et **Free** (`pdt_0Nr6sSH3UF18vsOrb9VXd`) n'étaient pas au
   catalogue, mais suivaient le comportement « produit inconnu » — un abonné FenuaFact pouvait donc
   activer un plan WaveFi. Désormais : **aucun changement d'abonnement**, une trace
   `produit_dodo_inconnu` et une réponse `ok`.

**Règle :** un identifiant inconnu n'agit jamais. Il se trace, et c'est tout.

**Produits FenuaFact — décision du 28/11/2026 :** ils restent dans le compte Dodo de KaiWeb Marketing.
La trace `produit_dodo_inconnu` qu'ils déclenchent côté WaveFi est donc **normale et attendue** : c'est
un journal, pas une alerte. Aucun isolement de compte n'est prévu.

---

## 9. Dépôts Git — état au 28 novembre 2026

| Dépôt | Contenu | Statut |
|---|---|---|
| `trebron77/kaiweb-documents` | **documents** de KaiWeb Marketing — WaveFi **et** FenuaFact | ce dépôt-ci |
| `trebron77/wavefi-marketing-cloud` | **code de l'application** WaveFi | ✅ connecté, synchronisé |
| *(vitrine)* | **code du site** `wavefi.tech` | ✅ connecté le 28/11 |
| *(FenuaFact)* | **code FenuaFact** | ✅ déjà connecté |

**Règle : trois rôles, trois dépôts.** Les documents ne vont pas dans le code, le code ne va pas dans
les documents. Un dépôt de documents où l'on pousse une application devient illisible.

**Ce que GitHub apporte :** historique complet, retour arrière, copie hors de Lovable, et plus tard
des tests automatiques à chaque modification.

**Anomalie constatée le 28/11 :** il existe **deux dossiers `fenuafact`** —
`/root/workspace/projets-clients/fenuafact` (hors dépôt, obsolète) et
`/root/workspace/projets-clients/wavefi/fenuafact` (**celui du dépôt, à utiliser**).
Ne pas éditer celui de l'extérieur : les modifications n'arriveraient jamais sur GitHub.

---

## 10. Points à corriger quand les abonnements deviendront réels

| Sujet | Ce qui est fait | Ce qui manque |
|---|---|---|
| **Date de renouvellement** | l'application avance la date d'un mois (ou 12) quand elle est dépassée | **elle ne lit pas l'état réel de Dodo.** Si un prélèvement échoue, la date avance quand même et l'abonnement reste « Actif » → un client en impayé garde son accès |
| **Statut d'abonnement** | affiché depuis la base locale | doit venir des **webhooks Dodo** (`subscription.active`, `renewed`, `failed`, `cancelled`) |
| **Quotas de messages** | comptés localement, tests exclus | à confronter aux `pricing_analytics` de Meta |

**Règle :** un statut d'abonnement ne se **calcule** pas, il se **lit** chez celui qui encaisse. Tant qu'il n'y a pas de client, la correction d'affichage suffit ; au premier abonné, elle doit être remplacée.

---

## 11. Abonnement MyWiFi — résilié le 3 décembre 2026

| Élément | Valeur |
|---|---|
| Plan | MyWiFi **Connect** — 199 $US/mois (facturé **184,47 €**) |
| Soit en XPF | ≈ **22 000 XPF/mois** — **≈ 264 000 XPF/an** |
| Souscription | mai 2020 (exploitation d'Option Wif, arrêtée en mai 2023) |
| **Résiliation** | **3/12/2026**, via le portail Stripe. **Accès jusqu'au 5/12/2026**, aucun prélèvement ensuite |
| Coût évité | **≈ 264 000 XPF par an** |

**Pourquoi c'était inutile :** le service rendu (RADIUS et portail captif) est assuré depuis 2026 par
**OpenWISP + FreeRADIUS sur le VPS** (`MAINTENANCE_VPS.md`), et depuis le 29/11 par le **portail intégré
de la borne UniFi**. MyWiFi n'était plus appelé par l'application.

**Conséquence juridique :** la **CGU passe en v1.9** et le retire de la liste des sous-traitants
(`Annexe 4` / politique de confidentialité à vérifier sur le même point). Un transfert de données vers
les États-Unis disparaît de la déclaration.

> **À surveiller :** aucun prélèvement ne doit apparaître en janvier 2027. Le mail de confirmation Stripe
> fait foi en cas de contestation.
