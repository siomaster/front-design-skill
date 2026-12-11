# Formes de sections qui marchent

Varier les formes : jamais deux fois la même à la suite. Chaque exemple respecte la structure Front Design (section > .row > colonnes).

## Accroche centrée avec visuel dessous
Surtitre en pilule, titre géant centré (mot en accent), sous-titre, deux boutons, ligne de confiance, puis un grand visuel (capture d'interface, vidéo, maquette) dans un cadre arrondi avec ombre douce.
```html
<section class="hero"><div class="row"><div>
  <p class="eyebrow">Nouvelle formation · 5 modules</p>
  <h1>Apprends à créer des pubs <em>avec Claude</em></h1>
  <p class="lead">Une phrase qui dit pour qui et le résultat.</p>
  <a class="btn" href="#inscription">Je rejoins la formation</a> <a class="btn ghost" href="#programme">Voir le programme</a>
  <img class="visuel" src="https://…" alt="">
</div></div></section>
```

## Accroche partagée (texte à gauche, photo à droite)
Pour une personne ou un produit physique : colonne de texte (7/12), grande photo (5/12) cadrée ou détourée, un petit badge posé sur la photo.

## Bande de pastilles (atouts)
Une rangée de 3 ou 4 cartes basses : icône dans un carré arrondi + un chiffre ou un mot fort + une précision. Sous l'accroche.

## Grande phrase
Une seule phrase de 20 à 35 mots en très grand (36 à 48 px), mot clé en accent. Respiration entre deux sections denses.

## Grille de cartes (bento)
Titre de section + 3 à 6 cartes : icône, titre court, 1 à 2 phrases. Largeurs alternées (2 rangées : 7/5 puis 5/7, ou 4/4/4). Une carte peut contenir une petite interface animée (décor `.deco`).

## Alterné texte / visuel
2 à 4 blocs, l'image une fois à gauche, une fois à droite. Chaque bloc : surtitre, titre, 2 phrases, puces, bouton éventuel.

## Titre fixe + contenu (programme, FAQ)
Colonne gauche (5/12) : surtitre, titre, une phrase, 2 ou 3 faits. Colonne droite (7/12) : modules ou questions empilés dans des cartes.

## Avis
Cartes d'avis en 2 ou 3 colonnes : étoiles, citation courte entre guillemets, prénom + détail. Seulement les vrais avis.

## Carte d'offre (prix)
Une grande carte en deux colonnes : à gauche le nom de l'offre, le prix en très grand et en graisse légère, l'ancien prix barré et le badge de remise s'ils existent, la précision (paiement unique…), le bouton ; à droite la liste de ce qui est inclus avec des coches. Moyens de paiement dessous.

## Dernier appel
Section calme (fond sombre ou panneau arrondi) : titre géant sur deux lignes (seconde ligne en accent), une phrase, un bouton.

## Pied de page
Une ligne : marque, liens légaux, copyright. Petit et discret.

## Petits décors (bloc Code, sans texte important)
Dans `<div class="deco">` : SVG, formes, mini-interface animée en CSS (barre de progression, notification qui glisse, curseur qui tape, cartes qui se superposent). Ils donnent vie aux cartes sans gêner l'édition.

## Logos de marques (moyens de paiement, réseaux, outils)
Toujours le vrai logo, jamais redessiné, en image `https://` :
- Logo en couleurs d'origine : SVG Logos, `https://cdn.svglogos.dev/logos/<nom>.svg` (ex. `visa.svg`, `mastercard.svg`, `paypal.svg`, `stripe.svg`, `youtube-icon.svg`).
- Icône d'une seule couleur, teintée au besoin : Simple Icons, `https://cdn.simpleicons.org/<slug>` ou `https://cdn.simpleicons.org/<slug>/<couleur>` (ex. `/instagram/ffffff`).
- Rangée de logos : même hauteur visuelle (20 à 28 px), espacement régulier, jamais étirés. Les logos de médias ou de clients seulement s'ils sont fournis.
