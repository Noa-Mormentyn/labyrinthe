# 🕯️ L'Écho du Silence

> Jeu de labyrinthe horrifique à thème médiéval, développé en solo en **Python / PyQt6**.

Tu incarnes un explorateur perdu dans des ruines médiévales. Tu avances à tâtons, la vision limitée, avec deux créatures à tes trousses : l'une **te voit**, l'autre **t'entend**. Chaque pas compte, et chaque bruit peut te coûter la vie.

<!-- Ajoute ici 1 ou 2 captures d'écran (menu animé, labyrinthe avec FOV) :
![Menu](assets/screenshots/menu.png)
-->

## ✨ Fonctionnalités

### Gameplay
- Labyrinthe généré procéduralement (DFS) avec ouvertures aléatoires pour créer des boucles
- Deux modes : **Traversée solitaire** (Lore, sans chrono) et **Souffle Court** (Speedrun, avec score)
- Déplacement, **sprint** et **accroupissement** (plus lent, mais plus discret)
- Barres de stamina, d'eau et de nourriture qui baissent à chaque pas
- Inventaire de 4 slots : eau, viande, barre énergisante et **dynamite**
- Dynamite à minuteur, avec explosion qui détruit un mur, tremblement d'écran et son selon la distance

### Intelligence artificielle
- **Monstre visuel** : repère le joueur dans son champ de vision, puis le poursuit par BFS
- **Monstre sonore** : écoute les bruits (pas, sprint, explosion) et se dirige vers le plus pertinent. Chaque bruit a une pertinence `f(x, y) = y / (1 + 2x)`, avec `x` la distance en cases et `y` l'intensité
- États `Balade`, `Alerte` et `Arrêt`, avec des vitesses différentes selon l'état

### Rendu
- Vue de dessus avec caméra fluide (interpolation) et zoom
- Champ de vision par cases complètes et demi-cases en triangle (visibilité 1.0 / 0.5 / 0.33), le reste du labyrinthe restant dans le noir
- HUD complet, items au sol, écran de pause avec capture du jeu en fond

### Application
- Inscription et connexion (mots de passe hashés en SHA-256)
- Touches entièrement configurables, sauvegardées par joueur
- Réglages audio par catégorie (général, effets, musique, interface)
- Tableau des scores
- Menu principal animé (vidéo réalisée sous Blender)

## 🏗️ Architecture

MVC strict, avec un `SceneManager` qui orchestre les scènes.

```
Labyrinthe/
├── main.py
├── Modèle/          # Labyrinthe, Case, Joueur, Monstres, Dynamite
│   └── BDD/         # Database, modèles, repositories (Joueur, Score, Touche, Audio)
├── Controleur/      # Jeu, SceneManager, Parametre, CurrentKey
├── Vue/             # Vue principale, scènes, composants (Barre, Slot, Minuteur)
├── Services/        # SoundManager, Sound
└── assets/          # images, sons, vidéo, feuilles de style QSS
```

- **Repository Pattern** : toute la persistance SQLite passe par des repositories, sans SQL dans la vue ni dans le contrôleur
- **Signaux/slots PyQt6** : les couches communiquent par signaux (victoire, pause, changement de touche, volume…)
- **Services séparés** : le son est géré indépendamment du jeu

## 🧠 Algorithmes

| Besoin | Technique |
|---|---|
| Génération du labyrinthe | DFS itératif (pile) + ouvertures aléatoires |
| Poursuite des monstres | BFS avec reconstruction du chemin |
| Perception des monstres | Champ de vision + pertinence sonore |
| Progression du joueur | Rapport de distance BFS (restante / initiale) |

## 🛠️ Technologies

Python 3 · PyQt6 (QtWidgets, QtMultimedia, QMediaPlayer, QVideoWidget, QStackedLayout) · SQLite · Blender · Git

## 🚀 Installation

```bash
git clone https://github.com/Noa-Mormentyn/labyrinthe.git
cd labyrinthe
pip install PyQt6
python main.py
```

<!-- À vérifier : version de Python utilisée, et paquet à installer si QtMultimediaWidgets manque -->

## 🎮 Commandes par défaut

<!-- À vérifier / compléter avec tes valeurs : les touches sont configurables en jeu -->

| Action | Touche |
|---|---|
| Avancer / Reculer / Gauche / Droite | Z / S / Q / D |
| Slots d'inventaire | & é " ' |
| Pause | Échap |
| Sprint, Accroupi, Prendre, Utiliser | à compléter |

## 🗺️ Feuille de route

- [ ] Écran de défaite animé
- [ ] Animation de torche (luminosité changeante)
- [ ] Niveau 2 : catacombes, torche dynamique, portes dérobées
- [ ] Entrée micro : le bruit réel du joueur alerte le monstre sonore
- [ ] Multijoueur réseau
- [ ] Session persistante (« se souvenir de moi »)
- [ ] Export `.exe`

## 👤 Auteur

**Noa** — étudiant en BUT Informatique, IUT du Littoral Côte d'Opale.
