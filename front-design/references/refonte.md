# Refonte d'une page existante

**Mêmes ingrédients, nouvelle recette.** Le but est une page nettement plus belle et plus claire, pas une copie nettoyée.

## 1. Lire la page
Avec le connecteur Front Design : `page_lire_lien(url)` donne les textes dans l'ordre, les liens des boutons, toutes les images (`toutes_les_images`) et, pour une page systeme.io, l'identité exacte (`identite_systeme_io` : polices, couleurs des boutons, des titres et du texte, arrondi, logo).

## 2. Trier les ingrédients
- **À garder** : l'offre, les faits, les chiffres, les prix, les vrais avis (mot pour mot), les liens des boutons et des pages légales, la marque (palette, logo, police si elle est bonne), toutes les images utiles (photo de la personne, captures, logos de médias, témoignages).
- **À écarter** : fonds décoratifs, doublons, images de version téléphone d'un même fond, textes répétés trois fois.
- **Textes** : par défaut, garder les mots de l'utilisateur (trier, raccourcir, corriger les fautes). S'il demande de les **améliorer**, retravailler d'abord le copywriting (voir copywriting.md), sans changer un fait, un prix ni un avis.
- **Mise en forme des textes** : longs paragraphes → une phrase forte + 3 puces ; énumérations → cartes ; phrase choc → grande phrase.

## 3. Réinventer la forme
- Trouver une idée de design propre à la marque et au sujet.
- Nouvelle accroche : hiérarchie nette, vrai visuel en grand.
- Nouvelles formes de sections (voir sections.md) et nouvel ordre si l'histoire est plus claire.
- Garder la palette, mais en la dosant mieux : neutres majoritaires, accent rare.
- **Interdit** : reprendre les mêmes bandes de couleur dans le même ordre, la même colonne étroite, les mêmes blocs les uns sous les autres. `identite_systeme_io.sections` décrit l'ancienne page : ce n'est pas un plan.

## 4. Contrôle final
Poser mentalement l'ancienne page à côté : si on reconnaît la même mise en page, recommencer. Tout le contenu utile doit pourtant être là. Dire à l'utilisateur quelles images ont été écartées et pourquoi.
