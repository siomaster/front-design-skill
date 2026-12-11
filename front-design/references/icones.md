# Icônes animées

Front Design contient deux bibliothèques d'icônes au trait, animées et libres de droits (licence MIT) :
- **line-md** (environ 1 200 icônes) : l'icône se dessine trait par trait quand elle apparaît.
- **lucide** (environ 440 icônes, style Lucide) : petite animation propre à chaque icône (la fusée décolle, la cloche sonne, la coche se trace).

Elles marchent dans systeme.io sans rien installer. Elles jouent une fois à l'apparition, puis à nouveau quand on survole la carte qui les contient. Si le visiteur a demandé moins d'animations, elles restent immobiles.

## Quand en mettre

- Étapes d'un challenge ou d'un programme (jour 1, jour 2…), bénéfices, « pour qui », garanties, infos pratiques d'un webinaire (date, durée, replay), contact.
- **Une icône par carte**, de la même bibliothèque sur toute la page, à la même taille (32 à 48 px) et dans la même couleur.
- Pas d'icône à côté de chaque phrase ni dans les titres. Pas d'icône qui tourne en boucle (noms en `-loop`), sauf une seule pour un point focal.

## Comment

1. `icones_chercher` avec des mots en anglais, un par idée (`rocket, calendar, users, shield check, gift`). L'outil donne les noms (`lucide:rocket`, `line-md:calendar`…).
2. `icone_code` avec le nom, la couleur et la taille. Colle le code reçu **tel quel** dans la carte, à la place de l'icône (c'est un décor `.deco` : ne le modifie pas, n'enlève pas son script).
3. Couleur : l'accent de la page sur un fond clair ou neutre, ou la couleur du texte. Pour un rendu en deux tons (par exemple trait noir et pastille bleue), mets l'icône dans un carré arrondi teinté de l'accent : un `div` parent avec fond, et l'icône dans la couleur du texte ou de l'accent.

Si une idée n'a pas d'icône, choisis un mot plus général (`star`, `check`, `sparkles`) plutôt qu'une icône hors sujet.
