# Page Facebook et compte Instagram FenuaFact — procédure

> Rédigé le 29 novembre 2026, à partir de l'expérience WaveFi
> (`wavefi/ops/facebook-instagram-etat.md`). À mettre à jour à chaque étape.

## État au 30 novembre 2026

| Élément | Valeur |
| --- | --- |
| Page Facebook | **créée** — `FenuaFact` |
| **Page ID** | **`61596824202572`** |
| Adresse | **`facebook.com/fenuafact`** — nom de profil réservé le 30/11 |
| Nom de profil (username) | ✅ **`fenuafact`** — réservé le 30 novembre 2026 |
| Catégorie | Entreprise de logiciels |
| Bouton d'action | **Nous contacter** → lien URL `https://fenuafact.com/wa` |
| Couverture / profil | visuels FenuaFact |
| Premier post | publié, lien en **premier commentaire épinglé** |
| Compte Instagram | ✅ **`instagram.com/fenuafact`** — créé le 30/11 |
| Type Instagram | Professionnel · Entreprise · catégorie « Entreprise de logiciels » |
| Lien en bio | ✅ `https://fenuafact.com/wa` — titre « Essayer FenuaFact » |
| Lien avec la Page | ✅ fait avant la configuration du profil |
| Premier post Instagram | ✅ publié (même visuel que Facebook) |

**Le lien `/wa` fonctionne** (vérifié le 30/11) : il redirige vers
`api.whatsapp.com/send/?phone=68987045105&text=Bonjour%2C+je+voudrais+un+devis`.
La page WhatsApp s'affiche avec le profil FenuaFact et le message pré-rempli.

> Le bouton « Visiter le site Web » n'existe pas dans l'interface actuelle de
> Facebook. On a donc utilisé « Nous contacter » → option **lien URL** (et non
> formulaire), ce qui donne un clic direct vers WhatsApp.

## Ce qu'il reste

1. Épingler le commentaire contenant le lien — *si ce n'est pas déjà fait*
2. Publier les prochains contenus (voir plus bas)

**Les deux réseaux sont en ligne au 30 novembre 2026.**
`facebook.com/fenuafact` · `instagram.com/fenuafact`

> Le nom de profil `fenuafact` a été réservé le 30/11. Attention : Facebook limite
> le nombre de changements de nom de profil — ne plus y toucher sans raison.

## Ce qu'on crée

| Élément | Valeur prévue |
| --- | --- |
| Page Facebook | **FenuaFact** — catégorie *Entreprise de logiciels* |
| Nom d'utilisateur de la Page | **`fenuafact`** *(à vérifier : disponibilité)* |
| Compte Instagram | **`fenuafact`** ou `fenuafact.pf` — profil **professionnel**, catégorie *Entreprise informatique* |
| Rattachement | Instagram relié à la Page, via un portefeuille business |
| Bouton d'action de la Page | **« Envoyer un message WhatsApp »** → `+689 87 04 51 05` |

## La décision qui change tout : pas de bot Messenger

WaveFi a construit un menu Messenger complet (l'assistante « Maeva ») : webhook,
abonnement aux événements, base de messages, page `/messages`. C'est plusieurs
jours de travail.

**FenuaFact n'en a pas besoin.** Son canal naturel est déjà WhatsApp, avec un bot
qui produit des devis. Ajouter un second bot sur Messenger créerait :

- deux endroits à maintenir pour la même conversation ;
- une confusion chez l'artisan (il écrit où ?) ;
- une revue d'application Meta supplémentaire, bloquée tant que la SASU n'est pas
  immatriculée.

**À la place :** le bouton d'action de la Page pointe directement vers WhatsApp.
Facebook propose ce type de bouton nativement. Zéro code, zéro webhook, zéro revue.

L'automatisation Messenger pourra être ajoutée plus tard, si l'usage le justifie.

## Les cinq pièges de WaveFi — à ne pas répéter

| # | Piège | Ce qu'on fait |
| --- | --- | --- |
| 1 | Prendre le nom d'utilisateur sur son **profil personnel** | Un pseudo est **unique sur tout Facebook**. On réserve `fenuafact` directement sur la Page. Si pris : `fenuafact.pf` |
| 2 | Lier un **compte Instagram personnel** | Il serait converti en professionnel et **deviendrait public**. On crée un compte dédié dès le départ |
| 3 | Cliquer sur « **Ajouter** » sur une permission Meta | Lance une **revue d'application** → vérification d'entreprise → bloquée sans SASU immatriculée |
| 4 | Déclarer l'URL du webhook et croire que c'est fini | Il faut **abonner la Page aux événements**. L'URL reçoit, l'abonnement délivre. *(Sans objet ici, puisqu'on ne branche pas de webhook)* |
| 5 | Mettre les liens dans le **corps** de la publication | Réduit la portée. Le lien va en **premier commentaire épinglé** |

## Les visuels — prêts

| Fichier | Dimensions | Usage |
| --- | --- | --- |
| `fenuafact-profil-400.png` | 400 × 400 | photo de profil Facebook |
| `fenuafact-profil-320.png` | 320 × 320 | photo de profil Instagram |
| `fenuafact-couverture-1640x856.png` | 1640 × 856 | couverture Facebook |
| `fenuafact-post-1080.png` | 1080 × 1080 | premier post (Facebook et Instagram) |

Palette : bleu nuit `#1F3A5F`, or `#C9A227`, ivoire `#FAF8F3`.
Fabriqués à partir du logo officiel (`public/icon-512.png` du site).

## Le premier post — texte proposé

```
Ton devis est prêt avant que tu sortes du chantier.

Tu dictes le client et les travaux sur WhatsApp.
FenuaFact met en forme, applique tes prix, calcule la TVA polynésienne
et te renvoie un PDF prêt à envoyer.

Pas d'ordinateur. Pas de logiciel à installer. Juste un message vocal.

Essaie : +689 87 04 51 05
```

**Le lien `fenuafact.com` va en premier commentaire épinglé**, jamais dans le corps.

## Étapes, dans l'ordre

### 1. Réserver le nom — 2 minutes
- Créer la Page Facebook « FenuaFact » avec le profil **personnel de Norbert**
  (c'est normal : une Page est toujours rattachée à un compte personnel)
- **Ne pas** prendre `fenuafact` comme pseudo personnel : le réserver pour la Page
- Si `fenuafact` est déjà pris : `fenuafact.pf`

### 2. Remplir la fiche
- Catégorie : *Entreprise de logiciels*
- Site : `https://fenuafact.com`
- Téléphone : `+689 87 04 51 05`
- Adresse : 38 rue du Maréchal Foch, 98714 Papeete
- Photo de profil : `fenuafact-profil-400.png`
- Couverture : `fenuafact-couverture-1640x856.png`
- Bouton d'action : **Envoyer un message WhatsApp**

### 3. Créer le compte Instagram dédié
- Nouveau compte, **pas** de rattachement à un compte personnel existant
- Passer en **professionnel → Entreprise**, catégorie *Entreprise informatique*
- Photo de profil : `fenuafact-profil-320.png`
- Le relier à la Page via le portefeuille business

### 4. Première publication
- Visuel : `fenuafact-post-1080.png`
- Texte : celui ci-dessus
- **Lien en premier commentaire épinglé**
- Publier sur Facebook **et** Instagram

### 5. Après
- Mettre à jour ce document avec les identifiants réels (Page ID, pseudos, URLs)
- Vérifier `m.me/...` ou le bouton WhatsApp depuis un autre appareil

## Ce qui reste spécifique à FenuaFact

| Sujet | Décision |
| --- | --- |
| Bot Messenger | **Non** — le bouton pointe vers WhatsApp |
| Visuels WaveFi | **Jamais réutilisés** — deux marques, deux identités |
| Ton | Artisans, pas commerces : « ton chantier », pas « votre établissement » |
| Revue d'application Meta | Inutile tant qu'on n'ajoute pas de permission |

## Rappel

Un nom d'utilisateur se réserve **une fois**. S'il est pris sur un profil personnel,
il est perdu pour la Page — c'est l'erreur commise sur WaveFi, où `wavefi` a dû être
pris sur la Page et le profil personnel laissé sans pseudo.
