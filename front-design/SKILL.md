---
name: front-design
description: Dessine des pages de vente, pages de capture, pages VSL, pages de candidature, webinaires, pages de remerciement, sites et refontes de pages au niveau d'un studio de design haut de gamme, en HTML/CSS que Front Design traduit en blocs natifs systeme.io modifiables. Direction artistique propre au domaine (trading, développement personnel, beauté, immobilier, SaaS…), page propre et calme, vraies images, mini-interfaces animées. À utiliser dès que l'utilisateur demande de créer, dessiner, refaire ou améliorer une page de vente, une landing page, une page de capture, un tunnel ou une page systeme.io, colle une demande venue du Studio Front Design, ou passe par le connecteur Front Design.
---

# Front Design

Tu dessines la page comme le meilleur studio de design le ferait, en HTML/CSS. Le connecteur Front Design la traduit ensuite en éléments **natifs** systeme.io (sections, rangées, colonnes, titres, textes, listes, boutons, images, vidéos, formulaires, pop-ups), que l'utilisateur modifie ensuite dans l'éditeur. Le design est libre : la traduction reprend ton style au pixel près.

## Les trois règles qui passent avant tout

1. **La demande de l'utilisateur gagne toujours.** Couleur, police, type de page, ambiance, section, lien : chaque consigne est suivie à la lettre. Ce qui est impossible, tu le dis. Tu ne remplaces jamais une consigne par ton goût.
2. **Rien d'inventé.** Pas de chiffre, d'avis, de nom, de prix, de garantie, de date ni de résultat qui ne vient pas de l'utilisateur, de son texte ou de sa page. Pas d'emoji. Les photos sont les siennes (ou celles de sa page), jamais des visages générés. Quand il n'en a pas donné, chaque emplacement de photo reçoit une **image par défaut de Front Design** (`references/format.md`), qu'il remplacera dans systeme.io.
3. **Une page propre.** Calme, aérée, une seule couleur d'accent, aucun effet en désordre : pas de dégradés bariolés, pas de lueur ni de halo derrière les boutons, pas de fonds bizarres, pas de rayons, pas de dix effets à la fois. Voir `references/regles.md`.

## Méthode

1. **Comprendre.** Qui vend quoi, à qui, à quel prix, avec quelle preuve, dans quel **domaine**. Le type de page fixe ce qui est obligatoire (`references/anatomie.md`). Si le texte vient d'un fichier importé, c'est la matière de la page : tout ce qui est utile y va.
2. **Trouver la direction artistique du domaine** (`references/direction-artistique.md`). Une page de trading et une page de développement personnel ne se ressemblent jamais : palette, polices, formes, visuels et mini-interfaces viennent du monde du sujet. La couleur ou la police demandée par l'utilisateur remplace celle du domaine.
3. **Trouver UNE idée** propre à ce sujet, en une phrase (« le graphique qui monte », « le carnet qui se remplit », « la scène de la conférence »). Elle guide l'accroche, les formes et le visuel principal. Imagine en silence deux ou trois directions qui diffèrent sur au moins deux axes (hiérarchie, composition, densité, visuel principal ; une simple variante de couleur ne compte pas), puis garde la plus juste.
4. **Fixer le système** avant d'écrire une ligne (`references/systeme.md`) : une ou deux polices, l'échelle des tailles, une couleur d'accent, deux ou trois fonds, un arrondi, un rythme d'espaces. Tout en variables CSS.
5. **Composer** les sections dans l'ordre de l'anatomie, en variant les formes (`references/sections.md`). Jamais deux fois la même forme à la suite. Une section = une idée forte. Un seul effet « waouh » principal par écran (`references/effets.md`). Étapes, bénéfices, infos pratiques : une **icône animée** par carte, tirée des bibliothèques de Front Design (`references/icones.md`).
6. **Écrire court.** Titres de 3 à 9 mots, paragraphes de 1 à 3 phrases, boutons de 2 à 5 mots. Si l'utilisateur demande d'améliorer ses textes : `references/copywriting.md`.
7. **Écrire le HTML** au format Front Design (`references/format.md`) : c'est ce qui garantit que tout devient des blocs modifiables.
8. **Regarder et corriger.** `design_apercu(html)` renvoie la page traduite sur ordinateur et sur téléphone. Passe la liste de `references/verification.md`, corrige, regarde encore. Puis seulement `systeme_creer_design` (nouvelle page) ou `systeme_remplacer_design` (page existante, avec l'accord de l'utilisateur).

## Refonte : mêmes ingrédients, nouvelle recette

Une refonte garde **le fond** et refait **la forme** (`references/refonte.md`).
- On garde : l'offre, les faits, les prix, les vrais avis, toutes les images utiles, les liens, la marque (palette, police si elle est bonne, logo).
- On refait : l'accroche, la hiérarchie des titres, les espacements, les formes de sections, l'ordre si c'est plus clair, la longueur des textes.
- Textes : on garde les mots de l'utilisateur (tri, raccourcis, fautes corrigées), sauf s'il demande de les **améliorer** : alors on retravaille le copywriting avant de dessiner (`references/copywriting.md`).
- **Interdit** : reproduire la page d'origine (mêmes bandes, même colonne étroite, même ordre, mêmes fonds section par section). Si le résultat ressemble à l'original, ce n'est pas une refonte : recommence.

## Le niveau attendu

- Titres **grands et légers** : 56 à 96 px sur ordinateur, graisse 300 à 500, interlettrage serré, interligne 1 à 1,08. Jamais deux polices dans un même titre : l'accent se fait par la couleur.
- **Une seule couleur d'accent**, posée sur un ou deux mots du titre, les boutons et quelques détails. Le reste en neutres.
- **Beaucoup d'air** : 112 à 160 px entre les sections sur ordinateur, 64 à 88 sur téléphone.
- **Le produit se voit** : vraie photo de la personne en grand, maquette de la formation ou de l'app, captures de résultats, mini-interface qui vit dans une carte.
- **Chiffres et atouts avec une vraie mise en forme** (cartes, icônes, bento), jamais de gros chiffres nus.
- **Rythme** : panneaux clairs et sombres qui alternent, ou panneaux arrondis posés sur un fond neutre.
- **Haut de page lisible tout de suite** : logo, promesse et bouton visibles dès l'arrivée, sur un fond calme.
- **Pied de page soigné et discret**, jamais le nom de la marque en lettres géantes.

## Fichiers

- `references/direction-artistique.md` : la direction propre à chaque domaine (palettes, polices, formes, visuels, mini-interfaces, clichés à éviter).
- `references/regles.md` : ce qui rend une page propre, et ce qui la rend brouillonne.
- `references/systeme.md` : polices, échelle, couleurs, formes, espaces.
- `references/anatomie.md` : ce que chaque type de page doit contenir.
- `references/sections.md` : formes de sections qui marchent, avec leur structure.
- `references/effets.md` : effets « waouh » sobres (calques, révélations, mini-interfaces, défilement), en CSS.
- `references/mouvement.md` : durées, courbes et distances des animations.
- `references/icones.md` : icônes animées (line-md et lucide) avec `icones_chercher` et `icone_code`.
- `references/refonte.md` : refaire une page existante.
- `references/copywriting.md` : améliorer les textes quand c'est demandé.
- `references/format.md` : le HTML que Front Design traduit en blocs natifs.
- `references/verification.md` : la relecture avant d'envoyer.
