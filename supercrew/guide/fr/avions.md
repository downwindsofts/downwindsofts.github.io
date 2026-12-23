---
layout: supercrew
lang: fr
title: SuperCrew — Les avions
---

# Les avions

SuperCrew fonctionne avec tous les avions de Microsoft Flight Simulator 2024. Il reconnaît l'avion chargé tout seul.

## Profils dédiés

Pour le mode **Copilote complet** : le copilote prépare le cockpit, fait ses flows sur les vrais interrupteurs de
l'avion et lit ses propres check-lists.

- **Fenix A320**
- **FlyByWire A32NX**
- **Airbus A320neo V2** (iniBuilds)
- **Airbus A330** (iniBuilds)
- **Boeing 737 MAX 8** (MSFS 2024)
- **ATR 42-600** (MSFS 2024) : le copilote vous demande les leviers de condition au bon moment de la mise en route.

Ce que vous gardez, commande par commande (vos manettes physiques, par exemple), se choisit dans **Réglages ›
Équipage › Qui actionne quoi dans les flows** : le copilote vous le demande, puis confirme quand c'est en position.

## Tous les autres avions

Profil générique : l'ATC, l'équipe au sol et les annonces fonctionnent de la même façon. Les check-lists sont celles
de l'EFB de l'avion (voir [Les check-lists](check-lists.md)), et le copilote n'agit que sur les commandes standard que
l'avion accepte. C'est vous qui manœuvrez le reste.

**Apprendre les commandes** : au parking, moteurs coupés, le copilote nomme chaque commande de la check-list de
l'avion ; vous la faites passer par toutes ses positions. Il sait ensuite la vérifier pendant les check-lists.

## Exception

**PMDG 737** : le mode **Copilote radio** seulement (l'ATC et la radio, sans flows ni check-lists). Votre choix de
mode revient avec l'avion suivant.

## Écran du MCDU WinCtrl (ex-WinWing)

Avec l'**A320neo V2** et l'**A330** d'iniBuilds, SuperCrew affiche le MCDU du commandant sur votre MCDU WinCtrl
(ex-WinWing). Il vous faut **MobiFlight** ; les touches passent par votre profil MobiFlight, SuperCrew ne s'occupe que
de l'écran.

1. Branchez le MCDU et lancez MobiFlight.
2. Cochez **Réglages › Général › Écran du MCDU WinCtrl (ex-WinWing)**.
3. Dans MSFS, détachez l'écran du MCDU commandant : **Alt droit + clic** dessus. À refaire si vous fermez sa fenêtre.

La fenêtre détachée peut être cachée derrière une autre, mais pas réduite : l'écran ne serait plus mis à jour. Sous
l'option, SuperCrew indique ce qui manque : MobiFlight, le MCDU ou la fenêtre.

Pour les autres avions, laissez faire MobiFlight : l'option est sans effet.

## Vérifier vos commandes

**Réglages › Équipage › Vérifier mes commandes** : au sol, moteurs coupés, le copilote annonce chaque position
(manettes de poussée, volets, spoilers, frein de parc) et regarde si l'avion la prend. À la fin, il dit ce qui n'a pas
répondu.

<nav class="guide-nav"><a href="./">← Sommaire du guide</a></nav>
