# Modèle de coûts et de marge — SaaS de prospection B2B

> **Statut : hypothèses à valider.** Aucun chiffre de ce document n'est un engagement commercial.
> Prix des fournisseurs relevés le 2026-12-05 ; parité fixe 1 € = 119,33 XPF.
> Auteur : Hotumana. Dossier : `03_Commercial_et_Prospection/etude-saas-prospection/`.

## En résumé

1. **Le coût variable des API est faible** : environ 2,50 $ (300 XPF) pour 100 leads, avec une
   marge de sécurité retenue à **600 XPF**.
2. **Le vrai coût, c'est le temps humain** : 0,5 à 5 heures par campagne selon le niveau de
   self-service. C'est lui qui fixe la marge, pas Apify.
3. **Le prix doit se construire sur le coût complet** (API + support + paiement + infra), pas sur
   le seul coût API.
4. Avec 20 clients et une gamme 9 900 / 24 900 / 69 900 XPF, la marge de contribution va de
   **74 % à 79 %** dans le scénario de base, et reste **59 % à 67 %** si le support double.
5. **Le seuil de rentabilité de l'infrastructure est atteint avec 1 à 2 clients Solo.** Le vrai
   enjeu est le coût d'acquisition, absent de ce modèle.

---

## 1. Définitions

| Terme | Sens ici |
|---|---|
| **Coût variable** | API par campagne : Apify, Hunter, TypeSafe, DeepSeek, Brevo. |
| **Coût fixe** | VPS, Supabase, Brevo (abonnement), domaine, supervision. |
| **Coût complet** | Variable + support humain + frais de paiement + quote-part de fixed. |
| **Marge brute** | Prix − coût variable. |
| **Marge de contribution** | Prix − coût complet (hors acquisition). |
| **CAC** | Coût d'acquisition d'un client (vente, marketing, temps de prospection). |
| **Crédit** | 1 lead livré avec au moins un canal de contact valide (e-mail ou téléphone). |

## 2. Prix unitaires des fournisseurs

| Service | Prix relevé | Usage dans le pipeline | Source |
|---|---|---|---|
| **Apify — Google Maps Scraper** | à partir de **1,50 $ / 1 000 lieux** | 100 lieux par campagne | [apify.com/compass/crawler-google-places](https://apify.com/compass/crawler-google-places.md) |
| **Apify — plan** | Starter 19 $/mois (19 $ d'usage inclus) | compte, proxies, stockage | [apify.com/pricing](https://apify.com/pricing.md) |
| **Hunter.io** | **49 $/mois pour 2 000 crédits** (0,0245 $/crédit) | recherche d'e-mails par domaine | [help.hunter.io](https://help.hunter.io/en/articles/6001212-hunter-all-in-one-outreach-plans) |
| **TypeSafe — Jev** | **0,042 $ / million de tokens d'entrée**, sortie gratuite | scoring des leads | [jev.pro](https://jev.pro/access/is-jev-free/) |
| **DeepSeek — `deepseek-flash`** | **0,30 $/M entrée · 1,20 $/M sortie** | rédaction des 3 e-mails par lead | [benchlm.ai](https://benchlm.ai/deepseek/api-pricing) |
| **Brevo** | Starter **25 $/mois pour 20 000 e-mails** ; gratuit 300/jour | envoi des e-mails | [saascompared.com](https://saascompared.com/blog/brevo-pricing-2026-explained) |

> Les prix changent. À revérifier avant chaque devis et à surveiller dans le dashboard.

## 3. Consommation pour 100 leads

Hypothèses de rendement du pipeline, à remplacer par les mesures réelles :

| Étape | Bas | Base | Haut |
|---|---|---|---|
| Lieux scrapés | 100 | 100 | 100 |
| Leads conservés après nettoyage | 80 | 85 | 90 |
| Sites web exploitables | 60 | 70 | 80 |
| Crédits Hunter utilisés | 40 | 60 | 80 |
| Leads scorés | 80 | 85 | 90 |
| Messages générés (1 lot de 3 e-mails/lead) | 80 | 85 | 90 |
| E-mails trouvés | 35 | 45 | 55 |
| E-mails envoyés | 35 | 45 | 55 |
| Pages Facebook enrichies | 10 | 20 | 30 |

## 4. Coût variable pour 100 leads

| Poste | Calcul | Bas | Base | Haut |
|---|---|---|---|---|
| Apify Google Maps | 100 × 1,50 $/1 000 | 0,15 $ | 0,15 $ | 0,15 $ |
| Apify Facebook | 10–30 pages × 2,30 $/1 000 | 0,02 $ | 0,05 $ | 0,07 $ |
| Hunter | 40–80 crédits × 0,0245 $ | 0,98 $ | 1,47 $ | 1,96 $ |
| TypeSafe | ~85 k tokens × 0,042 $/M | 0,004 $ | 0,004 $ | 0,004 $ |
| DeepSeek | 85 lots × ~3 500 tokens | 0,15 $ | 0,20 $ | 0,25 $ |
| Brevo | 35–55 e-mails / 20 000 × 25 $ | 0,04 $ | 0,06 $ | 0,07 $ |
| **Sous-total API** | | **~1,34 $** | **~1,93 $** | **~2,50 $** |
| **Coût retenu avec marge de sécurité** | ×2 environ | **300 XPF** | **600 XPF** | **1 200 XPF** |

La marge de sécurité couvre les retries, les add-ons, les variations de prix et les leads
re-traités. **Le coût variable n'est donc pas le point critique** : 6 XPF par lead en base.

## 5. Coût complet et scénarios

Hypothèses :

- **Coût fixe** : 9 000 XPF/mois (VPS, Supabase, Brevo, domaine, supervision).
- **Clients** : 20 (pour répartir le fixe : 450 XPF/client).
- **Support** : 3 000 XPF/heure (coût chargé, hypothèse).
- **Frais de paiement** : 4 % du prix (hypothèse Dodo/carte).
- **Coût variable** : 600 XPF par 100 leads (base).

| Offre | Prix/mois | Crédits | Coût variable | Support | Paiement | Fixe | **Contribution** | **Marge** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Solo | 9 900 | 40 | 240 | 1 500 (0,5 h) | 396 | 450 | **7 314** | **73,9 %** |
| Pro | 24 900 | 150 | 900 | 3 000 (1 h) | 996 | 450 | **19 554** | **78,5 %** |
| Agence | 69 900 | 600 | 3 600 | 9 000 (3 h) | 2 796 | 450 | **54 054** | **77,3 %** |

Prix par lead : Solo **247 XPF**, Pro **166 XPF**, Agence **116 XPF**.

### Sensibilité au support

Si le support double (1 h / 2 h / 5 h) :

| Offre | Contribution | Marge |
|---|---:|---:|
| Solo | 5 814 | 58,7 % |
| Pro | 16 554 | 66,5 % |
| Agence | 45 054 | 64,5 % |

**Conclusion :** la marge reste correcte, mais elle dépend directement du temps de support. Le
self-service et la documentation valent plus que la négociation des prix API.

### Sensibilité au coût variable

| Offre | Variable bas (300) | Variable haut (1 200) |
|---|---:|---:|
| Solo | 7 434 (75,1 %) | 7 074 (71,5 %) |
| Pro | 20 004 (80,3 %) | 18 654 (74,9 %) |
| Agence | 55 854 (79,9 %) | 50 454 (72,2 %) |

Le coût variable ne fait varier la marge que de quelques points. **Le support et le CAC sont les
vrais leviers.**

## 6. Seuil de rentabilité et CAC

- Coût fixe mensuel : 9 000 XPF.
- Contribution Solo : 7 314 XPF → **1,2 client** couvre le fixe.
- Contribution Pro : 19 554 XPF → **0,5 client**.
- Contribution Agence : 54 054 XPF → **0,2 client**.

Mais le CAC n'est pas inclus. Exemple avec un CAC de 40 000 XPF :

| Offre | Contribution | Payback CAC |
|---|---:|---:|
| Solo | 7 314 | ~5,5 mois |
| Pro | 19 554 | ~2,0 mois |
| Agence | 54 054 | ~0,7 mois |

**Conséquence :** l'offre Agence est beaucoup plus rentable à acquérir. C'est un argument fort
pour le canal agences/installateurs.

## 7. Ce qu'il faut mesurer pendant le pilote

1. **Dépense API réelle** par campagne (relevé Apify, Hunter, DeepSeek, Brevo).
2. **Nombre de crédits consommés** pour un lead livrable.
3. **Temps humain** : setup, contrôle qualité, support, litiges.
4. **Taux d'e-mails trouvés** et **taux de leads avec contact valide**.
5. **Taux de réponse** et **taux de rendez-vous** (qualité perçue).
6. **CAC** par canal (direct, agence, recommandation).
7. **Churn** et **usage des crédits** (sous-utilisation = risque de résiliation).

## 8. Limites

- Prix fournisseurs susceptibles d'évoluer ; parité XPF fixe.
- Le coût du support est une hypothèse, pas une mesure.
- Le modèle ne inclut ni TVA, ni fiscalité, ni coût de développement.
- Les rendements (e-mails trouvés, leads valides) doivent être mesurés sur de vraies campagnes.
- Le CAC est absent : il doit être ajouté avant de conclure à la rentabilité nette.

## 9. Décision que ce modèle prépare

- **Ne pas vendre d'illimité** : le support et les crédits doivent être bornés.
- **Prix plancher** : un crédit ne devrait pas descendre sous **100 XPF** (marge < 60 %).
- **Cible** : offre Agence pour la marge et le CAC, offre Solo pour la preuve.
- **Priorité** : réduire le temps de support par client, pas le prix d'Apify.
