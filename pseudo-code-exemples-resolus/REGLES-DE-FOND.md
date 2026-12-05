# Règles de fond de l'étude de cas

Ces règles décrivent le **fond** de l'étude de cas : ce qu'elle enseigne, comment le code est construit et comment les étiquettes le lisent. Elles servent à **changer de sujet** sans rien perdre : un autre sujet, ce sont les mêmes 21 leçons, les mêmes règles, et d'autres paramètres.

La mise en page (modes, couleurs, tailles…) relève des règles de style, qui sont ailleurs : en tête des pages et dans la section « Règles de style » du cours.

---

## 1. Le principe

- **Un seul cas, résolu et étiqueté** : un vrai programme complet, tiré d'une situation de la vie courante, qui couvre à lui seul tout le programme d'algorithmique débutant.
- **Le programme grandit leçon après leçon.** Chaque leçon ajoute ses lignes au même programme, à leur place définitive. Les lignes d'une leçon peuvent être dispersées : la leçon 1 pose `Algorithme`, `Début` et `Fin`, puis chaque leçon vient s'insérer entre eux.
- **Une leçon, une notion.** Chaque leçon introduit une seule notion nouvelle et ne s'appuie que sur les leçons précédentes.
- **On voit où l'on va.** Le programme entier est visible dès le début ; seules les lignes de la leçon en cours sont à faire.

## 2. Les 21 leçons

Elles sont à garder telles quelles, dans cet ordre, quel que soit le sujet. La dernière colonne montre comment le sujet actuel (une commande en ligne) les illustre.

| Leçon | Notion | Ce que la leçon ajoute | Dans le sujet actuel |
|---|---|---|---|
| 1 | Structure d'un algorithme | `Algorithme Nom`, `Début`, `Fin` | `Algorithme TraiterCommande` |
| 2 | Variables et affectation | `Variables`, trois déclarations (une `chaîne`, un `booléen`, un `réel`), une première affectation d'une valeur fixe | `client`, `membre`, `port ← 4.90` |
| 3 | Entrées et sorties | `Écrire` d'un texte, `Lire`, `Écrire` d'un texte suivi d'une variable, `Lire` d'un booléen | le nom du client, « Bonjour », membre ou non |
| 4 | Calculs | deux réels, une affectation par une expression | `aPayer ← total + port` |
| 5 | Si… Sinon | un booléen lu au clavier, `Si … = Vrai Alors … Sinon … FinSi` | paiement accepté ou refusé |
| 6 | Condition composée | `Si … ET … Alors … FinSi`, sans `Sinon` | port offert aux membres dès 50 € |
| 7 | Boucle Pour | un nombre lu au clavier, `Pour i ← 1 à n Faire … FinPour` avec des saisies dedans | prix et quantité de chaque article |
| 8 | Accumulateur | une variable mise à 0, puis augmentée à chaque tour | `total ← total + montant * quantite` |
| 9 | TantQue : contrôle de saisie | `TantQue … OU … Faire` qui redemande une saisie hors bornes | nombre d'articles de 1 à 10 |
| 10 | Répéter… Jusqu'à | un choix redemandé tant qu'il n'est pas valide, puis affiché plus loin | livraison à domicile (1) ou en point relais (2) |
| 11 | Boucle à compteur limité | `TantQue NON … ET compteur < max`, compteur augmenté de 1 | trois essais de paiement au plus |
| 12 | Tableau | `tableau[1..10] de réels`, une case remplie dans la boucle Pour | `prix[i] ← montant` |
| 13 | Parcours d'un tableau | une boucle Pour qui affiche chaque case | le récapitulatif des articles |
| 14 | Recherche d'un élément | `TantQue i <= n ET NON trouve`, avec `Si … Sinon i ← i + 1`, puis `Si trouve Alors` | un article de plus de 100 € : livraison contre signature |
| 15 | Recherche du maximum | `iMax ← 1`, puis `Pour i ← 2 à n` et `Si … > …[iMax]` | l'article le plus cher : assurance transport |
| 16 | Deuxième tableau, parallèle au premier | `tableau[1..10] d'entiers`, rempli dans la même boucle, utilisé avec le premier | `qte[i]`, et `prix[i] * qte[i]` |
| 17 | Procédure sans paramètre | `Procédure Nom()` … `FinProcédure`, appelée deux fois | `AfficherEntete()` |
| 18 | Procédure avec paramètres | `Procédure Nom(p1 : type, p2 : type)`, appelée avec deux valeurs | `AfficherRecap(client, aPayer)` |
| 19 | Fonction | `Fonction Nom(p : type) : type`, `Retourner` dans un `Si … Sinon`, appelée dans une expression | `Remise(total)` : 10 % dès 100 € |
| 20 | Fonction avec tableau et variables locales | un tableau en paramètre, ses propres `Variables`, une boucle, `Retourner` | `QuantiteTotale(qte, n)` |
| 21 | Tests | `Algorithme Tester…` qui appelle la fonction de la leçon 19 avec des valeurs autour de son seuil, et `// attendu : …` | 99.99 → 0, 100 → 10, 150 → 15 |

## 3. Règles du code

**Déroulement**
- Chaque variable, procédure ou fonction est **déclarée dans la leçon qui l'utilise la première fois**, jamais après.
- Chaque variable **reçoit une valeur avant d'être utilisée**, dans sa leçon ou avant. *(Exception à corriger dans le sujet actuel : `total` sert dès les leçons 4 et 6, mais ne reçoit 0 qu'en leçon 8.)*
- À la fin de chaque leçon, le programme reste lisible et cohérent.

**Langage** : pseudo-code algorithmique français, de style Pascal.
- Mots-clés : `Algorithme`, `Variables`, `Début`, `Fin`, `Écrire`, `Lire`, `Si … Alors … Sinon … FinSi`, `TantQue … Faire … FinTantQue`, `Pour … ← … à … Faire … FinPour`, `Répéter … Jusqu'à`, `Procédure … FinProcédure`, `Fonction … FinFonction`, `Retourner`, `ET`, `OU`, `NON`, `Vrai`, `Faux`.
- Types : `chaîne`, `booléen`, `entier`, `réel`, `tableau[1..10] de réels`, `tableau[1..10] d'entiers` ; en paramètre, `tableau d'entiers`, sans bornes.
- `←` pour ranger une valeur, `=` pour comparer, et aussi `<`, `>`, `<=`, `>=`, `<>`.
- Un point dans les nombres (`4.90`), une virgule entre les éléments d'un `Écrire`, des guillemets droits pour les textes.
- `//` uniquement dans l'algorithme de test, pour le résultat attendu.

**Écriture**
- Noms de variables en un seul mot, sans accent, la première lettre en minuscule (`client`, `aPayer`, `quantite`, `iMax`) ; noms de procédures et de fonctions avec une majuscule (`AfficherEntete`, `Remise`, `QuantiteTotale`).
- Indentation de 4 espaces par niveau.
- Ordre du fichier : l'algorithme principal, puis les procédures, puis les fonctions, puis l'algorithme de test, séparés par une ligne vide.
- Pas de ligne de code trop longue : 72 caractères au plus.

**Choix pédagogiques à garder**
- Un `Si paye = Vrai` explicite, à côté d'un `Si trouve` sans `= Vrai`, pour opposer `=` et `←`.
- Des tests aux limites : juste sous le seuil, pile au seuil, au-dessus.
- Un même nom peut servir de paramètre et de variable (`total`, `montant`, `i`) : la fonction a les siens.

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
- Pour les conditions avec `ET` et `OU`, dire lequel compte : « l'un des deux suffit », « il faut les deux ».

## 5. Les paramètres du sujet

Pour changer de sujet, **c'est ce tableau qu'on remplace** ; tout le reste se garde.

| Paramètre | Sujet actuel |
|---|---|
| Situation | traiter une commande dans une boutique en ligne |
| Algorithme principal | `TraiterCommande` |
| Personne qui utilise le programme | un client (`client`, son nom), membre ou non (`membre`) |
| Valeur fixe de départ | frais de port : `port ← 4.90` |
| Nombre d'éléments saisis | `n` articles, de 1 à 10 |
| Ce qu'on saisit pour chaque élément | son prix (`montant`, réel) et sa quantité (`quantite`, entier) |
| Ce qu'on accumule | le total, `total ← total + montant * quantite` |
| Condition composée | membre ET total ≥ 50 € : port offert |
| Choix à redemander | livraison : 1 à domicile, 2 en point relais |
| Essais limités | paiement : 3 essais au plus (`paye`, `essais`) |
| Élément recherché | un article de plus de 100 € : livraison contre signature |
| Maximum cherché | l'article le plus cher : assurance transport |
| Tableaux | `prix` (réels) et `qte` (entiers), 10 cases |
| Procédure sans paramètre | `AfficherEntete` : « Boutique en ligne », « Service des commandes » |
| Procédure avec paramètres | `AfficherRecap(nom, montant)` : client et somme à payer |
| Fonction | `Remise(total)` : 10 % dès 100 €, sinon 0 |
| Fonction avec tableau | `QuantiteTotale(qte, n)` : le nombre d'objets à préparer |
| Algorithme de test | `TesterRemise` : 99.99 → 0, 100 → 10, 150 → 15 |
| Textes affichés | les questions et messages de la boutique (« Nom du client ? », « Commande validée »…) |

## 6. Changer de sujet, étape par étape

1. Choisir une situation de la vie courante où toutes les notions des 21 leçons ont un rôle **naturel** : une saisie à contrôler, un choix, un nombre d'essais limité, une liste d'éléments, une recherche, un maximum, un calcul avec un seuil.
2. Remplir à nouveau le tableau des paramètres (section 5), ligne par ligne.
3. Réécrire le code en gardant **les mêmes leçons, dans le même ordre**, et les règles du code (section 3).
4. Réécrire les étiquettes avec les modèles (section 4).
5. Vérifier qu'à la fin de chaque leçon, rien n'est utilisé avant d'être déclaré et d'avoir reçu une valeur.
