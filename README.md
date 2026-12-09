# L'Ordre Déchu

Un RPG au tour par tour en sept chapitres, avec un combat ATB à l'ancienne, du pixel art et des couleurs de nuit et d'or. Il se joue dans le navigateur, sur ordinateur comme sur téléphone (clavier, manette, souris ou tactile).

C'est mon projet personnel pour apprendre par la pratique : tout est codé à la main en TypeScript, sans moteur de jeu.

![Un combat du chapitre I : Maelor, Corvin et Elwen face à deux Sankri, dans la forêt au clair de lune](docs/images/battle-chapter-1.png)

**[Jouer à L'Ordre Déchu](https://wesley971.github.io/ordre-dechu/)**

## Le jeu

- Trois héros aux rôles distincts, un combat ATB où le temps s'arrête pendant que tu choisis ton action.
- Des choix qui mènent à quatre fins différentes.
- Un décor peint en relief, des sprites pixel art animés, des musiques d'ambiance et une sauvegarde automatique.

## Technique

TypeScript strict, Vite, Three.js pour les décors, Vitest pour les tests, ESLint.

- **La logique ne connaît pas l'écran.** Les règles du combat et l'histoire passent par un contrat d'affichage : la même partie se joue dans le navigateur ou sous Node, avec une vue muette.
- **Des combats joués par la machine.** Les tests vérifient les règles (dégâts, critiques, jauges), et `npm run check:battle` joue un combat complet de chaque chapitre sans navigateur.
- **Rien ne part en ligne sans contrôle.** À chaque push, GitHub Actions lance lint, types, tests, combats et build ; si un contrôle échoue, le site n'est pas publié.
- **Three.js chargé à la demande**, avec un repli sur un affichage classique sans WebGL.
- **Du vrai pixel art** : sprites animés en code, sans lissage, effets dessinés pixel par pixel.

## Lancer le projet

```bash
npm install
npm run dev      # puis http://localhost:5173/ordre-dechu/
```

Node.js dans la version indiquée par `.nvmrc`. Autres scripts : `build`, `lint`, `typecheck`, `test`, `check:battle`.

## Crédits

Origine des images, polices et sons : [`CREDITS.md`](CREDITS.md). Les héros ont été générés avec Gemini, réduits en pixel art par un script puis retouchés à la main. Histoire du projet : [chronique](docs/historique.md).

© 2026 Wesley Abdoul. Tous droits réservés.
