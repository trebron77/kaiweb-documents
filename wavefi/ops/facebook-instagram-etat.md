# Page Facebook et compte Instagram WaveFi — état au 28 novembre 2026

> Document de référence. À mettre à jour à chaque étape franchie.

## 1. La Page Facebook

| Élément | Valeur |
|---|---|
| Nom | **WaveFi** |
| Nom d'utilisateur | **`wavefi`** *(pris le 28/11 — l'objectif à terme est `wavefi.pf`)* |
| Adresse | `facebook.com/wavefi` |
| **Page ID** | **`61597048710249`** *(profil)* · **`1520313764492506`** *(ID Page côté API — c'est celui que le webhook renvoie)* |
| Lien Messenger direct | **`https://m.me/wavefi`** *(ou `m.me/61597048710249`)* |
| Bouton d'action | **« Envoyer un message »** → ouvre Messenger |
| Site web (fiche) | `https://wavefi.tech` |
| Téléphone | `+689 87 07 70 19` |
| Adresse publique | 38 rue du Maréchal Foch, 98714 Papeete |
| Créée le | 28 novembre 2026 |

**Première publication** : le texte « Votre WiFi ne fait que connecter vos clients… », avec le visuel
`wavefi-post-1080.png`. Le lien `wavefi.tech` et le lien `m.me/wavefi` sont en **premier commentaire
épinglé** — jamais dans le corps du post, pour ne pas réduire la portée.

## 2. Le compte Instagram

| Élément | Valeur |
|---|---|
| Nom affiché | **WaveFi** |
| Nom de profil | **`wavefi.tech`** |
| Adresse | `instagram.com/wavefi.tech` |
| Type | **Professionnel → Entreprise** |
| Catégorie | **Entreprise informatique** |
| Lié à la Page | **oui**, via le portefeuille business WaveFi |
| Accès aux messages depuis la messagerie de la Page | **activé** |

## 3. L'application Meta

| Élément | Valeur |
|---|---|
| Application | **Wavefi** — `1799972834584063` |
| Portefeuille business | `1817199402744833` |
| Cas d'utilisation | WhatsApp *(déjà en production)* · **Messenger** · **Instagram** *(ajoutés le 28/11 à 14h20)* |

### Permissions au 28/11

| Permission | Statut | Usage |
|---|---|---|
| `pages_messaging` | ✅ **accès de test accordé** | recevoir et envoyer sur Messenger |
| `pages_manage_metadata` | ✅ accordée | abonner le webhook de la Page |
| `pages_show_list` | ✅ accordée | lister les Pages |
| `business_management` | ✅ en test | |
| `instagram_manage_messages` | ⏳ **non ajoutée** | messages Instagram — à ajouter après le test Messenger |

**Important :** ne pas cliquer sur « Ajouter » sur les autres permissions. Chaque ajout lance une
**revue d'application**, donc la vérification d'entreprise — bloquée tant que la société n'est pas
immatriculée.

**Le test est possible sans revue.** Meta l'écrit noir sur blanc dans la configuration Messenger :
*« vous pourrez envoyer des messages à toute personne ayant un rôle d'admin, de développeur ou de
testeur sur votre application »*. Le test se fait donc avec Norbert comme destinataire.

## 4. Visuels créés

| Fichier | Usage | Emplacement |
|---|---|---|
| `wavefi-profil-400.png` | photo de profil Facebook | `05_Marketing_et_Communication/4_Banniere_et_Logo/` |
| `wavefi-profil-320.png` | photo de profil Instagram | idem |
| `wavefi-couverture-1640x856.png` | couverture Facebook | idem |
| `wavefi-post-1080.png` | premier post FB et Instagram | idem |

Tous fabriqués à partir de `wavefi.logo.jpg` : icône extraite et colorée en blanc, dégradé
`#005A8C → #00B4D8`, fond sombre comme le site.

## 5. Ce qui reste à faire

| Étape | État |
|---|---|
| Secret `MESSENGER_VERIFY_TOKEN` | ✅ créé — **lettres et chiffres uniquement** |
| Route `/api/public/messenger/webhook` (GET + POST) | ✅ `https://app.wavefi.tech/api/public/messenger/webhook` |
| URL de rappel déclarée dans Meta | ✅ vérifiée le 28/11 |
| Page associée à l'application | ✅ WaveFi `1520313764492506` |
| **Abonnement de la Page aux événements** | ✅ `messages`, `messaging_postbacks`, `message_reactions`, `message_deliveries`, `message_reads`, `message_edits` |
| **Test de réception** | ✅ **réussi le 28/11 à 16h59** — message « Bonjour », expéditeur `28482186448122719` (PSID), stocké dans `messenger_webhook_events` |
| Jeton de Page | ✅ généré, stocké dans `MESSENGER_PAGE_TOKEN` |
| Route d'envoi `POST /api/messenger/reply` | ✅ protégée par session (401 sans) |
| **Envoi d'une réponse** | ✅ **validé le 28/11 à 17h21** — message reçu sur Messenger, au nom de la Page |
| Accusés de réception | ✅ `delivered` et `read` suivent le message sortant : **envoyé → livré → lu** |
| Page `/messages` | ✅ `https://app.wavefi.tech/messages` |
| **Maeva — l'assistante WaveFi** (menu guidé, 3 boutons) | ✅ **validé le 28/11 à 22h10** — boutons « Voir les tarifs », « Demander une démo », « Parler à quelqu'un » |
| Compréhension du **texte tapé** | ✅ « prix », « je veux parler à quelqu'un » → bonnes réponses |
| Retour du menu | ✅ après 24 h, ou sur « menu », « bonjour », « aide » |
| **Notification e-mail** sur demande humaine | ✅ reçue sur `contact@wavefi.tech` |

### Le test de bout en bout, 28 novembre 2026 — depuis Nouméa

Une utilisatrice **qui n'avait jamais écrit à la Page**, en Nouvelle-Calédonie, a fait le parcours complet :

| Étape | Résultat |
|---|---|
| « Bonjour » | menu reçu avec **trois boutons réels** |
| Clic « Demander une démo » | message de démo + lien |
| Clic « Parler à quelqu'un » | message de mise en relation |
| **E-mail de notification** | ✅ reçu par Norbert |
| Message vocal | affiché **[message vocal]** après correctif |

**Défaut restant à corriger :** dans le message de démo, l'URL est coupée en deux par un retour à
la ligne (`https://` / `wavefi.tech#contact`). Un lien cassé annule le bénéfice du bouton — à corriger
pour que chaque URL reste sur une seule ligne.
| Ajouter `instagram_manage_messages` | après l'envoi |
| **Ouverture aux clients** | après l'immatriculation + revue d'application |

### La leçon, écrite une fois pour toutes

**Déclarer l'URL du webhook ne suffit pas.** Il faut ensuite **abonner la Page aux événements**.
L'URL reçoit ; l'abonnement délivre. C'est la panne qui a coûté huit heures sur WhatsApp le 27/11 —
et une heure sur Messenger le 28/11, parce qu'on l'a vérifiée avant de tester.

### Identifiants utiles

| Élément | Valeur |
|---|---|
| **PSID de Norbert** (identifiant d'expéditeur, propre à la Page) | `28482186448122719` |
| **Destinataire** (la Page, côté API) | `1520313764492506` |

Un PSID n'est **pas** un identifiant Facebook : c'est un identifiant scopé à la Page. Le même
utilisateur a un PSID différent sur une autre Page — à ne jamais confondre avec un numéro de téléphone.

## 6. Les pièges rencontrés

| Piège | La vérité |
|---|---|
| « Le post n'a pas de bouton Envoyer un message » | normal : Meta n'en met pas sur les publications organiques. Le bouton vit dans l'en-tête de la Page et via `m.me` |
| « Il faut créer un compte Messenger » | **faux** : Messenger est inclus dans la Page |
| Nom d'utilisateur pris sur le profil **personnel** | un nom d'utilisateur est **unique sur tout Facebook** — le prendre pour soi prive la Page |
| Lier un compte Instagram personnel | il serait converti en professionnel et **deviendrait public** : toujours créer un compte dédié |
| Clic sur « Ajouter » sur une permission | déclenche une revue d'application → mur de vérification d'entreprise |

## 7. La page Messages de l'application

| Élément | Détail |
|---|---|
| URL | `https://app.wavefi.tech/messages` |
| Route d'envoi | `POST /api/messenger/reply` — **401 sans session** |
| Table sortante | `messenger_messages` : `psid`, `texte`, `fb_message_id`, `statut`, `erreur` |
| Filtrage | seuls les vrais textes font une bulle. `delivery`, `read`, `reaction` et `edit` mettent à jour un statut ou s'affichent en mention |
| Accusés | `envoye` → `livre` → `lu` |

**Leçon du 28/11 :** les champs d'abonnement `message_deliveries` et `message_reads` produisent des
événements **sans texte**. Il faut les filtrer à l'affichage, sinon la conversation se remplit de
« Message sans texte ». Ils n'en restent pas moins utiles : ce sont eux qui donnent le statut de lecture.

## 8. Maeva — l'assistante du menu Messenger

> Décision du 28 novembre 2026 : le mot « concierge » est abandonné au profit d'un **prénom**.
> « Assistant » était trop impersonnel ; un prénom polynésien ancre le produit dans le territoire
> et rend le service mémorable. **Maeva** signifie « bienvenue » en tahitien.

**Message d'accueil exact :**

```text
Iaorana 👋 Moi c'est Maeva, l'assistante de WaveFi.
Je réponds automatiquement. Que puis-je faire pour vous ?
```

La mention « Je réponds automatiquement » n'est pas décorative : Meta impose d'annoncer une
automatisation, et un prénom seul pourrait laisser croire à une personne réelle.

**À vérifier de son côté :** qu'aucun acteur local n'utilise déjà « Maeva » pour un service numérique.

---

## 9. Borne UniFi U6-LR — installation du 29/11/2026

| Étape | Résultat |
|---|---|
| Alimentation par l'injecteur PoE | ✅ LED fixe |
| Contrôleur `https://31.220.21.53:8443` | ✅ joignable (port 8443 et 8080 ouverts) |
| Adoption | ✅ le 29/11 à 11h50, après un `set-inform` envoyé **deux fois** en SSH |
| Firmware | 6.5.64 |
| **Pays du contrôleur** | ✅ **French Polynesia** — indispensable, sinon canaux radio illégaux |
| SSID créé | `WaveFi-Test` |

### Le piège qui a coûté deux heures : McAfee VPN bloque le partage de connexion

Pour donner internet à la borne depuis un PC, on partage la connexion Wi-Fi vers l'adaptateur USB-Ethernet
(ICS de Windows). **Tant que McAfee VPN est actif**, l'adaptateur Ethernet n'apparaît **jamais** dans la
liste « Connexion réseau domestique » — et Windows affiche pourtant un état incohérent (« partage activé
sur Ethernet 2 » alors que la case est décochée).

**Solution :** désactiver McAfee VPN (`ncpa.cpl` → clic droit → Désactiver). L'adaptateur réapparaît et
le partage s'applique immédiatement (Ethernet 2 passe à `192.168.137.1`).

### Le montage de test, quand on n'a pas de routeur

```
Téléphone (point d'accès Wi-Fi)
   → PC portable (Wi-Fi)  — partage ICS
   → adaptateur USB→RJ45
   → injecteur PoE (port LAN)
   → injecteur PoE (port POE) → borne
```

**Limite :** le téléphone ne peut pas être à la fois la source d'internet et le client du WiFi. Pour tester
le portail, il faut un second appareil, ou un adaptateur USB-C→Ethernet sur le téléphone.

---

## 10. Portail captif — chaîne validée le 29/11/2026 à 16h20

| Étape | Résultat |
|---|---|
| Connexion au SSID `WaveFi-Test` | ✅ |
| Redirection automatique vers le portail | ✅ |
| Portail en français (« Ia ora na, Bienvenue ») | ✅ |
| Clic « Se connecter » → accès internet | ✅ |

**Configuration du portail (UniFi Network 10.0.162) :** `Settings → WiFi → WaveFi-Test → WiFi Optimization = Hotspot`, puis le portail se règle dans **`Clients → Hotspot`** (la version 10 l'a déplacé là ; la recherche des Paramètres ne le trouve pas).

### Trois pièges rencontrés

| Piège | Ce qu'il faut retenir |
|---|---|
| **Champ « External Portal Server »** | n'accepte qu'une **adresse IPv4**, même avec la case *Domain* cochée. Un nom de domaine est refusé. Défaut de la version 10.0.162 |
| **Case « Domain » + redirection HTTPS** | fait présenter à la borne un certificat qu'elle n'a pas → **erreur de certificat**, et UniFi laisse passer sans portail. À laisser **décochée** tant que le portail n'est pas hébergé sur une IP à nous |
| **Autorisation mémorisée** | un appareil autorisé ne revoit pas le portail pendant 6 h. Pour refaire un test : `Clients → [appareil] → Remove` |

### Ce qui manque pour en faire un produit

Le portail actuel est **click-through** : il ne collecte **rien**. Aucun e-mail, aucun consentement — donc aucune campagne possible derrière. Le vrai portail WaveFi doit :
1. s'afficher aux couleurs de l'établissement ;
2. demander l'e-mail et le téléphone ;
3. recueillir le consentement **par canal** ;
4. puis seulement laisser passer l'invité.

**Deux chemins pour l'héberger :**
- **sur le VPS** (une IP à nous → le champ IPv4 d'UniFi l'accepterait) ;
- **sur l'application** (`app.wavefi.tech`, avec un certificat valide) → mais il faut alors résoudre le blocage du champ IPv4.
