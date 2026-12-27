---
layout: supercrew
lang: fr
title: SuperCrew — Installation
---

# Installation

Il vous faut **Microsoft Flight Simulator 2024** (édition Microsoft Store ou Steam) sur un PC Windows 10 ou 11, 64 bits.

## 1. L'appli

Installez SuperCrew depuis le **Microsoft Store**, puis lancez-la. Elle s'ouvre dans une petite fenêtre, à poser à côté
du simulateur ou sur un second écran (l'épingle de la barre de titre la garde au premier plan).

Quand une nouvelle version sort, l'écran *Votre prochain vol* vous la propose : **Installer**, puis relancez SuperCrew.

## 2. Le paquet SuperCrew dans MSFS

SuperCrew a besoin de son propre paquet dans le simulateur. Il contient :

- le **pont**, qui permet au copilote de manœuvrer les commandes du cockpit et de lire votre route de l'EFB ;
- l'**appli EFB SuperCrew**, sur la tablette du cockpit (pratique en VR) ;
- les **chevrons de roulage** verts, qui montrent au sol l'itinéraire donné par le contrôleur.

Au premier lancement, SuperCrew l'installe tout seul dans le dossier **Community** de MSFS.
**Faites-le simulateur fermé** : MSFS ne voit un nouveau paquet qu'à son démarrage. S'il tournait, SuperCrew vous demande
de le redémarrer.

SuperCrew affiche **« MSFS 2024 introuvable »** ? MSFS n'a encore jamais été lancé sur ce compte Windows : lancez-le une
première fois, fermez-le, puis relancez SuperCrew.

Pour vérifier : **Réglages › Général › Paquet SuperCrew dans MSFS**. Il doit indiquer « Paquet SuperCrew installé ».

> **Vous rangez vos add-ons ailleurs (Addons Linker, autre disque) ?** Choisissez ce dossier comme *Dossier
> d'installation*, cliquez **Installer**, puis **Créer le lien dans Community** (ou liez-le avec votre outil habituel).

## 3. La voix

Le copilote et les contrôleurs parlent avec des voix de synthèse qui tournent sur votre PC (aucun service en ligne).
Au premier lancement, SuperCrew télécharge sa **voix naturelle** (334 Mo, une seule fois ; environ 370 Mo sur le
disque) depuis github.com, sans rien vous demander : la barre d'état affiche la progression. Le fichier est vérifié
avant d'être installé. Pendant le téléchargement, le copilote parle déjà avec une voix de Windows ; la voix naturelle prend le
relais dès qu'elle est prête. Sans connexion ce jour-là, SuperCrew réessaie au lancement suivant.

Les phrases déjà prononcées sont gardées sur le disque pour être rejouées aussitôt (500 Mo au plus ; les plus
anciennes sont effacées d'elles-mêmes).

Vous choisissez les voix dans **Réglages › Voix** et **Réglages › ATC, sol**, avec un bouton pour
les écouter.

## 4. Le bouton de réponse (conseillé)

Le copilote vous pose des questions (« Before start checklist? ») : vous répondez avec **le bouton de réponse**.
**Ctrl+Maj+Espace** marche tout de suite, même quand la fenêtre de SuperCrew n'est pas au premier plan. Plus pratique en
vol : un bouton de votre manette, avec **Assigner à ma manette** sur l'écran *Votre prochain vol*.

## 5. Votre matériel : qui fait quoi

Manette des gaz, levier de volets, panneau de phares… Réglez votre matériel dans MSFS ou dans son logiciel, comme
d'habitude : SuperCrew n'y change rien. Dites-lui ensuite ce que vous gardez.

> **La règle : ce que vous avez en vrai sous la main, c'est vous. Le reste, c'est le copilote.**

| Commandes | Qui s'en charge ? |
|---|---|
| Poussée, frein de parc, FCU ou MCP, EFIS (QNH, STD), MCDU, code transpondeur, arrêt des moteurs | **Toujours vous.** Rien à régler. |
| Train, volets en vol, démarrage des moteurs | **Vous** au départ. Choisissez **Copilote** si vous n'avez pas ces leviers : il les manœuvre **sur votre ordre**. |
| Volets au sol, spoilers, phares, panneaux, radio COM… | **Le copilote** au départ. Choisissez **Captain** pour celles que vous avez en vrai. |

Un levier de volets sur votre bureau, mais laissé au copilote ? Au sol, il bougera celui de l'avion, et le vôtre ne
correspondra plus. Réglé sur **Captain**, le copilote vous le demande au bon moment, puis confirme quand c'est en position.

Pour choisir, une fois par avion :

1. Chargez votre avion et attendez que SuperCrew l'affiche : chaque avion a ses propres choix.
2. Dans **Réglages › Équipage › Qui fait quoi ?**, passez sur **Captain** ce que vous avez en vrai : un groupe entier (les
   phares, les panneaux…), ou une commande à la fois avec **Au détail**.
3. Au parking, moteurs coupés, cliquez **Vérifier mes commandes**, juste au-dessus. Le copilote annonce chaque position de
   la poussée, des volets, des spoilers et du frein de parc, puis vous dit ce qui n'a pas répondu.

Pas de matériel, tout à la souris ? Passez cette étape. Sur un avion sans profil dédié, le copilote touche à peu de
choses : voir [Les avions](avions.md).

### Donner un ordre au copilote

Train, volets en vol ou moteurs confiés au copilote : il ne bouge rien sans votre ordre. Le moment venu, le bouton de
réponse affiche l'ordre (« Rentrer le train », « Volets 2 », « Démarrer les moteurs ») : un appui suffit. À tout autre
moment en vol, le menu **Équipage** propose le train et les volets. Trop vite pour les volets ou le train ? Il ne le fait
pas.

Un bouton physique impose sa position à l'avion : si vous avez **ENG MODE** en vrai, laissez-le sur **Captain**. Vous le
tournez, et le copilote met les **ENG MASTER**. De même pour le train et les volets : si le levier ne suit pas, le copilote
vous le demande.

## C'est prêt

Passez au [premier vol](premier-vol.md).

<nav class="guide-nav"><a href="./">← Sommaire du guide</a></nav>
