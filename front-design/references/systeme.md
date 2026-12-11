# Système de design d'une page

À décider avant d'écrire le HTML, puis à tenir sur toute la page. Mets-le dans des variables CSS.

## Polices (Google Fonts, par @import)
Une seule famille suffit, deux au plus (titres + texte).
- Sans empattement modernes, très sûres : Urbanist, Outfit, Plus Jakarta Sans, Manrope, DM Sans, Sora, Figtree, Inter Tight, Bricolage Grotesque, Space Grotesk, Onest.
- Avec empattement, pour une touche éditoriale ou haut de gamme (en titres seulement) : Instrument Serif, Fraunces, Newsreader, Playfair Display, Cormorant Garamond.
- Si la marque a une police (refonte), la garder, sauf si elle dessert la page ou si l'utilisateur en demande une autre.
- Si la demande donne une **police personnalisée du compte systeme.io**, l'utiliser pour toute la page avec le `@font-face` fourni (voir format.md).
- Choisir la police d'après le domaine (voir direction-artistique.md) : deux sujets différents n'ont pas la même typographie.
- Charger les graisses utilisées : `@import url("https://fonts.googleapis.com/css2?family=Urbanist:wght@300;400;500;600&display=swap");`

## Échelle (ordinateur → téléphone)
| Rôle | Ordinateur | Téléphone | Graisse | Interlettrage |
|---|---|---|---|---|
| Titre d'accroche (h1) | 64–96 px | 38–46 px | 300–500 | -0,035 à -0,045 em |
| Titre de section (h2) | 44–60 px | 30–36 px | 400–500 | -0,03 em |
| Titre de carte (h3) | 20–28 px | 19–22 px | 500 | -0,01 em |
| Texte | 17–20 px | 16–17 px | 300–400 | normal |
| Surtitre | 11–13 px | 11–12 px | 500–600, capitales | 0,14–0,2 em |
| Bouton | 15–17 px | 15–16 px | 500–600 | normal |

Interligne : titres 1 à 1,08 ; texte 1,55 à 1,7.

## Couleurs
- **Fond principal** et **fond alterné** (ex. #0F1113 et #16191C en sombre ; #F6F1E7 et #FFFFFF en clair ; #F4F5F7 + panneaux #023367 pour une marque bleue).
- **Texte principal** (presque blanc ou presque noir, jamais #000 pur sur blanc), **texte secondaire** à 60–70 % d'opacité.
- **Une couleur d'accent** (celle de la marque) : un ou deux mots des grands titres, les boutons principaux, les icônes, les surtitres. Vérifier le contraste du texte du bouton (sombre sur un accent clair comme le jaune ou le citron vert).
- **Bordures** quand il en faut : 1 px, `rgba(255,255,255,.08)` en sombre, `rgba(16,20,30,.08)` en clair.

## Formes
- Un seul arrondi de référence pour les cartes (16 à 28 px), un pour les boutons (pilule 999 px, ou 10 à 12 px, ou celui de la marque), et l'appliquer partout.
- Ombres très douces et longues : `0 24px 60px -30px rgba(0,0,0,.35)`. Jamais de halo coloré autour des boutons.

## Espaces
- Sections : 120–160 px en haut et en bas (ordinateur), 64–80 px (téléphone).
- Contenu : `max-width:1120px` à `1200px`, centré ; texte courant à `max-width:560–640px`.
- Espaces entre éléments : multiples de 8 (8, 16, 24, 32, 48, 64).

## Fonds d'ambiance (un seul par page, discret)
- Lueur très diffuse de la couleur d'accent derrière le visuel principal (jamais derrière un bouton) : `radial-gradient(600px 300px at 50% 0, rgba(accent,.14), transparent 70%)`.
- Grille de points très légère, grain léger, nuages doux, dégradé subtil de haut en bas.
- Interdit : rayons de soleil, éclats, fonds animés qui bougent beaucoup.
