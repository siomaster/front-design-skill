# Relecture avant d'envoyer

Regarde les captures de `design_apercu` (ordinateur et téléphone) et passe cette liste. Corrige, puis regarde encore. On ne juge jamais une page sans l'avoir vue.

## La demande

- Chaque consigne de l'utilisateur est appliquée (couleur, police, type de page, sections, liens). Sinon, je dis pourquoi.
- Tout le texte importé ou lu sur sa page qui est utile est présent. Rien n'est inventé.
- Refonte : la page ne ressemble pas à l'ancienne, mais tout le contenu utile y est.
- Ce que le type de page exige est là (formulaire d'une capture, vidéo d'une VSL, prix d'une vente, date d'un webinaire).

## Le domaine

- La page sent son sujet : on devine le domaine sans lire les textes.
- Elle ne pourrait pas servir telle quelle à un autre sujet.

## La propreté

- Une seule couleur d'accent, posée avec parcimonie.
- Aucune lueur derrière les boutons, aucun dégradé bariolé, aucun fond agité.
- Mêmes arrondis, mêmes ombres, même rythme d'espaces partout.
- Hiérarchie évidente : en lisant seulement les titres, on comprend l'offre et on a envie.
- Pas deux sections de même forme à la suite.

## La lisibilité

- Contrastes suffisants (texte sur fond, texte de bouton sur sa couleur).
- Logo sur un fond qui le fait ressortir.
- Aucun texte posé sur une photo chargée sans voile.
- Largeur de lecture raisonnable (pas de lignes de 120 caractères).

## Le téléphone

- Colonnes empilées dans le bon ordre, titres réduits (34 à 46 px), marges de 18 à 24 px.
- Rien ne déborde à droite, aucun bouton coupé, aucune image écrasée.
- Les boutons se touchent facilement (44 px de haut au moins).

## Les pièges déjà rencontrés

| Ce qu'on voit | Cause | Correctif |
|---|---|---|
| Version téléphone minuscule | `<meta name="viewport">` absente | L'ajouter dans `<head>` |
| Cartes empilées alors qu'elles devaient être côte à côte | Placées en flex dans une colonne | En faire les colonnes d'une `.row` à part |
| Bouton sur deux lignes | Texte trop long pour sa largeur | `white-space:nowrap` ou texte plus court |
| Paragraphe trop large | Pas de `max-width` | `max-width:560px` à `640px` |
| Élément invisible dans l'aperçu | Animation dont l'état de base est caché | L'état de base doit être visible, l'animation part du caché |
| Image recadrée bizarrement | Proportions forcées | Laisser la hauteur automatique, ou `aspect-ratio` et `object-fit:cover` voulus |
| Toutes les pages se ressemblent | Toujours le même gabarit | Changer d'idée et de composition à chaque projet |
