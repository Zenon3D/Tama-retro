# 🥚 Tama Rétro

**Un compagnon virtuel gratuit, inspiré des jeux de poche des années 90.**

[🎮 Jouer à Tama Rétro](https://zenon3d.github.io/Tama-retro/)

Version actuelle : **2.4** · Création Zenon3D · Android, iPhone et navigateur web.

## Le principe

Adoptez un œuf, prenez soin de votre Tama et découvrez sa forme adulte. Vous ne choisissez pas son espèce : la qualité des soins et une part de hasard déterminent son évolution. Dix formes sont à collectionner, dont deux secrètes.

## Guide du joueur

| Action | Effet |
| --- | --- |
| Nourrir | +25 points de satiété ; animation de repas |
| Jouer | +25 bonheur, −8 énergie, −5 satiété |
| Dormir | Sieste réparatrice ou sommeil nocturne |
| Nettoyer | Retire toutes les crottes |
| Soigner | +25 santé |
| Caresser | +10 bonheur et animation de cœurs |
| Mini-jeu | Deviner un nombre entre 1 et 3 : +20 bonheur en cas de victoire, +5 sinon ; −3 énergie |

Les jauges vont de 0 à 100. La jauge « Faim » représente en réalité la satiété : 100 signifie rassasié. Surveillez aussi le bonheur, l'énergie, la santé et la propreté. Chaque crotte retire 20 points de propreté. Une digestion de 15 à 30 minutes est programmée après chaque repas ; un nouveau repas relance ce délai. La digestion est suspendue pendant le sommeil.

La faim, le bonheur et l'énergie diminuent progressivement en journée. Une faim importante, un manque de bonheur ou une accumulation de crottes peuvent dégrader la santé. À zéro santé, le Tama meurt. Il est alors possible de recommencer avec un nouvel œuf.

## Croissance

| Stade | Durée | Âge au début |
| --- | --- | --- |
| Œuf | 5 minutes | Naissance |
| Bébé | 12 heures | 5 min |
| Enfant | 48 heures | 12 h 05 |
| Adolescent | 72 heures | 2 j 12 h 05 |
| Adulte | Pas de durée fixe | 5 j 12 h 05 |

Les besoins évoluent avec l'âge. Les formes adultes ordinaires comprennent le chat, le lapin, l'ours, le renard, le pingouin, la grenouille, le robot et le fantôme. Deux autres formes sont secrètes. Les conditions exactes restent à découvrir !

## Horloge biologique et sommeil

Le jeu utilise l'heure locale de l'appareil.

| Stade | Coucher | Réveil |
| --- | --- | --- |
| Bébé | 19 h | 8 h |
| Enfant | 20 h | 8 h |
| Adolescent | 21 h | 8 h |
| Adulte | 22 h | 7 h |

Le coucher automatique intervient environ 30 minutes après l'heure prévue si le Tama est encore éveillé. Pendant le sommeil, la satiété baisse lentement, le bonheur reste stable, la digestion est suspendue et la santé se régénère.

### Siestes

| Énergie initiale | Durée prévue |
| --- | --- |
| 75–100 % | 30 min |
| 50–74 % | 60 min |
| 25–49 % | 90 min |
| 0–24 % | 120 min |

Une sieste complète restaure l'énergie à 100 %. Le sommeil nocturne se poursuit jusqu'au réveil prévu. Un compte à rebours ou une heure de réveil est affiché hors messages temporaires.

## Album des Tamas

Chaque forme adulte obtenue est enregistrée dans la collection. Les formes inconnues sont masquées par des points d'interrogation. L'objectif est de découvrir les dix formes. La collection est conservée lors de la création d'un nouvel œuf, sur le même navigateur et tant que ses données locales sont conservées.

## Installation gratuite

- **Android :** ouvrir le [jeu](https://zenon3d.github.io/Tama-retro/) dans Chrome, puis menu ⋮ → Ajouter à l'écran d'accueil ou Installer l'application (selon le navigateur).
- **iPhone :** ouvrir le jeu dans Safari, toucher Partager puis Sur l'écran d'accueil.
- **Ordinateur :** ouvrir directement le lien dans un navigateur moderne.

Aucun compte requis. Le jeu utilise une architecture PWA avec manifeste et service worker. Après un premier chargement réussi, le fonctionnement hors connexion est prévu via le cache.

## Sauvegarde et mises à jour

La partie et l'album sont stockés localement dans le navigateur. Le temps écoulé est calculé à la réouverture, dans la limite de sept jours de simulation par reprise. Il n'y a pas de synchronisation entre appareils ni de sauvegarde cloud. Effacer les données du navigateur peut supprimer la progression.

Les mises à jour sont publiées sur GitHub Pages. Une actualisation ou une réouverture avec Internet peut être nécessaire. Les anciennes sauvegardes sont réutilisées ; les nouvelles règles peuvent modifier le stade d'une créature déjà née.

## Historique des versions

### V2.4 — Croissance et horloge biologique
- Croissance étendue à 5 jours, 12 heures et 5 minutes avant l'âge adulte.
- Horaires de sommeil adaptés à l'âge et à l'heure locale.
- Coucher automatique, siestes de 30 à 120 minutes, récupération d'énergie.
- Digestion suspendue pendant le sommeil et besoins ralentis.
- Affichage du temps restant avant le réveil.

### V2.3 — Animations et collection
- Personnage allongé pendant le sommeil.
- Cœurs lors des caresses et ballon pendant le jeu.
- Expression de maladie et symbole médical.
- Œuf animé et fissures avant l'éclosion.
- Album persistant des dix formes adultes.

### V2.2 — Repas animés
- Pomme pixellisée, mastication, bouchées successives et expression satisfaite.
- Distinction visuelle entre nourriture et crottes.

### V2.1 — Digestion
- Délai aléatoire de 15 à 30 minutes après chaque repas.

### V2.0 — Évolutions
- Cinq stades de croissance.
- Dix formes adultes, dont deux secrètes.
- Évolution liée aux soins et à une part de hasard.
- Mini-jeu de devinette et premières animations.

### V1.1 — Jeu de base et PWA
- Écran monochrome rétro, jauges et six actions principales.
- Sauvegarde locale, digestion, sommeil et simulation du temps écoulé.
- Installation sur écran d'accueil et cache hors connexion.

## Technique

HTML, CSS, JavaScript natif, Canvas 2D (96 × 58 pixels), localStorage, manifeste PWA et service worker. Hébergement GitHub Pages.

## État du projet

Projet en évolution. Les fonctionnalités décrites correspondent au code publié ; les cycles complets de croissance et de sommeil restent à valider en conditions réelles. Les retours des joueurs sont les bienvenus dans les [Issues GitHub](https://github.com/Zenon3D/Tama-retro/issues).

**Créé par Zenon3D.**
