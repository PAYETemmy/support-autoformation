# Règles de fond génériques des études de cas

Ces règles décrivent le **fond** d'une étude de cas, quel qu'en soit le sujet : ce qu'elle enseigne, comment le code est construit et comment les étiquettes le lisent. Un nouveau sujet suit les mêmes règles ; seuls changent les paramètres listés à la section 5.

La mise en page (modes, couleurs, tailles…) relève des règles de style, qui sont ailleurs : en tête des pages et dans la section « Règles de style » du cours.

---

## 1. Le principe

- **Un seul cas, résolu et étiqueté** : un vrai programme complet, tiré d'une situation de la vie courante, qui couvre à lui seul tout le programme d'algorithmique débutant.
- **Le programme grandit leçon après leçon.** Chaque leçon ajoute ses lignes au même programme, à leur place définitive. Les lignes d'une leçon peuvent être dispersées : la leçon 1 pose `Algorithme`, `Début` et `Fin`, puis chaque leçon vient s'insérer entre eux.
- **Une leçon, une notion.** Chaque leçon introduit une seule notion nouvelle et ne s'appuie que sur les leçons précédentes.
- **On voit où l'on va.** Le programme entier est visible dès le début ; seules les lignes de la leçon en cours sont à faire.
- **Chaque notion a un rôle naturel dans la situation** : on ne la place pas pour la placer, elle répond à un besoin du programme.

## 2. Les 21 leçons

Elles sont les mêmes pour tous les sujets, dans cet ordre.

| Leçon | Notion | Ce que la leçon ajoute |
|---|---|---|
| 1 | Structure d'un algorithme | `Algorithme Nom`, `Début`, `Fin` |
| 2 | Variables et affectation | `Variables`, trois déclarations, une de chaque type (`chaîne`, `booléen`, `réel`), et une première affectation d'une valeur fixe |
| 3 | Entrées et sorties | `Écrire` d'un texte, `Lire` d'une chaîne, `Écrire` d'un texte suivi d'une variable, puis une question et `Lire` d'un booléen |
| 4 | Calculs | deux réels, et une affectation par une expression (`x ← a + b`) |
| 5 | Si… Sinon | un booléen lu au clavier, puis `Si b = Vrai Alors … Sinon … FinSi`, avec un message dans chaque cas |
| 6 | Condition composée | `Si a ET b Alors … FinSi`, sans `Sinon`, qui change une valeur |
| 7 | Boucle Pour | un entier `n` lu au clavier, puis `Pour i ← 1 à n Faire … FinPour`, avec des saisies dedans |
| 8 | Accumulateur | une variable mise à 0 avant la boucle, puis augmentée à chaque tour (`s ← s + …`) |
| 9 | TantQue : contrôle de saisie | `TantQue n < min OU n > max Faire`, qui redemande la saisie de la leçon 7 tant qu'elle sort des bornes |
| 10 | Répéter… Jusqu'à | un choix entre quelques options numérotées, redemandé jusqu'à ce qu'il soit valide, puis affiché plus loin |
| 11 | Boucle à compteur limité | `TantQue NON b ET compteur < max Faire`, avec un compteur augmenté de 1 à chaque tour |
| 12 | Tableau | `tableau[1..N] de réels`, rempli case par case dans la boucle de la leçon 7 |
| 13 | Parcours d'un tableau | une boucle Pour qui affiche chaque case |
| 14 | Recherche d'un élément | `TantQue i <= n ET NON trouve`, avec `Si … Alors trouve ← Vrai Sinon i ← i + 1`, puis `Si trouve Alors` |
| 15 | Recherche du maximum | `iMax ← 1`, puis `Pour i ← 2 à n` et `Si t[i] > t[iMax] Alors iMax ← i` |
| 16 | Deuxième tableau, parallèle au premier | `tableau[1..N] d'entiers`, rempli dans la même boucle, puis utilisé avec le premier (`t[i] * u[i]`) |
| 17 | Procédure sans paramètre | `Procédure Nom()` … `FinProcédure`, appelée deux fois |
| 18 | Procédure avec paramètres | `Procédure Nom(p1 : type, p2 : type)`, appelée avec deux valeurs |
| 19 | Fonction | `Fonction Nom(p : type) : type`, avec `Retourner` dans un `Si … Sinon`, appelée dans une expression |
| 20 | Fonction avec tableau et variables locales | un tableau et sa taille en paramètres, ses propres `Variables`, une boucle, `Retourner` |
| 21 | Tests | `Algorithme TesterNom`, qui appelle la fonction de la leçon 19 et indique chaque fois le résultat attendu (`// attendu : …`) |

## 3. Règles du code

**Déroulement**
- Chaque variable, procédure ou fonction est **déclarée dans la leçon qui l'utilise la première fois**, jamais après.
- Chaque variable **reçoit une valeur avant d'être utilisée**, dans sa leçon ou avant.
- À la fin de chaque leçon, le programme reste lisible et cohérent.

**Langage** : pseudo-code algorithmique français, de style Pascal.
- Mots-clés : `Algorithme`, `Variables`, `Début`, `Fin`, `Écrire`, `Lire`, `Si … Alors … Sinon … FinSi`, `TantQue … Faire … FinTantQue`, `Pour … ← … à … Faire … FinPour`, `Répéter … Jusqu'à`, `Procédure … FinProcédure`, `Fonction … FinFonction`, `Retourner`, `ET`, `OU`, `NON`, `Vrai`, `Faux`.
- Types : `chaîne`, `booléen`, `entier`, `réel`, `tableau[1..N] de réels`, `tableau[1..N] d'entiers`, où N est le maximum accepté à la leçon 9 ; en paramètre, `tableau d'entiers`, sans bornes.
- `←` pour ranger une valeur, `=` pour comparer, et aussi `<`, `>`, `<=`, `>=`, `<>`.
- Un point dans les nombres (`4.90`), une virgule entre les éléments d'un `Écrire`, des guillemets droits pour les textes.
- `//` uniquement dans l'algorithme de test, pour le résultat attendu.

**Écriture**
- Noms de variables en un seul mot, sans accent, la première lettre en minuscule (`valeurMax`, `iMax`) ; noms d'algorithmes, de procédures et de fonctions avec une majuscule (`CalculerSomme`).
- Indentation de 4 espaces par niveau.
- Ordre du fichier : l'algorithme principal, puis les procédures, puis les fonctions, puis l'algorithme de test, séparés par une ligne vide.
- 72 caractères au plus par ligne de code.

**Choix pédagogiques à garder**
- Une condition sur un booléen écrite une fois avec `= Vrai` (leçon 5), une autre fois sans (leçon 14), pour opposer `=` et `←`.
- Des tests aux limites : juste sous le seuil, pile au seuil, au-dessus.
- Un paramètre peut porter le même nom qu'une variable de l'algorithme principal : la fonction a les siens.

## 4. Règles des étiquettes

- **Elles lisent le code comme on le lirait dans sa tête**, élément par élément, dans l'ordre, `Début` et `Fin` compris : ni récit, ni avis, ni encouragement. Ton neutre, au présent.
- Chaque étiquette commence par une majuscule et ne finit pas par un point. Une ligne de code peut en avoir plusieurs, à la suite.
- **La première fois qu'une notion apparaît, une étiquette de plus l'explique** ; ensuite, la lecture seule suffit.
- **Les modèles à reprendre** (X, V, T sont à remplacer) :

| Élément | Étiquette |
|---|---|
| `Algorithme X` | La suite du code est un algorithme, dont le nom suit · Son nom : X, en un seul mot |
| `Variables` | Ici commence la liste des variables, jusqu'à Début · Une variable est une case nommée, où l'algorithme range une valeur |
| Déclaration | Une variable nommée X, de type T (la première fois pour chaque type : « : elle contient du texte », « : elle vaut Vrai ou Faux », « : un nombre à virgule », « : un nombre sans virgule ») |
| `Début` | Ici commencent les instructions, exécutées de haut en bas |
| `X ← V` | X reçoit la valeur V |
| `X ← X + …` | X reçoit sa propre valeur, plus … (pour + 1 : X augmente de 1) |
| `Écrire("…")` | On affiche le texte entre guillemets, tel quel |
| `Écrire("…", X)` | On affiche le texte « … », puis la valeur de X |
| `Lire(X)` | On attend une valeur tapée au clavier, et X la reçoit (un nombre : « On attend un nombre tapé au clavier, et X le reçoit ») |
| `Si … Alors` | Si la condition qui suit est vraie : · la condition en mots · alors on exécute les lignes suivantes, jusqu'à FinSi (ou Sinon) |
| `Sinon` | Sinon, si la condition est fausse, on exécute la ligne suivante |
| `FinSi` | Fin du Si |
| `TantQue … Faire` | Tant que la condition qui suit est vraie : · la condition en mots · on répète les lignes suivantes, jusqu'à FinTantQue |
| `FinTantQue` | Fin des lignes à répéter : on remonte tester la condition |
| `Pour i ← 1 à n Faire` | Pour i allant de 1 à n : · i reçoit 1, puis 2, puis 3, et ainsi de suite jusqu'à n, · et pour chaque valeur, on exécute les lignes suivantes, jusqu'à FinPour |
| `FinPour` | Fin des lignes à répéter : on recommence avec la valeur suivante de i |
| `Répéter` / `Jusqu'à …` | On exécute les lignes suivantes, jusqu'à la ligne Jusqu'à · Puis on recommence, jusqu'à ce que la condition qui suit soit vraie : · la condition en mots |
| `T[i] ← V` | La case numéro i du tableau T reçoit la valeur de V |
| Appel de procédure | On exécute la procédure X, écrite plus bas (avec des valeurs : « en lui donnant deux valeurs : · celle de …, puis celle de …, dans cet ordre ») |
| `Procédure X()` | La suite du code est une procédure : un petit algorithme à part, · qu'on exécute en l'appelant par son nom : X |
| `FinProcédure` | Ici la procédure s'arrête ; on reprend juste après son appel |
| `Fonction X(…) : T` | La suite du code est une fonction : une procédure qui renvoie une valeur · Son nom : X ; son paramètre : … · Après les parenthèses, « : T » : elle renvoie une valeur de type T |
| `Retourner V` | On renvoie V, et la fonction s'arrête |
| `FinFonction` | Ici se termine le code de la fonction |
| `Fin` | Ici l'algorithme s'arrête |

- **Explications de la première fois** à reprendre telles quelles : « Dans un nombre, le point remplace la virgule », « La virgule sépare les éléments affichés, l'un après l'autre », « La multiplication, notée *, se calcule avant l'addition », « le signe = compare deux valeurs, sans rien ranger, à la différence de ← », « Ses parenthèses vides : on ne lui donne aucune valeur », « L'appel est remplacé par le résultat qu'elle renvoie », « Elles n'existent que dans la fonction : on les dit locales », « Après //, un commentaire : le résultat attendu ».
- Pour les conditions avec `ET` et `OU`, dire lequel compte : « il faut les deux », « l'un des deux suffit ».

## 5. Les paramètres d'un sujet

Ce sont les seules choses à choisir pour un nouveau sujet.

| Paramètre | Ce qu'il faut choisir | Leçons |
|---|---|---|
| Situation | une situation de la vie courante où le programme rend un service concret | toutes |
| Nom de l'algorithme | un verbe et un nom, en un seul mot | 1 |
| Utilisateur | qui se sert du programme : son nom (une chaîne) et une qualité qu'il a ou non (un booléen) | 2, 3 |
| Valeur fixe | un réel fixé au départ, que la condition composée peut changer | 2, 6 |
| Calcul | la somme obtenue à partir d'un total et de la valeur fixe | 4 |
| Décision | une confirmation oui ou non tapée par l'utilisateur, et un message pour chaque cas | 5 |
| Condition composée | la qualité de l'utilisateur ET un seuil sur le total | 6 |
| Éléments saisis | ce que l'on compte, de 1 à N, et pour chaque élément, un réel et un entier | 7, 9 |
| Accumulation | ce qu'on additionne à chaque tour | 8 |
| Choix à redemander | deux options ou plus, numérotées | 10 |
| Essais limités | ce qu'on retente, et combien de fois au plus | 11 |
| Tableaux | les deux listes gardées en mémoire, l'une de réels, l'autre d'entiers, de N cases | 12, 16 |
| Élément recherché | le critère, et ce qu'il entraîne pour le premier élément qui le remplit | 14 |
| Maximum | ce qu'entraîne l'élément le plus grand | 15 |
| Procédure sans paramètre | un en-tête fixe | 17 |
| Procédure avec paramètres | un récapitulatif de deux valeurs | 18 |
| Fonction | un calcul à seuil, qui renvoie une valeur au-dessus du seuil et une autre en dessous | 19, 21 |
| Fonction avec tableau | une synthèse du tableau d'entiers | 20 |
| Valeurs de test | une juste sous le seuil, une pile au seuil, une au-dessus | 21 |
| Textes affichés | les questions et les messages, courts et polis | toutes |

## 6. Changer de sujet, étape par étape

1. Choisir une situation où chaque paramètre de la section 5 trouve un rôle **naturel**.
2. Fixer chaque paramètre.
3. Écrire le code en suivant **les 21 leçons, dans l'ordre**, et les règles du code (section 3).
4. Écrire les étiquettes avec les modèles (section 4).
5. Vérifier qu'à la fin de chaque leçon, rien n'est utilisé avant d'être déclaré et d'avoir reçu une valeur.
