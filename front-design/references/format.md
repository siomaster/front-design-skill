# Le HTML que Front Design traduit en blocs natifs

Ton HTML est ouvert dans un navigateur, sur ordinateur puis sur téléphone, et chaque élément devient un élément natif systeme.io avec exactement ton style. Le design est libre. Une seule idée guide ce format : **ce que l'utilisateur voudra modifier (textes, boutons, images, formulaires) doit être un vrai élément HTML** rangé en sections, rangées et colonnes. Tout le reste (décors, mini-interfaces, effets) va dans des décors `.deco`.

## Squelette

```html
<!doctype html><html lang="fr"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><style>
@import url("https://fonts.googleapis.com/css2?family=…&display=swap");
:root{ /* variables : couleurs, polices, arrondis */ }
/* ton CSS, puis @media (max-width:800px) pour le téléphone */
</style></head><body>
<section class="…"><div class="row"> <div>colonne</div> <div>colonne</div> </div></section>
…
<div data-popup id="inscription" class="pop">…</div>
</body></html>
```

## Ce qui devient quoi

| Dans ton HTML | Dans systeme.io |
|---|---|
| `<section>` | une section pleine largeur (fond, marges, image de fond) |
| `<div class="row">` et ses enfants directs | une rangée et ses colonnes (1 à 4) |
| `h1`–`h6` | un titre |
| `p` | un texte (avec `<strong>`, `<em>` ou `<mark>`, `<a href>`, `<br>`) |
| `ul` / `ol` | une liste à puces |
| `<a class="btn" href="…">` | un bouton |
| `img` | une image (envoyée dans la médiathèque de l'utilisateur) |
| `iframe` YouTube, Vimeo ou Wistia | une vidéo |
| `form` avec des `input name="…"` | un formulaire natif |
| `div` avec un fond, une bordure ou une ombre | une carte |
| `<div class="deco">…</div>`, `svg`, `canvas` | un bloc Code (décor) |
| `<div data-popup id="…">` | une pop-up |

## Images par défaut

Page sur mesure sans photos fournies : mets ces images partout où une photo irait, comme le font les modèles de Front Design. Jamais d'image de banque (Unsplash, Pexels…), jamais de case vide ni de faux visage. Refonte : les images de la page d'origine, toutes.

| Emplacement | Image |
|---|---|
| Accroche à côté du texte, auteur ou formateur, carte de programme, à propos | `https://frontdesign.app/placeholders/image-carre.jpg` (carré, recadrable avec `aspect-ratio` et `object-fit:cover`) |
| Grand visuel pleine largeur, image de fond de section, vignette de vidéo, galerie | `https://frontdesign.app/placeholders/image-paysage.jpg` (16:9) |
| Photo ronde d'un témoignage | `https://frontdesign.app/placeholders/avatar.jpg` |
| Bande de logos (« ils nous font confiance », médias) | `https://frontdesign.app/placeholders/logo-1.png` à `logo-4.png` |

Chaque image est une vraie balise `<img>` (pas un fond CSS, sauf une image de fond de section) : l'utilisateur la remplace en un clic dans l'éditeur.

## Bon à savoir

- `<body>` contient des `<section>` (et les pop-ups). Une section contient une ou plusieurs `.row`.
- **Éléments côte à côte = colonnes d'une `.row`.** À l'intérieur d'une colonne, tout s'empile. Des cartes ou des pastilles alignées horizontalement forment donc les colonnes d'une rangée à part.
- Un `<div>` sans fond ni bordure est « ouvert » : son contenu est repris tel quel.
- Une carte contient des textes, boutons, images et décors, mais pas une autre carte.
- Le texte reste dans le flux : pas de `position:absolute` sur un titre ou un paragraphe (les superpositions se font dans un décor).
- `@media (max-width:800px)` obligatoire pour le téléphone, et `<meta name="viewport">` présent.
- Un bouton court qui ne doit pas passer à la ligne : `white-space:nowrap`.
- Animations : tout le CSS est repris (`@keyframes`, `transition`, `:hover`, `::before`/`::after`, `animation-timeline:view()` pour les apparitions au défilement).
- Décors : leur CSS est repris en entier. Un script y est possible pour un effet ambitieux, mais jamais pour animer les éléments natifs.
- Pas de menu fixe (`position:fixed` ou `sticky`) : systeme.io ne le reprend pas.
- Images : de vraies adresses `https://` (pas de base64).

## Polices

- N'importe quelle police Google Fonts, chargée par `@import`.
- Police personnalisée du compte systeme.io (donnée dans la demande du Studio) : déclare-la avec le `@font-face` fourni (son fichier est hébergé par systeme.io) et utilise exactement le nom donné dans `font-family`. Elle devient la police native de la page.

## Boutons, formulaires et pop-ups

- `<a class="btn" href="#inscription">` ouvre la pop-up `id="inscription"` ; `href="https://…"` ouvre le lien ; `href="#suivant"` (ou vide) mène à l'étape suivante du tunnel.
- `<form>` avec `<input name="first_name|surname|email|phone_number|country|city|street_address|postcode|company_name|state" placeholder="…">` et un `<button>`.
- Pop-up : `<div data-popup id="inscription">` titre, texte, formulaire `</div>`, cachée par ton CSS (`display:none`).

## Outils du connecteur

1. `design_apercu(html)` : captures ordinateur et téléphone de la page **traduite**. Regarder, corriger, revérifier.
2. `systeme_creer_design(html, type_page, tunnel_id | nouveau_tunnel, projet?)` : crée la page dans une nouvelle étape.
3. `systeme_remplacer_design(page_id, html, confirmation)` : remplace une page déjà créée (avec l'accord de l'utilisateur).
4. `page_lire_lien(url)` : lit une page existante pour une refonte (textes, liens, images, identité de la marque).
