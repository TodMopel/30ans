# App invités : écran de confirmation et écran d'après la date limite

Page statique pour GitHub Pages. Le HTML est généré : ne pas éditer `index.html` à la main,
modifier `../contenu/` (texte et comportement) puis lancer `python3 ../outils/construire.py`.
`base.css` est le style de l'écran (parti de la vue retenue du 2026-12-06, depuis le 2026-12-10 on s'en écarte librement ; polices Shantell Sans, Asap Condensed, Fira Sans Condensed et Barlow Condensed italique 800 (titre) dans `polices/`, embarquées par `construire.py` ; calendrier dans `contenu/icones.svg`, pictos dans `contenu/pictos.svg` ; traits, cases, bandeau, cœur et gros lettrages dessinés par `contenu/dessin.js`).

## Brancher le tableur

Les réponses vont dans un Google Sheet par un petit script Apps Script, qui sait aussi les relire.
Mise en place et règles : `../serveur/README.md`. L'URL du script (`.../exec`) se colle dans `config.js` (`scriptUrl`).

## Test

Ouvrir `index.html` dans un navigateur. Sans `scriptUrl`, c'est le mode test : les réponses restent dans le
navigateur et l'écran affiche « Mode test ».

## Fonctionnement

- **Avant la date limite** (`date_limite` dans `contenu.json`, 15 janvier 2027) : toucher une réponse envoie, on
  peut changer d'avis (la ligne de l'invité est mise à jour dans le tableur). La réponse déjà donnée est recochée.
  Un bloc dit « On compte sur toi pour répondre avant le 15 janvier » (plus il y a de monde, plus le lieu sera grand).
- **Après la date limite** : les réponses sont figées. L'écran rappelle la réponse et affiche l'un des 4 écrans
  (`ecrans_apres` dans `contenu.json` : vient, hésite, ne vient pas, pas de réponse) ; le bloc d'appel dit « Les
  réponses sont closes depuis le 15 janvier ». Plus de compteur H- (retiré le 2026-12-10).
- **Chargement et apparition** : le logo 30 ans reste affiché tant que le prénom n'est pas lu (1,1 s mini, 9 s maxi), puis la
  page se dessine au feutre (`animerEcran` dans `contenu/dessin.js`, rythme réglable par `RYTHME`, rien si `prefers-reduced-motion`).

Aperçu des écrans d'après : ajouter `&apres=1` au lien, et `&r=1` à `&r=5` pour simuler une réponse (numéro du
choix), `&r=0` pour « pas de réponse ».

## Liens personnalisés

`index.html?p=Marie&plus=1`

| Paramètre | Effet |
|---|---|
| `p` | prénom de l'invité (clé de sa ligne dans le tableur) |
| `k` | clé personnelle de l'invité (générée par `liens.py`), exigée par le script ; sans elle l'écran affiche « lien incomplet » |
| `plus=1` | case +1 cochée au départ |
| `plus=0` ou absent | case +1 visible, décochée |
| `plus=non` | case +1 masquée (réponse `Non`) |

Générer les liens : `python3 ../outils/liens.py <adresse-de-base>` lit `../invites.csv` (`prénom,plus,groupe`, plus vaut `non`, `0` ou `1`, voir l'en-tête du fichier) et écrit `../liens-invites.txt` (ignoré par git, contient les clés).
