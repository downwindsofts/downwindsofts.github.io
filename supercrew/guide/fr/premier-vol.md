---
layout: supercrew
lang: fr
title: SuperCrew — Premier vol en 10 minutes
---

# Premier vol en 10 minutes

Le plus simple pour découvrir SuperCrew : un vol court, au parking, avion froid et sombre.

## Avant de vous connecter

1. **Préparez votre vol dans l'EFB de MSFS 2024** : départ, arrivée, pistes, **niveau de croisière** et règles de vol
   (IFR ou VFR, dans Flight Details), puis **envoyez-le** avec **Send to ATC + Avionics**. SuperCrew travaille en étroite
   collaboration avec l'EFB natif : comme dans la réalité, où l'on dépose son plan de vol, il ne prend en compte qu'un
   plan envoyé (le contrôleur s'en sert pour votre clairance, votre départ et votre arrivée). Un plan modifié ensuite
   n'est pris en compte qu'une fois envoyé de nouveau. Sans plan envoyé au moment de la clairance, le départ se fait en
   VFR, quel que soit l'avion ; une clairance IFR reste possible ensuite en vol (menu **Demande**).
2. **Chargez le vol** et attendez d'être dans le cockpit.

## Commencer le vol

L'écran *Votre prochain vol* vous dit quand tout est prêt, et rappelle comment envoyer le plan et répondre au copilote.
SuperCrew se connecte tout seul et affiche l'avion reconnu. Faites vos réglages si besoin : l'équipage attend, sans rien
dire ni toucher. Au vert, cliquez **Commencer le vol** : il commence aussitôt. Selon l'avion :

- **Fenix A320, FlyByWire A32NX, A320neo V2 et A330 d'iniBuilds, Boeing 737 MAX 8, ATR 42-600** : profils dédiés, le
  copilote manœuvre ses commandes et lit ses propres check-lists.
- **Les autres avions** : le copilote lit les check-lists de l'avion (celles de son EFB), fait les annonces et tient
  la radio, mais ne touche qu'aux commandes standard. C'est vous qui manœuvrez le reste.

Voir [Les avions](avions.md).

> **Vous avez du matériel (volets, phares, radios…) ?** Dites d'abord au copilote ce que vous gardez :
> [Votre matériel : qui fait quoi](installation.md#5-votre-matériel--qui-fait-quoi).

Rien ne commence sans ce bouton. Si vous démarrez les moteurs sans l'avoir pressé, le copilote vous le rappelle une fois.

Le vol se termine avec sa dernière check-list (la mise en sécurité). L'équipage vous attend alors pour le suivant, de la
même façon : **Commencer le vol**.

## Le mode

**Copilote complet** est choisi au départ : rien à faire si c'est ce que vous voulez. Pour en changer : **Réglages ›
Équipage**. Les autres réglages s'adaptent : ceux
que votre mode n'utilise pas ne sont pas affichés.

| Mode | Le copilote… |
|---|---|
| **Copilote complet** | fait ses flows, lit les check-lists, fait les annonces et parle à l'ATC de SuperCrew. |
| **Copilote sans les mains** | ne touche à rien dans le cockpit, mais lit les check-lists, fait les annonces et parle à l'ATC. |
| **Copilote radio** | ne fait que la radio : appels, collationnements, fréquences, ATIS. |
| **Copilote, avec un autre ATC** | fait tout sauf la radio, laissée à votre autre ATC. |

En détail :

| | Complet | Sans les mains | Radio | Avec un autre ATC |
|---|:---:|:---:|:---:|:---:|
| Fait ses flows sur les commandes du cockpit | ✓ | — | — | ✓ |
| Vous demande les commandes que vous gardez | ✓ | — | — | ✓ |
| Lit les check-lists | ✓ | ✓ | — | ✓ |
| Fait les annonces (décollage, vitesse, approche…) | ✓ | ✓ | — | ✓ |
| Parle à l'ATC de SuperCrew (appels, collationnements) | ✓ | ✓ | ✓ | — |
| Règle les fréquences COM | ✓ ¹ | — | ✓ | — |
| Règle les fréquences NAV et la course | ✓ ¹ | — | ✓ | ✓ ¹ |
| Résume l'ATIS | ✓ | ✓ | ✓ | — |
| Repoussage et chevrons de roulage de SuperCrew | ✓ | ✓ | ✓ | — |
| L'équipage vous attend à bord (**Commencer le vol**) | ✓ | ✓ | ✓ | ✓ |

¹ Sauf si vous gardez vos radios (**Réglages › Équipage › Qui fait quoi ?**).

En **Copilote sans les mains**, le copilote ne touche à rien, radios comprises : c'est vous qui affichez les
fréquences que le contrôleur donne.

Hors **Copilote complet**, le mode est rappelé dans la barre de titre : un clic dessus ouvre **Réglages › Équipage**.
Au sol moteurs arrêtés, un changement de mode s'applique tout de suite.

## Du parking à la piste

Laissez-vous guider : le copilote annonce chaque étape et vous demande ce qu'il ne peut pas faire seul.

1. **Mise sous tension et préparation** — le copilote prépare le cockpit (ou lit la check-list de préparation).
2. **ATIS et clairance** — il écoute l'ATIS, puis demande votre clairance au contrôleur et la collationne. Vérifiez
   votre transpondeur et votre altitude autorisée : il vous les rappelle.
3. **Check-list avant mise en route** — « Before start checklist? » : répondez avec votre bouton.
4. **Push et mise en route** — il demande le push au sol. Le tracteur vous pousse ; démarrez les moteurs quand il vous
   le dit.
5. **Après mise en route, roulage** — il demande le roulage. L'itinéraire s'affiche en **chevrons verts** au sol et
   sur la carte de l'onglet *Roulage*.
6. **Avant décollage** — au point d'attente, dernière check-list, puis il annonce que vous êtes prêt. Le contrôleur
   vous autorise à vous aligner, puis à décoller.

À chaque question, votre **bouton de réponse** dit oui. Pas encore prêt ? **Standby** (appui long, ou le bouton
**Pause** de la barre de titre) : l'équipage attend, un bandeau ambre le signale, et **Reprendre** relance tout.

## En vol et à l'arrivée

Le copilote fait les annonces de décollage, les changements de fréquence et les check-lists du vol. Le contrôleur vous
donne la montée, puis la descente et l'approche ; le copilote collationne et vérifie que vous avez bien réglé votre
pilote automatique. Pour demander quelque chose (un niveau, un direct, une approche) : le menu **Demande**, en haut.

Après l'atterrissage : dégagement, roulage vers une place de parking libre, check-lists, et le vol se termine au parking.

## Et ensuite

- Un vol enregistré se revoit dans le **débriefing** (l'icône graphique de la barre de titre).
- Quelque chose ne marche pas : [Dépannage](faq.md).

<nav class="guide-nav"><a href="./">← Sommaire du guide</a></nav>
