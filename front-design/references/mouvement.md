# Mouvement : durées, courbes, distances

Le mouvement doit sembler naturel et discret. On choisit une valeur selon **ce que fait l'animation**, pas au hasard.

## Durées

| Usage | Durée |
|---|---|
| Décalage entre éléments d'une même rangée | 40 à 80 ms |
| Survol (entrée) d'un bouton, d'un lien | 150 à 200 ms |
| Survol d'une carte, apparition d'une infobulle | 250 ms |
| Ouverture d'une pop-up | 250 à 300 ms (fermeture plus rapide : 150 ms) |
| Apparition d'un titre ou d'une carte | 400 à 600 ms |
| Moment fort (coche de réussite, badge) | 500 ms |
| Mini-interface en boucle | 4 à 8 s par cycle, avec une pause |
| Bande de logos | 30 à 40 s par tour |

## Courbes

| Usage | Courbe |
|---|---|
| Par défaut : ouvrir, glisser, apparaître, se soulever | `cubic-bezier(.22,1,.36,1)` |
| Fondu et échange de texte | `ease-in-out` |
| Reflet, défilement continu, barre de chargement | `linear` |
| Petit rebond (badge, pastille) | `cubic-bezier(.34,1.36,.64,1)` |

## Distances, échelles, flou

- Déplacement : 4 px pour un échange de texte, 8 à 12 px pour un survol ou un texte qui apparaît, 16 à 30 px pour une carte qui entre. Au-delà de 40 px, ça semble lourd.
- Échelle de départ : 0,96 pour une pop-up, 0,98 pour une petite pastille. Jamais en dessous de 0,9.
- Flou de départ : 2 à 6 px, seulement pour adoucir une apparition, jamais sur un simple fondu de couleur.

## Règles

- **Entrée plus lente que la sortie** : ce qui apparaît prend son temps, ce qui part s'efface vite.
- **Survol : entrée vive, retour doux.**
- **Rien en même temps** : décaler les éléments d'une rangée de 40 à 80 ms.
- **Pas de rebond sur les grandes surfaces**, seulement sur les petits éléments.
- **Toujours** une règle `@media (prefers-reduced-motion:reduce)` qui coupe les animations en boucle et les apparitions.
