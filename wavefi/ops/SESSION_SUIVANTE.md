# WaveFi — session suivante

> **À lire en premier quand tu ouvres une session WaveFi.**
> Dernière mise à jour : 2026-12-05.

## Ce qui a été fait le 5 décembre

| Élément | Emplacement |
|---|---|
| Brief de marque (ton, palette, interdits, contacts) | [`../brand.md`](../brand.md) |
| Carrousel « Votre WiFi connecte. Il ne vous dit rien. » | [`2026-12-05-wifi-qui-raconte/`](../05_Marketing_et_Communication/2_Reseaux_Sociaux/carrousels/2026-12-05-wifi-qui-raconte/) |
| Légende, hooks, notes de publication | `post.md` dans le même dossier |
| Skill de rédaction sociale | `.dsh/skills/social-content` (chargé dans DSH) |
| Générateur de carrousels | `/root/workspace/tools/carousels/` |

Commit du dépôt : `600c1b3` (poussé sur `kaiweb-documents`).

## À faire maintenant

1. **Valider le brief de marque** : ton, palette, interdits, et surtout le **téléphone**.
   Le README projet indique `+689 87 70 01 79`, le brief reprend `+689 87 07 70 19`
   (page Facebook + e-mails de prospection). Trancher avant publication.
2. **Relire le carrousel et sa légende** (`01.png` → `05.png`, `post.md`). Corriger si besoin.
3. **Trancher la cible prioritaire** : hôtels/pensions (fidélisation, saisonnalité) ou
   restaurants/bars (fréquence, promos). Le visuel et l'argumentaire en dépendent.
4. **Publier** mardi ou jeudi à 18h00 (Tahiti) :
   - Facebook : lien `https://wavefi.tech` en **premier commentaire épinglé** ;
   - Instagram : lien en bio, pas dans la légende.
5. **Consigner** le lien publié et les premières réactions dans
   `05_Marketing_et_Communication/2_Reseaux_Sociaux/`.

## Ensuite

- Produire les **trois autres angles** du brief du 1er décembre :
  « la page de connexion comme première image », « haute/basse saison », « trois lieux,
  un tableau de bord ».
- Utiliser le skill `social-content` : il lit `brand.md`, impose un framework et écrit
  les decks au bon format.
- Ne pas publier automatiquement : tout passe par une validation humaine.

## Commandes utiles

```bash
cd /root/workspace/tools/carousels
export PATH=/root/.nvm/versions/node/v22.23.4/bin:$PATH

npx tsx generate.ts <deck.md> --out <dossier> --ratio 1:1 \
  --theme wavefi --brand WaveFi --handle @wavefi.tech
```

## Pièges à ne pas répéter

- **Ne jamais mentionner le SMS** : canal retiré des CGU, ni développé ni commercialisé.
- Aucun chiffre, aucune statistique, aucun témoignage inventé.
- La validation DGEN se cite avec parcimonie, jamais comme slogan.
- Pas de photo ni d'image générée par IA : visuels typographiques.
- Ne pas confondre avec FenuaFact : WaveFi vouvoie, parle à un gérant d'établissement.
