# Atelier interactif : lire un graphique

Ce dépôt contient une courte activité autonome pour apprendre à lire les axes,
les unités et les limites d’une série de données. Elle s’ouvre localement dans
un navigateur, sans installation, compte, réseau, publicité ni collecte de
réponses.

**Public indicatif :** à adapter selon le niveau du groupe.  
**Durée indicative :** 15 à 25 minutes.  
**Données :** exemple entièrement fictif, créé pour cet exercice.  
**Vérification des sources :** 2026-12-18.

## 1. Lancer l’activité

1. Télécharger ou cloner ce dépôt.
2. Ouvrir [`examples/graphique-interactif.html`](examples/graphique-interactif.html)
   dans un navigateur moderne.
3. Lire le graphique et son tableau de données; répondre aux quatre questions.
4. Choisir **Vérifier mes réponses** pour obtenir le score et une explication
   pour chaque réponse.
5. Choisir **Recommencer** pour refaire l’activité. Les réponses restent
   uniquement dans la page ouverte et ne sont ni enregistrées ni envoyées.

Aucun serveur ou compte Moodle n’est nécessaire pour cet exercice. Le fichier
HTML fonctionne hors ligne une fois présent sur l’ordinateur.

## 2. Dérouler la séance

1. Avant le quiz, demander aux participants d’identifier le titre, les deux
   axes, leurs unités et le pas entre les observations.
2. Leur faire comparer les mesures des jours 2 et 8 sans extrapoler aux jours
   non représentés.
3. Faire répondre au quiz individuellement, puis comparer les raisonnements en
   binôme.
4. Terminer avec la question : « Que faudrait-il mesurer ou documenter avant
   de généraliser cette tendance à d’autres graines ? »
5. Utiliser le [modèle de séance](docs/modele-seance.md) pour adapter l’objectif
   et la discussion. Ne collecter aucune réponse nominative dans cette activité.

## 3. Adapter le cours ou l’activité

- Copier le fichier HTML avant de le modifier; garder la légende et le tableau
  accessibles si le graphique change.
- Remplacer uniquement les données fictives par un jeu dont la provenance, la
  licence et la méthode de collecte sont connues.
- Vérifier que les intitulés, les couleurs et les explications ne sont pas le
  seul moyen de comprendre une réponse.
- Tester chaque choix juste et faux, le score, le bouton de reprise, la
  navigation clavier et l’affichage sur petit écran.
- Si l’activité doit être intégrée à un Moodle institutionnel, suivre les
  règles de l’établissement. Certaines configurations bloquent JavaScript
  incorporé; le fichier reste utilisable séparément dans un navigateur.

Pour chercher des manuels gratuits, le catalogue officiel
[OpenStax](https://openstax.org/) propose des ressources pédagogiques. Vérifier
la licence et l’attribution de chaque ouvrage avant de le réutiliser; aucun
texte de ces ouvrages n’est copié dans ce dépôt.

Le projet Moodle amont est sous GPL-3.0
([dépôt officiel](https://github.com/moodle/moodle)). Pour les tests de
développement, MoodleHQ maintient
[moodle-docker](https://github.com/moodlehq/moodle-docker); son README précise
que c’est un environnement pour développeurs/testeurs, pas une configuration
de production. Ce dépôt n’exige ni cette installation, ni hébergement payant.
Les pages d’aide utilisateurs de Moodle ont refusé l’accès au vérificateur de
liens (HTTP 403); le guide évite donc des menus susceptibles de varier selon la
version ou les permissions.

## Sources vérifiées

- [Dépôt Moodle](https://github.com/moodle/moodle) — public, licence GPL-3.0 vérifiée le 2026-12-18.
- [MoodleHQ moodle-docker](https://github.com/moodlehq/moodle-docker) — public, licence GPL-3.0; outil de développement/test selon son README, vérifié le 2026-12-18.
- [OpenStax](https://openstax.org/) — catalogue officiel présenté comme proposant des manuels gratuits; les conditions sont à vérifier pour chaque ouvrage, page consultée le 2026-12-18.
