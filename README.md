<div align="center">

# 🕹️ Arcade

**Ta collection de mini-jeux, dans une seule app de bureau.**

Une borne d'arcade moderne pour macOS : 30 jeux faits maison, un thème clair/sombre,
des sons rétro, un profil avec niveaux & succès, et des mises à jour automatiques.

</div>

---

## ✨ Aperçu

Arcade est une application de bureau (macOS) qui réunit **30 mini-jeux** dans un hub
élégant : recherche, filtres par catégorie, fiche de présentation par jeu, records
personnels, gain d'XP et de pièces, succès à débloquer. Le tout en français, sans
compte ni connexion requise — tout est stocké en local.

Le jeu phare est **Kulture**, un quiz de culture générale avec sa roulette de thèmes
et ses modes Classique, Contre-la-montre, Survie et Duel.

## 🎮 Les jeux

### 🧠 Culture & mots
| | Jeu | Description |
|---|---|---|
| 🎡 | **Kulture** | Quiz de culture générale · roulette, duel, chrono, survie |
| 🔮 | **Devine l'emoji** | Décode la suite d'emojis |
| 🔡 | **Anagrammes** | Reconstitue le mot mélangé |
| 🔤 | **Motus** | Trouve le mot en 6 essais |
| 🪢 | **Pendu** | Devine le mot avant la fin du pendu |

### 🧩 Réflexion & logique
| | Jeu | Description |
|---|---|---|
| 🧮 | **2048** | Fusionne les tuiles jusqu'à 2048 |
| 💣 | **Démineur** | Évite les mines, déduis leur position |
| 💡 | **Lights Out** | Éteins toutes les lumières |
| 🎯 | **Mastermind** | Casse le code secret · solo, face à l'IA ou en 1 vs 1 |
| 🃏 | **Memory** | Retrouve les paires le plus vite possible |
| ⭕ | **Morpion** | Aligne 3 symboles · solo ou à 2 |
| ⚫ | **Othello** | Reversi · retourne les pions adverses |
| 🔴 | **Puissance 4** | Aligne 4 jetons · solo ou à 2 |
| 🔢 | **Sudoku** | Remplis la grille sans répéter |
| 🔀 | **Taquin** | Remets les cases dans l'ordre |
| 🧪 | **Tri de potions** | Verse pour trier chaque couleur |
| 🚢 | **Bataille navale** | Coule la flotte ennemie · contre l'IA |

### ⚡ Réflexe & arcade
| | Jeu | Description |
|---|---|---|
| 🧱 | **Casse-briques** | Détruis toutes les briques |
| ➗ | **Calcul éclair** | Un max de calculs en 60 secondes |
| 🐤 | **Flappy** | Bats des ailes, évite les tuyaux |
| ⌨️ | **Vitesse de frappe** | Tape la phrase le plus vite possible |
| 🏓 | **Pong** | Le ping-pong rétro · solo ou à 2 |
| ✊ | **Pierre-Feuille-Ciseaux** | Affronte l'ordi |
| ⚡ | **Réflexe Duel** | Le plus rapide à réagir gagne |
| 🎵 | **Simon** | Répète la séquence de couleurs |
| 🐍 | **Snake** | Mange, grandis, évite-toi |
| 🧱 | **Stack** | Empile les blocs le plus haut possible |
| 🔨 | **Taupes** | Tape les taupes le plus vite possible |
| 🧩 | **Tetris** | Aligne et fais disparaître les lignes |
| 🎰 | **Machine à sous** | Tire le levier et tente le jackpot |

## 📥 Installation

1. Va dans l'onglet **[Releases](https://github.com/Onrex13/Arcade/releases)**.
2. Télécharge le `.dmg` de la dernière version.
3. Ouvre-le et glisse **Arcade** dans ton dossier *Applications*.

> L'app n'étant pas signée par Apple, au premier lancement fais un **clic droit →
> Ouvrir** (au lieu d'un double-clic) pour autoriser macOS à l'exécuter.

## 🔄 Mises à jour

Arcade se met à jour toute seule depuis les Releases GitHub. Clique sur le bouton
**⬇️** dans le hub : si une version plus récente existe, l'app affiche les notes de
version et propose de l'installer en un clic.

👉 Détails et procédure de publication : [MISES-A-JOUR.md](MISES-A-JOUR.md)

## 🛠️ Développement

Arcade est une app **Electron** en JavaScript *vanilla* (aucun framework côté jeux).

```bash
npm install      # installer les dépendances
npm start        # lancer l'app en développement
npm run dist     # générer le .dmg et le .zip dans release/
```

### Structure

```
main.js              # process principal Electron (fenêtre, menu, mises à jour)
preload.js           # pont sécurisé renderer ↔ main
src/
  index.html         # point d'entrée de l'interface
  hub.js             # hub : grille de jeux, cycle de vie, profil
  core/              # moteur partagé (son, thème, stockage, routeur, registre, updater)
  games/<jeu>/       # un dossier par jeu (logique + styles, auto-enregistré)
build/generate-icon.js   # génère l'icône de l'app sans dépendance externe
```

Chaque jeu s'enregistre lui-même dans le hub via `KCore.registry.register({ ... })`,
ce qui rend l'ajout d'un nouveau jeu totalement autonome.

## 📄 Licence

MIT.
