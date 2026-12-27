---
layout: supercrew
lang: fr
title: SuperCrew — Dépannage
---

# Dépannage et questions fréquentes

## Connexion

**« MSFS non lancé : lancez-le et chargez un vol ».** Lancez Microsoft Flight Simulator 2024 et chargez un vol :
**Commencer le vol** devient disponible. Si **« MSFS introuvable »** apparaît au moment de vous connecter, le
simulateur s'est fermé entre-temps : relancez-le, chargez un vol, puis réessayez.

**« MSFS dans les menus : chargez un vol ».** SuperCrew attend que vous soyez dans le cockpit. C'est aussi le cas dans les
écrans de la carrière, entre deux missions.

**« Avion changé : reconnexion automatique ».** Vous avez changé d'avion pendant que SuperCrew était connecté : il se
reconnecte seul en quelques secondes.

**L'écran principal ne s'affiche pas, et SuperCrew parle de WebView2.** L'écran principal de SuperCrew
utilise Microsoft Edge WebView2, présent sur Windows 11 et sur presque tous les Windows 10 à jour. S'il manque,
SuperCrew affiche un écran de secours. Installez WebView2 depuis la
[page de Microsoft](https://go.microsoft.com/fwlink/p/?LinkId=2124703), puis relancez SuperCrew.

## Le paquet SuperCrew

**« MSFS 2024 introuvable : lancez-le une première fois… ».** MSFS n'a jamais été lancé sur ce compte Windows, ou il est
installé dans un dossier inhabituel. Lancez MSFS une première fois, fermez-le, puis relancez SuperCrew : le paquet
s'installe. Sinon, choisissez le dossier **Community** de MSFS dans **Réglages › Général**.

**Le copilote ne bouge rien dans le cockpit, ou les chevrons de roulage n'apparaissent pas.** Le paquet SuperCrew
n'est pas vu par MSFS. Regardez **Réglages › Général** :

- *Paquet SuperCrew absent de MSFS* : cliquez **Installer**, simulateur fermé.
- *Installé, mais sans lien dans Community* : cliquez **Créer le lien dans Community**.
- *Plus ancien que celui de l'appli* : réinstallez-le, simulateur fermé.

Puis relancez MSFS.

**« Pont SuperCrew absent : pas de route EFB ».** Même cause : le paquet n'est pas chargé par MSFS.

## Le plan de vol

**Quel plan SuperCrew utilise-t-il ?** La ligne 🗺 sous les phases l'affiche, et le copilote l'annonce au début du
vol. Si l'EFB contient encore le plan du vol précédent (l'avion au sol sur un autre terrain que son départ), il est
ignoré et la ligne passe en ambre. Au sol, le bouton de la ligne permet d'**ignorer** un plan ou de **l'utiliser quand
même**.

**Le copilote dit « No flight plan in the avionics, we'll go VFR ».** SuperCrew ne connaît que le plan **envoyé** :
l'EFB est votre tablette, ce que vous y préparez reste privé tant que vous n'avez pas cliqué sur **Send to ATC +
Avionics** (*Send to ATC* seul ne suffit pas). Envoyez le plan avant la clairance pour un départ IFR ; sans plan à ce
moment-là, vous partez en VFR, quel que soit l'avion.

**Changer de règles en vol.** Pour passer en IFR, remplissez l'EFB comme il se doit, faites **Send to ATC +
Avionics**, puis demandez votre clairance IFR dans le menu **Demande**. Pour passer en VFR, choisissez
**Annuler l'IFR** dans ce menu (en route, par bonne visibilité) : le contrôleur confirme, transpondeur 7000 (1200 aux
États-Unis), et le reste du vol se fait en VFR.

**Le copilote me demande mon niveau de croisière.** Votre route de l'EFB n'en a pas : renseignez-le dans l'EFB de
MSFS. Sans niveau, SuperCrew en choisit un d'après la distance.

**Le contrôleur me donne une autre piste que celle de mon plan.** Comme en vrai, au départ comme à l'arrivée, il donne
la piste en service, la plus face au vent ; celle de votre plan n'est gardée que par vent calme. Le copilote vous le
signale au parking : changez la piste et le départ dans le FMS, et vos performances de décollage. Vous tenez à une autre
piste ? Demandez-la avec le menu **Demande** : au parking avant le roulage pour le départ, avec **Demander une approche**
pour l'arrivée. Le contrôleur l'accepte tant que le vent arrière reste faible.

## Au parking

**La batterie se vide, ou un moteur ne démarre pas.** Le groupe de parc n'est pas branché : les boutons EXT PWR
enfoncés ne suffisent pas s'il n'y a pas de groupe à côté de l'avion. Quand le copilote vous le demande (« Ground power
on the tablet please »), demandez-le depuis la tablette de l'avion (sur l'ATR, sa propre tablette : courant continu et alternatif).

## Votre matériel

**Le copilote bouge une commande que j'ai en vrai (volets, phares…).** Elle lui est encore confiée. Passez-la sur
**Captain** dans **Réglages › Équipage › Qui fait quoi ?** : il vous la demandera au lieu de la bouger.
Voir [Votre matériel : qui fait quoi](installation.md#5-votre-matériel--qui-fait-quoi).

**Le copilote attend une commande que je n'ai pas (train, volets…).** C'est l'inverse : passez-la sur **Copilote**, au même
endroit. Le train, les volets en vol et le démarrage des moteurs, il les manœuvre ensuite sur votre ordre.

**Mon levier ne correspond pas à celui de l'avion.** Au parking, moteurs coupés, cliquez **Réglages › Équipage › Vérifier
mes commandes**. Si une position n'est pas prise, corrigez-la dans les réglages de MSFS ou du logiciel de votre matériel.

## La voix

**Pas de voix.** Vérifiez que les **annonces vocales** sont activées (barre d'état) et le volume dans **Réglages ›
Voix**. Au premier lancement, la voix naturelle se télécharge : attendez la fin du téléchargement.

**La voix naturelle ne s'installe pas.** Vérifiez votre connexion et la place sur le disque. SuperCrew réessaie à chaque lancement ; en attendant, il parle avec une voix anglaise de Windows.

**« Installez une voix anglaise ».** Les annonces sont en anglais, comme en vrai. Si la voix naturelle n'est pas
disponible, SuperCrew se sert d'une voix anglaise de Windows : **Paramètres Windows › Heure et langue › Voix**,
ajoutez une voix anglaise, puis relancez SuperCrew.

## Les check-lists

**Une check-list de l'avion est lue au mauvais moment, ou contient des items absurdes.** Les check-lists des avions
sans profil SuperCrew viennent de leur EFB, et certaines sont mal faites. Corrigez-les dans **Réglages › C/L, manette, clavier › Modifier les check-lists…** : moment de lecture, items lus ou non, textes.

**Il manque des items (autobrakes, par exemple).** Montez le **Niveau des checklists EFB** à *Avancé* ou *Expert*, ou
cochez l'item dans l'éditeur.

## Rien de tout ça

Écrivez-nous : [page Support](/supercrew/support). Joignez si possible l'heure du problème : SuperCrew enregistre un
journal de chaque vol.

<nav class="guide-nav"><a href="./">← Sommaire du guide</a></nav>
