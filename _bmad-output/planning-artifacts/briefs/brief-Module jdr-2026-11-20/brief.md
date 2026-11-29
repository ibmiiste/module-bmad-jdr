---
title: "Product Brief: Module JDR"
status: final
created: 2026-11-20
updated: 2026-11-22
---

# Product Brief: Module JDR

## Executive Summary

Le Module JDR est un ensemble d'agents IA qui accompagnent un Maître de Jeu (MJ) dans la création et le déroulé de parties de jeu de rôle sur table, en s'appuyant étape par étape sur la méthode Gamemastering (`docs/Gamemastering.pdf`). Il est conçu pour un MJ qui peine à mener ses créations jusqu'au bout — motivation qui baisse, imagination qui se tarit en fin de phase. Des agents couvrent les chapitres de la méthode, regroupés par thème quand pertinent, et produisent chacun un livrable concret (cartes, fiches PNJ, session sheet) via une conversation guidée. Un agent **Guide de démarrage** sert de point d'entrée unique et oriente le MJ vers les chapitres pertinents pour sa campagne. L'objectif : que la méthode elle-même porte le MJ jusqu'à la table, pour lancer et jouer des parties de JDR papier de bout en bout.

## The Problem

- Préparer et mener une partie de JDR papier demande un travail long et soutenu, réparti en trois phases selon Gamemastering : préparations one-time, prépping de la session, déroulé en jeu.
- En pratique, la motivation baisse et l'imagination se tarit vers les derniers éléments de chaque phase : les créations restent inachevées et les sessions ne se lancent pas.
- La méthode Gamemastering décrit pourtant chaque étape — mais la suivre seul, de bout en bout, exige une discipline que le MJ n'arrive pas à tenir sur la durée.

## The Solution

Un module d'agents IA spécialisés couvrant les chapitres de la méthode Gamemastering — regroupés par thème quand plusieurs chapitres se répondent — et orchestrés selon les trois phases :

- **Phase I — One-Time Preparations** (chapitres 1-4) : choix des joueurs et du système, création de l'univers (société, géographie), création de personnage en 9 étapes.
- **Phase II — Prepping for the Game Session** (chapitres 5-11) : cartes MJ (GC, compétences, objectifs, RP), création de l'aventure (seed, Nemesis), obstacle en 3 stades, décors et donjons, casting des PNJ.
- **Phase III — Running the Game Session** (chapitres 12-25) : outils du MJ, première session, jugement des règles en jeu, jeu des PNJ, combat, pacing, problèmes in-game, fin de session.

Un agent **Guide de démarrage** accueille le MJ, identifie les chapitres pertinents pour sa campagne en cours (tous les chapitres ne sont pas toujours nécessaires), et l'oriente vers le bon agent.

Chaque agent fonctionne en double mode : **conversation guidée étape par étape** (qui porte le MJ jusqu'au dernier élément de chaque chapitre) et **livrable généré** (cartes, fiches, session sheet) au format de la méthode. Le système de jeu est demandé au démarrage d'une nouvelle campagne ; la méthode reste générique. **Précision** : le module couvre la méthode Gamemastering — les règles du système de jeu choisi restent dans son livre de règles, le module ne les réécrit pas.

## What Makes This Different

- **Ancré dans une méthode éprouvée** : chaque agent connaît son chapitre de Gamemastering, ses étapes et son livrable — ce n'est pas un chat générique, c'est un spécialiste par sujet.
- **Conçu pour le dernier kilomètre** : la conversation guidée déroule les étapes une par une jusqu'au bout du chapitre, là où la motivation et l'imagination flanchent habituellement.
- **Double mode conversation + document** : le MJ papier réfléchit à voix haute ET a besoin de ses cartes/fiches sous les yeux en session.
- **Générique sur le système de jeu** : demandé au lancement de chaque campagne, le module se réutilise d'un jeu à l'autre.
- **Face à un template Notion** : le module ne laisse pas le MJ face à une page blanche — il guide pas à pas, étape par étape, jusqu'au dernier élément du chapitre.
- **Comme un co-MJ expérimenté** : l'agent ne se contente pas de remplir un formulaire — il pose les bonnes questions au bon moment, challenge les idées faibles, et fait avancer la création comme le ferait un partenaire de jeu chevronné.

## Who This Serves

- **Utilisateur principal (v1)** : le MJ solo qui prépare ses propres parties de JDR papier — en difficulté pour travailler sur la durée, il veut finaliser ses créations et lancer des sessions.
- **Utilisateur secondaire (plus tard)** : les potentiels joueurs à convertir — la méthode structurée aide à pitcher et présenter une partie ; puis la table régulière une fois constituée.

## Success Criteria

Le Module JDR remplit son contrat lorsque le MJ atteint trois résultats concrets :

- **Création de personnages maîtrisée** : il arrive à créer des PJ, seul ou avec ses joueurs, en suivant les 9 étapes de la méthode sans blocage.
- **Idées de scénarios produites** : le brainstorming guidé lui génère des idées de scénarios exploitables, là où l'imagination se tarit d'habitude.
- **Sessions effectivement menées** : il réussit à préparer et jouer 3 sessions de bout en bout — la preuve que la méthode l'a porté de la création jusqu'à la table, sans supposer de table préexistante.

## Scope

**Dans la v1 :**

- Les **3 phases Gamemastering** — One-Time Preparations, Prepping for the Game Session, Running the Game Session — couvertes par des agents regroupés par thème. L'ordre des phases est **recommandé mais pas imposé** : le MJ peut naviguer librement entre les chapitres à tout moment.
- Un agent **Guide de démarrage** comme point d'entrée, qui identifie les chapitres pertinents et oriente le MJ.
- **Double mode** par agent : conversation guidée étape par étape + livrable généré (cartes, fiches PNJ, session sheet).
- **Persistance de campagne** : chaque agent mémorise l'état d'avancement et permet de reprendre là où on s'est arrêté, même après plusieurs jours.
- **Re-engagement après pause** : à la reprise, l'agent affiche un résumé de l'avancement + la prochaine étape concrète réalisable en 10 minutes.
- **Organisation par campagne** : tous les livrables d'une campagne regroupés dans un dossier dédié.
- **Export des livrables** en format imprimable (Markdown, PDF) pour usage à table papier — le MJ a besoin de ses fiches sous les yeux, pas d'un écran.
- **Démarrage sans friction** : le MJ peut commencer une campagne sans choisir de système de jeu (sélection ultérieure possible, ou liste de systèmes courants en un clic).

**Hors v1 (volontairement exclus) :**

- **Convertisseur d'aventure** : ingérer un module commercial existant pour le restructurer en session sheet Gamemastering.
- **Recherche web intégrée** : cartographie, plans, inspiration externe.
- **Gestion de table régulière** : recrutement et suivi des joueurs sur le long terme.

## Vision

Si le module réussit, le MJ solo n'est plus seul : il a constitué une **table régulière de joueurs** qu'il retrouve partie après partie. Les campagnes s'enchaînent naturellement, portées par la méthode plutôt que par la seule volonté du MJ. Le Module JDR devient l'outil de référence francophone pour structurer et mener des parties de JDR papier de bout en bout — un compagnon qui fait tenir la discipline là où la motivation flanche.
