# Terra Botanica — Vertical Slice

Vertical slice Unity 6 du projet *Terra Botanica*, cadrée sur la Gate 01 du GDD : quitter la serre, naviguer jusqu'à une île, observer une espèce dans deux états, compléter son dossier, revenir au cabinet et la planter.

## Ouvrir le projet

1. Utiliser Unity **6000.3.18f1**.
2. Ouvrir la racine du dépôt dans Unity Hub.
3. Attendre la résolution des packages et la première compilation.
4. La scène de blockout est générée dans `Assets/_Project/Generated/Scenes/VerticalSlice.unity` puis ouverte automatiquement.
5. Si nécessaire, relancer la génération via **Botanica Island > Rebuild Vertical Slice**.
6. Appuyer sur Play.

Le contenu de `Assets/_Project/Generated` est volontairement régénérable et ignoré par Git. Les scripts, données de génération et tests qui le produisent sont versionnés.

## Contrôles

| Action | Clavier / souris | Manette |
|---|---|---|
| Déplacement / bateau | WASD ou ZQSD | Stick gauche |
| Interagir / confirmer | E ou Entrée | A / Croix |
| Choix précédent / suivant | Gauche / droite | D-pad gauche / droite |
| Carnet | Tab | Y / Triangle |
| Fermer | Échap | B / Rond |
| Réinitialiser la slice | F8 | — |

## Parcours de review

1. Rejoindre le ponton de la serre et partir.
2. Diriger le bateau jusqu'au ponton de l'île, puis accoster.
3. Observer la plante fleurie : choisir un nom, prélever feuille et fleur.
4. Observer la plante montée en graines et prélever la graine.
5. Vérifier le dossier 3/3 dans le carnet.
6. Revenir au bateau, naviguer jusqu'à la serre et accoster.
7. Déposer la collection au bureau d'étude.
8. Planter la graine dans le parterre indiqué.

Le détail des choix techniques et des critères d'acceptation est dans [Docs/VERTICAL_SLICE.md](Docs/VERTICAL_SLICE.md).

