# L'Ordre Déchu

Un RPG au tour par tour en sept chapitres, avec un combat ATB à l'ancienne, du pixel art et des couleurs de nuit et d'or. Il se joue directement dans le navigateur, sur ordinateur comme sur téléphone.

C'est mon projet personnel pour apprendre par la pratique : tout est codé à la main en TypeScript, sans moteur de jeu.

![Un combat du chapitre I : Maelor, Corvin et Elwen face à deux Sankri, dans la forêt au clair de lune](docs/images/battle-chapter-1.png)

**[Jouer à L'Ordre Déchu](https://wesley971.github.io/ordre-dechu/)**

## Le jeu

- **Trois héros** aux rôles bien distincts : Maelor le chevalier, Corvin le veilleur et Elwen la Source, chacun avec ses techniques.
- **Un combat ATB** : chaque combattant a une jauge qui se remplit selon sa vitesse. Pas de panique, le temps s'arrête tant que tu choisis ton action.
- **Des choix** qui mènent à quatre fins différentes.
- **Un décor peint en relief** pour le premier chapitre, avec des sprites pixel art animés et un effet pour chaque technique et chaque objet.
- **Des musiques d'ambiance** et des bruitages 8-bit, avec un bouton pour couper le son.
- **Une sauvegarde automatique** au début de chaque chapitre, pour reprendre où tu en étais.

## Commandes

| Action | Clavier | Manette | Souris / tactile |
|---|---|---|---|
| Se déplacer dans les menus | Flèches | Croix directionnelle / stick gauche | Survol |
| Choisir une entrée du menu de combat | 1 à 9 | | Clic |
| Valider | Entrée, Espace, Z | A | Clic |
| Revenir | Échap, Retour arrière, X | B | « Retour » |
| Passer au héros prêt suivant | Échap sur le menu principal | B | |
| Changer de cible | Flèches | Croix directionnelle | Clic sur la cible |
| Frapper un ennemi tout de suite | | | Clic sur l'ennemi (ordinateur) |

## Technique

TypeScript strict en modules ES, [Vite](https://vite.dev/) pour le développement et le build, [Three.js](https://threejs.org/) pour les décors peints, [Vitest](https://vitest.dev/) pour les tests et [ESLint](https://eslint.org/) pour la vérification du code.

Quelques choix dont je suis content :

- **La logique ne connaît pas l'écran.** Les règles du combat et l'histoire ne touchent jamais à la page : elles passent par un contrat d'affichage. La même partie peut donc se jouer dans le navigateur ou sous Node, avec une vue muette.
- **Des combats joués par la machine.** Les tests vérifient les règles (dégâts, critiques, jauges), et `npm run check:battle` joue un combat complet de chaque chapitre sans navigateur.
- **Rien ne part en ligne sans contrôle.** À chaque push, GitHub Actions lance le lint, les types, les tests, les combats et le build. Si un contrôle échoue, le site n'est pas publié.
- **Un décor peint chargé à la demande.** Three.js n'arrive qu'au début d'un chapitre qui a un décor. Sans WebGL, le jeu se replie sur un affichage classique.
- **Du vrai pixel art.** Les sprites sont animés en code, sans lissage : chaque pixel affiché vient de l'image d'origine. Les effets sont dessinés pixel par pixel.

## Lancer le projet

Il faut [Node.js](https://nodejs.org/), dans la version indiquée par `.nvmrc`.

```bash
git clone https://github.com/Wesley971/ordre-dechu.git
cd ordre-dechu
npm install
npm run dev
```

Puis ouvre `http://localhost:5173/ordre-dechu/` et choisis « Nouvelle partie ». Le jeu ne s'ouvre pas d'un double-clic sur `index.html` : les navigateurs bloquent les modules ES en `file://`.

| Commande | Rôle |
|---|---|
| `npm run build` | Build de production dans `dist/` |
| `npm run preview` | Servir le build comme sur GitHub Pages |
| `npm run lint` | Vérifier le code |
| `npm run typecheck` | Vérifier les types |
| `npm test` | Lancer les tests des règles du combat |
| `npm run check:battle` | Jouer un combat de chaque chapitre sans navigateur |

## Crédits et documentation

L'origine de chaque image, police et son est listée dans [`CREDITS.md`](CREDITS.md). Les images des héros ont été générées avec Gemini (Google), réduites en pixel art par un script, puis retouchées pixel par pixel.

L'histoire du projet, fusion après fusion, est dans la [chronique](docs/historique.md).

Merci de ton passage, et bonne aventure dans le Val Ténébreux.

© 2026 Wesley Abdoul. Tous droits réservés.
