# Grille tarifaire à tester — SaaS de prospection B2B

> **Statut : hypothèses commerciales, pas une grille publiée.** À valider par des entretiens et
> 3 pilotes payants avant toute mise en ligne. Date : 2026-12-05.
> Cohérente avec `01-modele-couts-marge.md`.

## 1. Principes

1. **Abonnement + crédits** : un revenu récurrent, avec une limite d'usage qui protège la marge.
2. **Pas d'illimité** : les API et le support ont un coût marginal réel.
3. **1 crédit = 1 lead livrable** : un lead avec au moins un canal de contact valide (e-mail ou
   téléphone). Un lead sans contact ne consomme pas de crédit.
4. **Pas de frais d'installation** : l'onboarding doit être self-service.
5. **Prix en XPF**, facturation mensuelle, sans engagement de 12 mois au départ.
6. **Un seul prix par palier**, pas de négociation au cas par cas : sinon la marge et le support
   deviennent incontrôlables.

## 2. Grille proposée

| Offre | Prix / mois | Crédits inclus | Utilisateurs | Espaces clients | Cible |
|---|---:|---:|---:|---:|---|
| **Solo** | **9 900 XPF** | 40 | 1 | 1 | artisan seul, commercial indépendant |
| **Pro** | **24 900 XPF** | 150 | 3 | 1 | TPE, petite équipe commerciale |
| **Agence** | **69 900 XPF** | 600 | 10 | 5 | agence, installateur, consultant multi-clients |
| **Crédit supplémentaire** | **250 XPF** | 1 | — | — | tous |

Prix par lead inclus : **247 XPF** (Solo), **166 XPF** (Pro), **116 XPF** (Agence).

### Options

| Option | Prix | Commentaire |
|---|---:|---|
| Annuel | −20 % | 10 mois payés, 12 mois de service |
| Espace client supplémentaire (Agence) | 9 900 XPF/mois | au-delà de 5 |
| Export API / webhook | inclus Agence | pas de surcoût |
| Marque blanche | incluse Agence | logo et couleurs du client |

## 3. Ce que chaque offre inclut

| Fonction | Solo | Pro | Agence |
|---|---|---|---|
| Recherche de leads par secteur et zone | ✅ | ✅ | ✅ |
| Enrichissement e-mail / téléphone | ✅ | ✅ | ✅ |
| Scoring et priorisation | ✅ | ✅ | ✅ |
| Génération des messages | ✅ | ✅ | ✅ |
| File d'approbation avant envoi | ✅ | ✅ | ✅ |
| Export CSV | ✅ | ✅ | ✅ |
| Tableau de bord | ✅ | ✅ | ✅ |
| Campagnes simultanées | 1 | 5 | illimité |
| Multi-utilisateurs | 1 | 3 | 10 |
| Multi-espaces clients | — | — | 5 |
| Marque blanche | — | — | ✅ |
| API / webhook | — | — | ✅ |
| Support | e-mail 48 h | prioritaire 24 h | dédié |

**Non inclus** (à ne pas promettre) : envoi automatique sans validation, multi-utilisateurs sur
Solo, import comptable, signature électronique, garantie de rendez-vous.

## 4. Vérification de marge

Base : coût variable 600 XPF/100 leads, support 3 000 XPF/h, paiement 4 %, fixe 9 000 XPF/mois
réparti sur 20 clients (450 XPF).

| Offre | Prix | Coût complet | Contribution | Marge |
|---|---:|---:|---:|---:|
| Solo | 9 900 | 2 586 | 7 314 | 73,9 % |
| Pro | 24 900 | 5 346 | 19 554 | 78,5 % |
| Agence | 69 900 | 15 846 | 54 054 | 77,3 % |

Si le support double : 58,7 % / 66,5 % / 64,5 %. La grille reste viable, mais **le support est
le point de vigilance**.

## 5. Pourquoi ces seuils

- **9 900 XPF** : sous la barre psychologique des 10 000, aligné sur une petite prestation
  mensuelle ; couvre le fixe avec 2 clients.
- **24 900 XPF** : le prix d'un outil qui remplace plusieurs heures de prospection ; cible TPE.
- **69 900 XPF** : une agence qui facture 5 clients à 20 000 XPF peut payer 70 000 et garder sa
  marge ; c'est l'offre qui a le meilleur payback CAC.
- **250 XPF le crédit** : au-dessus du plancher de 100 XPF, avec une marge de sécurité.

## 6. Abonnement ou achat de leads ?

La grille est **un abonnement avec crédits**, pas un achat de leads pur. Le client qui veut
« acheter des leads » peut le faire via les crédits supplémentaires, sans changer de modèle.
C'est le compromis qui :
- conserve un MRR ;
- protège la marge ;
- évite les litiges d'un paiement au lead ;
- reste automatisable.

Un pack « 100 leads sans abonnement » peut être testé plus tard comme produit d'appel, mais pas
comme offre principale.

## 7. Objections et réponses

| Objection | Réponse |
|---|---|
| « C'est cher » | Rapporté au coût d'un lead (116-247 XPF) et au temps passé ; annulable chaque mois. |
| « Je préfère payer au lead » | Les crédits fonctionnent ainsi : vous ne payez que les leads livrés, dans un cadre prévisible. |
| « Je ne suis pas sûr de la qualité » | Pilote de 30 jours, crédits limités, remplacement des leads sans contact valide. |
| « Je n'ai pas le temps de l'utiliser » | Onboarding en 15 minutes, campagnes modèles, approbation en un clic. |
| « Je peux le faire moi-même » | Oui, avec 5 à 10 heures par semaine ; l'outil fait le tri, l'enrichissement et la rédaction. |
| « Mes clients sont sur WhatsApp » | L'export et les messages sont prêts à copier dans WhatsApp ; l'e-mail reste le canal de premier contact. |

## 8. Protocole de test (avant publication)

1. **10 entretiens** (guide `02-guide-entretiens.md`) : 7 artisans, 3 agences.
2. **3 offres testées** en fin d'entretien : 9 900 / 24 900 / 69 900, dans cet ordre.
3. **3 pilotes payants** à −50 % pendant 2 mois, avec 30 à 50 crédits.
4. **Mesures** : taux d'acceptation du prix, taux de leads avec contact, taux de réponse,
   temps de support, coût API réel, NPS.
5. **Critères de succès** :
   - 3 pilotes signés ;
   - au moins 2 renouvellent au prix plein ;
   - marge de contribution ≥ 60 % ;
   - support ≤ 2 h par client et par mois.
6. **Sinon** : ajuster le prix, le nombre de crédits ou le vertical avant de publier.

## 9. Ce qu'il ne faut pas faire

- Publier cette grille telle quelle : ce sont des hypothèses.
- Vendre un plan illimité pour « amorcer » : la marge ne se rattrape pas.
- Promettre des rendez-vous garantis : ce n'est pas le produit.
- Casser le prix pour un pilote sans limite de durée : cela fixe une ancre durable.
- Facturer un lead sans contact valide : cela détruit la confiance.

## 10. Décision attendue après les entretiens

| Résultat | Décision |
|---|---|
| 3 pilotes à 9 900–24 900 | Garder la grille, lancer l'interface |
| Les artisans veulent moins cher | Réduire les crédits (20) plutôt que le prix |
| Les agences paient 50 000+ | Prioriser l'offre Agence, ajuster le prix |
| Personne ne paie | Pivoter vers une offre de service ou un autre vertical |
