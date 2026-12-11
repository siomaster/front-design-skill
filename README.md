# Front Design · skill de design de pages

Le skill **front-design** apprend à Claude à dessiner des pages de vente, pages de capture, pages VSL, webinaires, pages de candidature, pages de remerciement, sites et refontes **au niveau d'un studio de design**. Il fonctionne avec [Front Design](https://frontdesign.app), qui traduit le design de Claude en éléments natifs systeme.io, modifiables dans l'éditeur.

## Ce que contient le skill

- **Une direction artistique par domaine** : trading, développement personnel, business en ligne, formation, beauté, luxe, santé, immobilier, SaaS, cuisine, événements… Deux sujets différents ne donnent jamais la même page.
- **Les règles d'une page propre** : une seule couleur d'accent, des polices légères, beaucoup d'air, aucun dégradé en désordre, aucune lueur derrière les boutons, aucun fond agité.
- **Ce que chaque type de page doit contenir**, des formes de sections qui marchent, des effets sobres (apparitions au défilement, mini-interfaces animées, calques), les bons réglages du mouvement.
- **La refonte** d'une page existante (mêmes ingrédients, nouvelle recette) et l'amélioration des textes quand elle est demandée.
- **Le format** que Front Design traduit en blocs natifs systeme.io, et une relecture avant l'envoi.

## Installer dans Claude (claude.ai ou l'application)

1. Téléchargez le fichier [`front-design.zip`](https://frontdesign.app/telechargements/front-design.zip) (ou celui de la dernière version du dépôt), sans le décompresser.
2. Dans Claude : **Paramètres → Capacités → Skills → importer le fichier .zip**.
3. Vérifiez que l'exécution de code est activée dans les mêmes réglages.

Ensuite, collez une demande du Studio Front Design dans Claude, avec le connecteur Front Design activé : Claude utilise le skill tout seul.

## Installer dans Claude Code

```bash
git clone https://github.com/siomaster/front-design-skill.git
cp -R front-design-skill/front-design ~/.claude/skills/
```

## Fichiers

```
front-design/
├── SKILL.md
└── references/
    ├── direction-artistique.md   direction propre à chaque domaine
    ├── regles.md                 ce qui rend une page propre
    ├── systeme.md                polices, tailles, couleurs, formes, espaces
    ├── anatomie.md               contenu obligatoire par type de page
    ├── sections.md               formes de sections, logos de marques
    ├── effets.md                 effets « waouh » sobres en CSS
    ├── mouvement.md              durées, courbes, distances
    ├── refonte.md                refaire une page existante
    ├── copywriting.md            améliorer les textes
    ├── format.md                 HTML traduit en blocs natifs systeme.io
    └── verification.md           relecture avant d'envoyer
```
