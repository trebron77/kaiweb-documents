# FenuaFact — session suivante

> **À lire en premier quand tu ouvres une session FenuaFact.**
> Dernière mise à jour : 2026-12-05.

## Ce qui a été fait le 5 décembre

| Élément | Emplacement |
|---|---|
| Brief de marque (personas, ton, palette, offres) | [`../brand.md`](../brand.md) |
| Carrousel « Ton devis avant de quitter le chantier » | [`2026-12-05-devis-whatsapp/`](../marketing/carrousels/2026-12-05-devis-whatsapp/) |
| Légende, hooks, notes de publication | `post.md` dans le même dossier |
| Thème visuel FenuaFact | `/root/workspace/tools/carousels/theme.ts` (`--theme fenuafact`) |

Commit du dépôt : `600c1b3` (poussé sur `kaiweb-documents`).

## Décision de persona (à valider)

- **Primaire** : artisan du bâtiment, seul ou 2-5 salariés (plombier, électricien, menuisier,
  maçon, peintre). Décide seul, sur chantier, WhatsApp au quotidien.
- **Secondaires** : espaces verts / paysagistes (contrats récurrents, facturation mensuelle) et
  mécanique auto (pièces + main-d'œuvre, client qui attend).
- **Plus tard** : TPE/PME — le v0.1 est **mono-utilisateur** ; ne pas promettre multi-utilisateurs,
  rôles ou import comptable.
- **« Patenté » est un statut**, pas un persona : il sert au ciblage, pas au message.

## À faire maintenant

1. **Relire le brief** et valider : ton (tutoiement), palette bleu nuit/or, personas, offres.
   Les prix (`Essentiel 7 950 XPF`, `Pro 12 900 XPF`) datent du 2026-11-17 : à revérifier.
2. **Relire le carrousel et sa légende** (`01.png` → `05.png`, `post.md`).
3. **Publier** mardi ou jeudi à 18h00 (Tahiti) :
   - Facebook : lien `https://fenuafact.com/wa` en **premier commentaire épinglé** ;
   - Instagram : lien en bio (`fenuafact.com/wa`, titre « Essayer FenuaFact »).
4. **Consigner** le lien publié et les réactions dans `marketing/`.

## Ensuite

- Décliner le même angle pour les **espaces verts** (facturation récurrente) et la
  **mécanique auto** (chiffrage rapide), avec un vocabulaire adapté — pas un message générique.
- Tester deux angles sur le BTP : *le devis du soir* et *la conformité (TVA, numérotation)*.
- Ne pas promettre ce que le v0.1 ne fait pas : multi-utilisateurs, signature, paiement en ligne,
  import comptable, relances automatiques.

## Commandes utiles

```bash
cd /root/workspace/tools/carousels
export PATH=/root/.nvm/versions/node/v22.23.4/bin:$PATH

npx tsx generate.ts <deck.md> --out <dossier> --ratio 1:1 \
  --theme fenuafact --brand FenuaFact --handle @fenuafact
```

## Pièges

- **Deux marques, deux voix** : FenuaFact tutoie un artisan ; WaveFi vouvoie un gérant.
- Aucun chiffre inventé, aucune promesse de résultat.
- Pas d'image IA : visuels typographiques.
- Le numéro public est `+689 87 04 51 05` ; le lien d'essai est `fenuafact.com/wa`.
