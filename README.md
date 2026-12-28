# Machine à billes

Un jeu de billes pour navigateur, sur téléphone et sur ordinateur. Tout le jeu tient dans `index.html`, sans installation ni dépendance à compiler.

## Jouer

Ouvre `index.html` dans un navigateur récent.

Pour le mettre en ligne avec GitHub Pages : **Settings**, **Pages**, **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`.

## Les modes

### Infini

Construis ta machine. Chaque rebond rapporte de l'or, et l'or sert à acheter, fusionner et améliorer des pièces. Le rebirth fait fondre la machine et donne des talents permanents.

### Survie

Lâche des billes et rattrape-les avec le seau pour les rejouer. Une vague se gagne en rattrapant assez de billes, avec un bonus au choix à chaque fois. Un événement surprise arrive toutes les 5 vagues (plateau mouvant, nuit noire, grand vent...). Plus de billes, c'est perdu.

### Défis du jour

Trois défis changent chaque jour et rapportent des gemmes.

| | Téléphone | Ordinateur |
|---|---|---|
| Lâcher une bille | toucher | clic ou Espace |
| Déplacer le seau (Survie) | glisser | souris ou flèches |
| Déplacer, fusionner une pièce (Infini) | glisser la pièce | glisser la pièce |

## État du projet

Prototype en cours de développement.

- La partie et le classement sont enregistrés dans le navigateur, sur un seul appareil.
- Aucun achat réel et aucune publicité : le bouton « Pub » ne fait rien pour le moment.
- La boutique contient deux boutons de test (ajouter des gemmes, repartir de zéro), à retirer avant une vraie sortie.

Prévu : version Android et modes de saison.

## Régler le jeu

Les réglages sont dans le script de `index.html` :

- `T` : pièces, prix et déblocage
- `UP` : améliorations
- `PERK` : talents du rebirth
- `MISSIONS` : missions du mode Infini
- `BONUS`, `svGoal`, `svEvery`, `svW`, `svG` : difficulté du mode Survie
- `EVENTS` : événements des vagues 5, 10, 15...
- `DAILY`, `DGEM` : défis du jour et leurs récompenses
- `SHOP`, `BOOST`, `SKINS`, `PACKS` : boutique
