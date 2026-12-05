# Règles de travail pour Claude

Ce dépôt est le site de supports d'autoformation de Tmy, publié par GitHub Pages :
https://payetemmy.github.io/support-autoformation/

Ces règles valent pour chaque session de travail sur ce dépôt.

## Langue

Toujours en français : les réponses, les commentaires dans le code, les messages de commit.

## À chaque modification d'une page

1. **Partir de la dernière version.** Récupérer `main` avant d'écrire : le dépôt a pu changer entre deux demandes.
2. **Faire ce qui est demandé, rien de plus.** Tout ajout non demandé se signale en une ligne, et s'enlève si Tmy ne le veut pas.
3. **Tenir les règles de style à jour.** Chaque changement de comportement ou d'apparence se reporte :
   - dans le commentaire « RÈGLES DE STYLE » en tête de la page. Ce commentaire est le même dans `pseudo-code-exemples-resolus/index.html` et `pseudo-code-exemples-resolus/etude-de-cas.html` : on le modifie dans les deux ;
   - dans la section « Règles de style » d'`index.html` (le tableau `style.md`), sous une forme lisible.
4. **Tester avant de publier**, dans un navigateur, sur ordinateur (1280 × 800) et sur téléphone (iPhone 17 Pro : 402 × 874, écran tactile), sans erreur dans la console.
5. **Publier automatiquement sur GitHub, sans demander** : un commit sur `main`, puis un push. Vérifier ensuite que le fichier en ligne est identique au fichier envoyé (même empreinte).
6. **Donner le lien à chaque fois**, automatiquement, et envoyer aussi le fichier dans la conversation.
   - Étude de cas : https://payetemmy.github.io/support-autoformation/pseudo-code-exemples-resolus/etude-de-cas.html
   - Cours : https://payetemmy.github.io/support-autoformation/pseudo-code-exemples-resolus/

## Fond de l'étude de cas

Le fond de l'étude de cas suit `pseudo-code-exemples-resolus/REGLES-DE-FOND.md` : ce qu'elle enseigne (les 21 leçons), les règles du code et des étiquettes, et les paramètres du sujet. Pour changer de sujet, on garde les leçons et les règles, et on ne remplace que les paramètres du sujet. Tout changement de fond se reporte aussi dans ce fichier.

## Comprendre les demandes

- **Téléphone ou ordinateur.** Tmy teste souvent sur son iPhone 17 Pro. Quand il parle d'un réglage vu sur téléphone, on ne change que la version téléphone (sous 600 px de large). On n'étend jamais à l'ordinateur sans le dire.
- **Ajustements fins.** « Un pixel trop grand », « encore un peu trop haut » : on part de la version publiée, celle qu'il regarde. D'où la publication à chaque fois : ce qu'il voit en ligne et ce que je lui envoie sont identiques.
- **L'utilisateur garde la main.** Dans le mode Dévoiler, rien ne se fait à sa place : pas de bande décollée toute seule. Sur téléphone, c'est en levant le doigt qu'il décide.
- **En cas de vrai doute,** poser une seule question, courte, avec des choix concrets.

## Commits

Un titre court en français, puis la liste des changements. Un commit par demande.
