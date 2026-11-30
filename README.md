# SysTeen

<p align="center"><img src="https://github.com/Lemillitaire3330/SysTeen/releases/latest/download/systeen.png" alt="Sixtine, la mascotte de SysTeen" width="180"></p>

**SysTeen** est un petit langage de script pour Linux, simple et lisible, interprété par `systeen.py` (Python 3).
Il sert à automatiser des tâches système : fichiers, variables, commandes Linux, boucles, conditions, scripts parallèles…

> Version actuelle : **0.9.2** · Mascotte : **Sixtine** 🐶
> Projet : [Lemillitaire3330/SysTeen](https://github.com/Lemillitaire3330/SysTeen)

---

## Sommaire

1. [Installation](#installation)
2. [Premier script](#premier-script)
3. [Exemple complet](#exemple-complet)
4. [Options de `systeen.py`](#options-de-systeenpy)
5. [Sécurité](#sécurité)
6. [Aide-mémoire](#aide-mémoire)
7. [Référence des commandes](#référence-des-commandes)
8. [Variables](#variables)
9. [Commandes abrégées (abv)](#commandes-abrégées-abv)
10. [Fenêtres (wui)](#fenêtres-wui)
11. [Chemins et dossiers de travail](#chemins-et-dossiers-de-travail)
12. [Conditions](#conditions)
13. [Boucles](#boucles)
14. [Erreurs et messages](#erreurs-et-messages)
15. [Vérifier un script](#vérifier-un-script)
16. [Icône des fichiers .st (Sixtine)](#icône-des-fichiers-st-sixtine)
17. [Mises à jour](#mises-à-jour)
18. [Fichiers utilisés par SysTeen](#fichiers-utilisés-par-systeen)
19. [Désinstallation](#désinstallation)
20. [Dépannage](#dépannage)
21. [Notes de version](#notes-de-version)

---

## Installation

Prérequis :

- Linux (SysTeen utilise `/proc`, `sudo` et `systemctl`)
- Python 3
- `gpg` (uniquement pour les mises à jour signées)
- `sudo` (uniquement pour `:#`, `:rmf` et `:del!`)
- un terminal graphique et une session graphique X11 ou Wayland (uniquement pour `:go`)
- `tkinter` et une session graphique (uniquement pour `:wui`) : Debian/Ubuntu `sudo apt install python3-tk`, Fedora `sudo dnf install python3-tkinter`, Arch `sudo pacman -S tk`

Placez `systeen.py` dans un dossier de votre choix, puis :

```bash
python systeen.py --help
```

### La commande `systeen`

Pour taper simplement `systeen mon_script.st` ou `systeen --help` depuis n'importe où :

```bash
python systeen.py --install
```

Cela crée un lien `/usr/local/bin/systeen` vers `systeen.py`, qui **reste où il est** (le mot de passe `sudo` peut être demandé). Ça fonctionne dans tous les shells, sous `sudo` et dans les scripts.

- Si vous déplacez `systeen.py`, relancez simplement `--install`.
- SysTeen n'écrase jamais un fichier `systeen` qui ne vient pas de lui.
- `--install` installe aussi l'icône de Sixtine pour les fichiers `.st`.
- `--uninstall` retire aussi ce lien.

---

## Premier script

Un script SysTeen est un fichier avec l'extension **`.st`**.

- Pour être lancé, un fichier doit avoir **les deux** : l'extension **`.st`** et la première ligne **`:systeen start`**. Il manque l'un des deux, SysTeen refuse de le lancer (avec `systeen`, `--check` et `:go` aussi).
- Chaque commande commence par `:`.
- Une ligne qui commence par `#` est un commentaire.
- Les lignes vides, et les lignes qui ne commencent pas par `:`, sont ignorées.

```
:systeen start

# Mon premier script
:var add $nom
:say? Comment tu t'appelles ? ; $nom
:say Bonjour $nom !

:systeen end
```

Lancement :

```bash
python systeen.py mon_script.st
```

> **Important : un script recommence à la ligne 1 quand il arrive à la fin.**
> Pour qu'il s'arrête, terminez-le par `:systeen end`.

Avant chaque lancement, SysTeen rappelle l'état de la sécurité et demande confirmation (`Y/n`). Relisez toujours le code d'un script avant de l'exécuter.

---

## Exemple complet

Ce script demande un dossier, affiche son nombre d'éléments, puis le copie dans `sauvegardes/` avec la date du jour et l'inscrit dans un journal :

```
:systeen start
# Sauvegarde un dossier dans sauvegardes/ avec la date du jour

:var sys
:var add $dossier
:var add $reponse
:var add $nombre
:var add $presse

:say SysTeen $sys.version - $sys.date $sys.time
:say? Quel dossier sauvegarder ? ; $dossier

:if empty $dossier
 :say Aucun dossier indiqué.
 :systeen end
:elsend

:cmd ls $dossier | wc -l ; $nombre
:say $nombre élément(s) dans $dossier

:yN? Lancer la sauvegarde ? ; $reponse
:if $reponse == y
\1:cpy \2 ; $presse
 :pst sauvegardes/$dossier-$sys.date ; $presse
 :txt +sauvegardes/journal.txt "$sys.date $sys.time : $dossier sauvegardé
"
 :say Sauvegarde terminée.
:else
 :say Annulé.
:elsend

:systeen end
```

Vérifiez-le sans l'exécuter avec `systeen --check sauvegarde.st`, puis lancez-le.

---

## Options de `systeen.py`

| Commande | Effet |
|---|---|
| `python systeen.py fichier.st` | Exécute un script SysTeen |
| `python systeen.py --maj` | Met à jour vers la dernière version |
| `python systeen.py --maj 0.6.0` | Installe une version précise (rollback) |
| `python systeen.py --update` | Alias de `--maj` |
| `python systeen.py --check fichier.st` | Vérifie un script **sans l'exécuter** (voir [Vérifier un script](#vérifier-un-script)) |
| `python systeen.py --install` | Installe la commande `systeen` dans `/usr/local/bin` |
| `python systeen.py --icon` | Installe l'icône de Sixtine pour les fichiers `.st` (voir [Icône des fichiers .st](#icône-des-fichiers-st-sixtine)) |
| `python systeen.py --change` | Modifie le choix de la protection de `/` et du dossier personnel |
| `python systeen.py --uninstall` | Désinstalle SysTeen |
| `python systeen.py --readme` | Affiche ce README (celui installé à côté de `systeen.py`) |
| `python systeen.py --version` (ou `-V`) | Affiche la version installée |
| `python systeen.py --help` (ou `-h`) | Affiche l'aide |

Si vous tapez un fichier ou une option qui n'existe pas, SysTeen vous l'indique et vous rappelle que `python systeen.py --help` donne de l'aide.

Trois options **internes** existent aussi (`--no-confirm`, `--go-window`, `--go-depth=N`). Elles sont utilisées par `:go` et `:#` pour relancer SysTeen dans la bonne fenêtre, sans redemander la confirmation et en gardant la limite de profondeur. Ne les utilisez pas à la main.

---

## Sécurité

### Protection de `/` et du dossier personnel

Au premier lancement, SysTeen demande si la protection doit être activée (**oui par défaut**).
Quand elle est active, `:del`, `:del!` et `:rmf` refusent de supprimer `/` et votre dossier personnel.

Le choix est enregistré dans `~/.config/systeen/config.json`.
Il n'est pas définitif : `python systeen.py --change` permet de le modifier à tout moment.

### À savoir

- La protection concerne `:del`, `:del!` et `:rmf`. Pour `:cmd`, elle bloque aussi les `rm -r` évidents visant `/` ou votre dossier personnel (`rm -rf /`, `rm -rf ~`, `rm -rf /*`, `--no-preserve-root`…). Ce n'est **pas** une protection parfaite : une commande déguisée (script, `bash -c`, `find -delete`…) passe à travers.
- `:go` ne redemande **pas** de confirmation : l'avertissement `Y/n` accepté au lancement du premier script vaut pour les scripts qu'il lance. Relisez donc aussi les scripts appelés par `:go`.
- `:# commande` exécute **la commande entière** avec `sudo` (pipes et `&&` compris). Les mêmes protections que `:cmd` s'appliquent (blocage des `rm -r` évidents sur `/` ou le dossier personnel).
- Sous `sudo` (commande `:#`), SysTeen retrouve le vrai utilisateur grâce à `SUDO_USER` pour garder **sa** configuration de sécurité et **son** dossier personnel.
- Ne lancez jamais un script `.st` dont vous ne comprenez pas le contenu.

---

## Aide-mémoire

| Syntaxe | Effet |
|---|---|
| `:systeen start` / `:systeen end` | Début (obligatoire, ligne 1) / fin du script |
| `:#` | Relance **tout le script** en root (à mettre tout en haut) |
| `:# commande [; $variable]` | Exécute **une commande** avec sudo, sans relancer le script |
| `:v` / `:v 0.7.2` | Met à jour SysTeen / installe une version précise |
| `:var add $nom` | Crée une variable **temporaire** (valeur `X`) |
| `:var add !nom` | Crée une variable **permanente** (enregistrée automatiquement) |
| `:var $nom = valeur` / `:var !nom = valeur` | Change la valeur |
| `:var rm $nom` / `:var rm !nom` | Supprime la variable |
| `:var trsf $a ; !b` | **Copie** le contenu de la variable avant le `;` dans la variable après le `;` |
| `:var sys` | Crée les variables `$sys.…` |
| `:say texte` | Affiche du texte |
| `:sayr texte` | Remplace la dernière ligne affichée |
| `:say? question ; $variable` | Pose une question |
| `:Yn? question ; $variable` | Question y/n, Entrée = y |
| `:yN? question ; $variable` | Question y/n, Entrée = n |
| `:math expression [; $variable]` | Calcule |
| `:cmd commande [; $variable]` | Exécute une commande Linux (et garde son résultat) |
| `:pause [message]` | Attend la touche Entrée |
| `:run programme` / `:stop programme` | Lance / arrête un programme |
| `:go script.st` | Lance un autre script dans une nouvelle fenêtre |
| `:cd dossier` | Change de dossier |
| `:add nom` | Crée un fichier (avec extension) ou un dossier |
| `:txt fichier "texte"` / `:txt +fichier "texte"` | Écrit / ajoute du texte dans un fichier |
| `:read fichier ; $variable` | Lit un fichier dans une variable |
| `:cpy chemin ; $v` puis `:pst destination ; $v` | Copie un fichier ou un dossier |## Notes de version

### 0.9.2

- **`:copy` devient `:cpy`** et **`:paste` devient `:pst`**, avec une variable : `:cpy chemin ; $v` (la variable reçoit le chemin) puis `:pst destination ; $v`. Fini le presse-papiers caché : on peut garder plusieurs copies, et même les garder entre deux lancements avec une variable permanente. Les anciens noms affichent un message.
- **`:var trsf $a ; !b`** : copie le contenu d'une variable dans une autre (les deux avec leur signe, temporaires ou permanentes).
- **Un fichier n'est lancé que s'il a l'extension `.st` ET la première ligne `:systeen start`** : `:go` et `--check` vérifient aussi la première ligne. Plus aucune reconnaissance « par le contenu » : l'icône de Sixtine ne s'applique qu'aux fichiers `.st`.
- **`systeen.png`** est publié avec la release et téléchargé (puis vérifié par PGP) par `--maj` : l'icône des fichiers `.st` vient de ce fichier, plus du code. Le README l'affiche en haut.
- **`--maj` propose de déplacer SysTeen dans `/usr/local/lib/systeen`** et de mettre à jour la commande `systeen` si vous acceptez.

### 0.9.1

- **Icône de Sixtine pour les fichiers `.st`** dans les gestionnaires de fichiers : installée automatiquement au premier lancement en session graphique, ou avec `systeen --icon` ; incluse dans `--install`, retirée par `--uninstall`. Aucun `sudo` nécessaire.
- **`:wui`** : les textes passent maintenant à la ligne selon la largeur réelle de la fenêtre, le contenu **défile** (molette, barre, `PageHaut`/`PageBas`, flèches) quand il dépasse, et les boutons se répartissent sur plusieurs lignes si la fenêtre est étroite.
- **`:wui` : champs de saisie** avec `S~Texte indicatif ; $variable` : case blanche, texte indicatif en gris, validation par un bouton ou la touche Entrée (un bouton OK est ajouté s'il n'y en a pas).
- **`:wui` : fenêtre plus grande que l'écran** : elle est réduite à la taille de l'écran et centrée (avant, une partie du contenu pouvait être hors champ). Elle s'ouvre aussi toujours **tout en haut** du contenu.
- **`:sayn?` devient `:Yn?`** et **`:sayN?` devient `:yN?`**. Les anciens noms affichent un message.
- **`:tmp` accepte la virgule** : `:tmp 0,6 sec` (le point reste accepté). Un nombre négatif est refusé.

### 0.9.0

- **`:wait` devient `:tmp`** (mêmes unités : `sec`, `min`, `h`, `j`, `y`). L'ancien nom affiche un message.
- **`:wui`** : crée des fenêtres (texte, couleurs, tailles, boutons qui remplissent une variable). Nécessite `tkinter`.
- **Le signe est obligatoire pour toute variable** : `$nom` (temporaire) ou `!nom` (permanente), à la création, à la modification, à la suppression, après un `;` et dans les textes. Un nom sans signe (`:var add nom`, `:math 1 + 1 ; nom`…) est toujours une erreur, et `--check` le signale. Cela évite toute ambiguïté entre `$nom` et `!nom`.
- **`:edit` devient `:txt`** (`:txt fichier "texte"` et `:txt +fichier "texte"`). L'ancien nom affiche un message.
- **Variables permanentes** : `:var add !nom` crée une variable enregistrée automatiquement, qu'on utilise avec `!nom`. `:var add $nom` crée une variable temporaire. **`:save` est supprimée.** Un `$` ou un `!` sans nom derrière est un caractère normal ; `$$` et `!!` donnent un caractère littéral.
- **`:# commande`** : exécute une commande avec `sudo`, sans relancer le script (`:#` seul relance toujours tout le script en root).
- **`:abv`** : crée des commandes abrégées persistantes (`:abv nom { ... }`, `:abv rm nom`).
- **Nouveaux emplacements** : les variables permanentes (`.vars`) et les commandes (`.scmd`) sont dans `~/.local/share/systeen/`, plus à côté des scripts. Migration automatique (`mv`) au premier lancement.
- `--check` et les conseils d'indentation connaissent les nouveautés (`!nom`, `:abv`, `:txt`).

### 0.8.2

- Nouvelle commande **`:sayr texte`** : remplace la dernière ligne affichée (chargements, compteurs, animations). Il n'existe volontairement pas de `:sayr?`, `:saynr?`… : une question attend une réponse au clavier et ne peut pas remplacer une ligne.

### 0.8.1

- **`:cmd commande ; variable`** : met le résultat de la commande dans une variable existante.
- **`:read fichier ; variable`** : lit un fichier dans une variable. **`:edit +fichier "texte"`** ajoute à la fin d'un fichier.
- **`:copy`** et **`:paste`** : copier un fichier ou un dossier, puis le coller (sans jamais écraser).
- **Boucles en bloc** : `:loop N` ... `:loopend` (imbriquables, `inf` possible).
- **`and` / `or`** dans les conditions.
- **`${nom}`** pour délimiter un nom de variable (`${nom}.txt`).
- **`$sys.version`**, **`$sys.date`**, **`$sys.time`**.
- **`:pause`** : attend la touche Entrée.
- **`--check`** : vérifie un script sans l'exécuter.
- Les erreurs indiquent maintenant le **numéro de ligne**.
- **Sécurité de `:cmd`** : les `rm -r` évidents sur `/` ou le dossier personnel sont bloqués quand la protection est active.
- Correction : la limite de profondeur de `:go` n'était plus transmise après un `:#` (sudo réinitialise l'environnement).
- Les noms de variables peuvent commencer par un chiffre (`$1`, `${1}`) ; `:var add` refuse les noms qu'on ne pourrait pas écrire ensuite (`[variable]`, `mon-nom`…).
- **`$$`** donne un `$` littéral (`:cmd echo $$HOME`, `:say Ça coûte $$5`).
- README complété : exemple complet, aide-mémoire, chemins, remplacement des `$`, erreurs et messages, fichiers utilisés, dépannage.

### 0.7.2

- Nouvelle option **`--install`** : ajoute la commande `systeen` dans `/usr/local/bin` (lien vers `systeen.py`, qui ne bouge pas). On peut alors taper `systeen script.st` ou `systeen --help` partout.
- **`:go` ne redemande plus de confirmation** : l'avertissement `Y/n` du premier script suffit.
- Nouvelles commandes **`:sayn?`** (défaut y) et **`:sayN?`** (défaut n) : questions à réponse `y` ou `n` uniquement.
- Présentation des `:if` : décalage d'un espace par niveau, avec des conseils au lancement si ce n'est pas respecté (non bloquant).
- **`--uninstall`** : nouvelle phrase de confirmation, et suppression de la commande `systeen`. Les scripts `.st` ne sont jamais touchés, les `.vars` sont supprimés.
- Les messages d'aide affichent `systeen --help` quand SysTeen est lancé par la commande installée.

### 0.7.1

- **`:go` ouvre maintenant une nouvelle fenêtre de terminal** visible pour le second script, au lieu de le lancer dans le même terminal (fin des erreurs d'entrée clavier).
- La fenêtre attend une touche à la fin du script pour laisser lire les messages.
- Détection automatique du terminal graphique installé, avec essai du suivant si l'un échoue.
- Message d'erreur clair quand il n'y a pas de session graphique ou pas de terminal.

### 0.7.0

- `:crea` devient **`:add`**.
- Nouvelle commande **`:go`** : lance un second script en parallèle.
- Nouvelle commande **`:#`** : relance le script en root via `sudo`.
- Nouvelle option **`--change`** : modifier le choix de protection de `/` et du dossier personnel.
- Nouvelle option **`--uninstall`** : désinstallation complète avec phrase de confirmation.
- Un fichier ou une option inexistants affichent un message clair et renvoient vers `--help`.
- La configuration de sécurité reste celle de l'utilisateur réel, même sous `sudo`.

---

## Licence et contact

Projet développé par **SLNE Studio**, un studio de programmation français.
Merci d'utiliser les services SLNE.
