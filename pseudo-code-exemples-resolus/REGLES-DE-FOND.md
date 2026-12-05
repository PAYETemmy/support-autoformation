# Règles de fond de l'étude de cas

Toutes les règles qui régissent le fond de l'étude de cas : ce qu'elle enseigne, comment le code est construit, comment les étiquettes le lisent. Chaque règle vaut pour n'importe quel sujet ; l'exemple qui la suit est pris dans le cas actuel, le traitement d'une commande en ligne (« l. 21 » renvoie à la ligne 21 de son code).

La mise en page (modes, couleurs, tailles…) relève des règles de style, en tête des pages et dans la section « Règles de style » du cours.

---

## 1. Le principe

- **Un seul cas, réel et complet**, qui couvre à lui seul tout le programme d'algorithmique débutant.
  *Exemple* : `TraiterCommande` suit une commande d'un bout à l'autre : le client, ses articles, la livraison, le paiement, l'entrepôt.
- **Un cas résolu** : le programme final est donné en entier ; l'apprenant le refait, il ne l'invente pas.
  *Exemple* : les 132 lignes du code existent dès la leçon 1.
- **Le programme grandit leçon après leçon.** Chaque ligne appartient à une seule leçon et se trouve d'emblée à sa place définitive ; les leçons suivantes s'insèrent autour.
  *Exemple* : la leçon 1 pose `Algorithme TraiterCommande`, `Début` et `Fin` (l. 1, 19, 92) ; la leçon 2 glisse `Variables` entre le nom et `Début` (l. 2), et `port ← 4.90` juste après `Début` (l. 21).
- **Une leçon, une notion, un critère de réussite.** Chaque leçon apporte une seule notion nouvelle et remplit un seul critère.
  *Exemple* : leçon 8, le cumul ; critère : « Un cumul donne la somme de toutes les valeurs » ; lignes : `total ← 0` et `total ← total + montant * quantite`.
- **Une leçon ne s'appuie que sur les précédentes.**
  *Exemple* : la leçon 13 affiche le tableau `prix`, rempli à la leçon 12.
- **Chaque notion répond à un besoin du cas**, qu'on peut dire avec la phrase type : « Afin de [but], tu [verbe] au moyen de [moyen], qui [critères déjà remplis], sauf que [critère non rempli], donc [nouvelle notion] ».
  *Exemple*, leçon 5 : « Afin de ne pas préparer un colis impayé, tu écris l'algorithme au moyen d'instructions et de calculs, qui s'exécutent l'un après l'autre, sauf que toutes les instructions s'exécutent toujours, même quand le paiement est refusé, donc tu places les instructions dans une condition. »
- **Des leçons courtes**, de 2 à 13 lignes.
  *Exemple* : la leçon 8 en compte 2, la leçon 14 en compte 13.

## 2. Les modules et les 21 leçons

Les leçons sont les mêmes pour tous les sujets, dans cet ordre, groupées en quatre modules.

| Module | Leçons | Ce qu'on sait faire à la fin |
|---|---|---|
| 1 · Les bases | 1 à 6 | écrire un algorithme qui lit, calcule, affiche et choisit |
| 2 · Les boucles | 7 à 11 | répéter un traitement, cumuler et garantir l'arrêt |
| 3 · Les tableaux | 12 à 16 | ranger, parcourir, chercher et comparer des listes de valeurs |
| 4 · Découper et vérifier | 17 à 21 | découper en procédures et fonctions, puis tester |

### Module 1 · Les bases

| Leçon | Critère de réussite | Ce que la leçon ajoute | Exemple dans le cas |
|---|---|---|---|
| 1 · La structure d'un algorithme | L'algorithme a un nom, un début et une fin | `Algorithme Nom`, `Début`, `Fin` | `Algorithme TraiterCommande` (l. 1, 19, 92) |
| 2 · Les variables | Chaque valeur utile est rangée dans une variable typée | `Variables`, une déclaration par type simple (`chaîne`, `booléen`, `réel`), une affectation d'une valeur fixe | `client : chaîne`, `membre : booléen`, `port : réel`, `port ← 4.90` (l. 2 à 5, 21) |
| 3 · Lire et écrire | Les valeurs viennent de l'extérieur et les résultats en sortent | une question et sa réponse (`Écrire`, `Lire`), un `Écrire` d'un texte et d'une variable, une question et un `Lire` d'un booléen | `Écrire("Nom du client ?")`, `Lire(client)`, `Écrire("Bonjour ", client)` (l. 22 à 26) |
| 4 · Les calculs | Les résultats se calculent dans l'algorithme | deux réels, une affectation par une expression | `aPayer ← total + port` (l. 6, 7, 50) |
| 5 · La condition | Chaque branche ne s'exécute que lorsque sa condition le permet | un booléen lu au clavier, `Si b = Vrai Alors … Sinon … FinSi`, un message par branche | `Si paye = Vrai Alors` … `Écrire("Commande validée")` … `Sinon` … `Écrire("Paiement refusé : commande annulée")` (l. 8, 76, 77, 84, 85, 89 à 91) |
| 6 · Les conditions composées | Une condition peut tester plusieurs critères | `Si a ET b Alors … FinSi`, sans `Sinon`, qui change une valeur | `Si membre ET total >= 50 Alors`, `port ← 0` (l. 47 à 49) |

### Module 2 · Les boucles

| Leçon | Critère de réussite | Ce que la leçon ajoute | Exemple dans le cas |
|---|---|---|---|
| 7 · La boucle Pour | Les instructions répétées ne s'écrivent qu'une fois | un entier `n` lu au clavier, `Pour i ← 1 à n Faire … FinPour` avec des saisies dedans | `Pour i ← 1 à n Faire`, `Lire(montant)`, `Lire(quantite)` (l. 9 à 12, 27, 28, 34 à 38, 42) |
| 8 · Le cumul | Un cumul donne la somme de toutes les valeurs | une variable mise à 0 avant la boucle, augmentée à chaque tour | `total ← 0`, `total ← total + montant * quantite` (l. 33, 39) |
| 9 · La boucle Tant que | Une boucle s'arrête quand sa condition le demande, sans nombre de tours connu | `TantQue n < min OU n > max Faire`, qui redemande la saisie de la leçon 7 | `TantQue n < 1 OU n > 10 Faire` (l. 29 à 32) |
| 10 · Répéter jusqu'à | Chaque saisie contrôlée n'est écrite qu'une fois | un choix numéroté, redemandé jusqu'à ce qu'il soit valide, puis affiché plus loin | `Jusqu'à livraison = 1 OU livraison = 2`, `Écrire("Livraison : ", livraison)` (l. 13, 43 à 46, 87) |
| 11 · Une boucle qui s'arrête | Toute boucle s'arrête | un compteur mis à 1, `TantQue NON b ET compteur < max Faire`, le compteur augmenté de 1 | `essais ← 1`, `TantQue NON paye ET essais < 3 Faire` (l. 14, 78 à 83) |

### Module 3 · Les tableaux

| Leçon | Critère de réussite | Ce que la leçon ajoute | Exemple dans le cas |
|---|---|---|---|
| 12 · Le tableau | Les valeurs de même nature tiennent dans un tableau | `tableau[1..N] de réels`, rempli dans la boucle de la leçon 7 | `prix : tableau[1..10] de réels`, `prix[i] ← montant` (l. 15, 40) |
| 13 · Parcourir un tableau | Chaque case remplie est traitée une fois, sans dépasser | une boucle `Pour i ← 1 à n` qui affiche chaque case | `Écrire("Article ", i, " : ", prix[i], " €")` (l. 52, 53, 55) |
| 14 · Chercher dans un tableau | Une recherche s'arrête dès qu'elle trouve et donne sa réponse | `i ← 1`, `trouve ← Faux`, `TantQue i <= n ET NON trouve`, `Si … Alors trouve ← Vrai Sinon i ← i + 1`, puis `Si trouve Alors` | `Si prix[i] > 100 Alors` … `Écrire("Livraison contre signature : article ", i)` (l. 16, 56 à 67) |
| 15 · Le maximum | Le maximum est juste, où qu'il soit | `iMax ← 1`, `Pour i ← 2 à n`, `Si t[i] > t[iMax] Alors iMax ← i`, puis le résultat affiché | `Écrire("Assurance transport : article ", iMax)` (l. 17, 68 à 74) |
| 16 · Des tableaux parallèles | Les données d'un même élément partagent le même indice | `tableau[1..N] d'entiers`, rempli dans la même boucle, utilisé avec le premier au même indice | `qte[i] ← quantite`, `prix[i] * qte[i]` (l. 18, 41, 54) |

### Module 4 · Découper et vérifier

| Leçon | Critère de réussite | Ce que la leçon ajoute | Exemple dans le cas |
|---|---|---|---|
| 17 · La procédure | Chaque traitement répété est écrit une fois et appelé par son nom | `Procédure Nom()` … `FinProcédure`, appelée deux fois | `AfficherEntete()` (l. 20, 86, 94 à 98) |
| 18 · Les paramètres | Un sous-programme travaille sur les valeurs qu'on lui donne | `Procédure Nom(p1 : type, p2 : type)`, appelée avec deux valeurs | `AfficherRecap(client, aPayer)` (l. 75, 100 à 104) |
| 19 · La fonction | Un calcul réutilisable renvoie son résultat | `Fonction Nom(p : type) : type`, `Retourner` dans un `Si … Sinon`, un appel dans une expression | `aPayer ← aPayer - Remise(total)`, `Retourner total * 0.10` (l. 51, 106 à 113) |
| 20 · Les variables locales | Chaque sous-programme se comprend seul | une fonction avec un tableau et sa taille en paramètres, ses propres `Variables`, une boucle, `Retourner` | `QuantiteTotale(qte, n)`, `somme ← somme + qte[i]` (l. 88, 115 à 125) |
| 21 · Tester un algorithme | Les résultats sont vérifiés sur un jeu d'essai, cas limites compris | `Algorithme TesterNom`, qui appelle la fonction de la leçon 19 et donne chaque fois le résultat attendu | `Écrire(Remise(100)) // attendu : 10` (l. 127 à 132) |

## 3. Le placement des lignes

- **Chaque ligne appartient à une seule leçon ; une ligne vide, à aucune.**
  *Exemple* : la ligne vide entre `Fin` et `Procédure AfficherEntete()` (l. 93).
- **Les lignes d'une leçon peuvent être dispersées**, chacune là où elle s'exécute.
  *Exemple* : la leçon 5 déclare `paye` (l. 8), pose la question du paiement (l. 76, 77) et place la condition à la fin (l. 84 à 91).
- **Chaque variable est déclarée dans la leçon qui l'utilise la première fois**, et les déclarations suivent l'ordre des leçons.
  *Exemple* : `client`, `membre`, `port` (leçon 2), puis `total`, `aPayer` (leçon 4), puis `paye` (leçon 5)… jusqu'à `qte` (leçon 16).
- **À la fin de chaque leçon, toute variable utilisée a déjà reçu une valeur**, dans cette leçon ou avant.
  *Exemple* : `trouve ← Faux` (l. 57) précède `TantQue i <= n ET NON trouve` (l. 58), dans la même leçon.
- **L'appel d'un sous-programme appartient à la leçon du sous-programme.**
  *Exemple* : `AfficherEntete()` (l. 20 et 86) est de la leçon 17, comme la procédure elle-même.
- **Chaque `Lire` est annoncé par un `Écrire` qui pose la question.**
  *Exemple* : `Écrire("Quantité ?")` puis `Lire(quantite)` (l. 37, 38).

## 4. Le code

- **Pseudo-code algorithmique français, de style Pascal.** Mots-clés : `Algorithme`, `Variables`, `Début`, `Fin`, `Écrire`, `Lire`, `Si … Alors … Sinon … FinSi`, `TantQue … Faire … FinTantQue`, `Pour … ← … à … Faire … FinPour`, `Répéter … Jusqu'à`, `Procédure … FinProcédure`, `Fonction … FinFonction`, `Retourner`, `ET`, `OU`, `NON`, `Vrai`, `Faux`.
  *Exemple* : `TantQue NON paye ET essais < 3 Faire` (l. 79).
- **Les mots-clés et les types gardent leurs accents ; les noms n'en ont pas.**
  *Exemple* : `quantite : entier`, `Procédure AfficherEntete()`.
- **Une déclaration par ligne**, sous la forme `nom : type`.
  *Exemple* : `n : entier` (l. 9).
- **Types** : `chaîne`, `booléen`, `entier`, `réel`, `tableau[1..N] de réels`, `tableau[1..N] d'entiers` ; en paramètre, un tableau n'a pas de bornes. N est le maximum accepté à la leçon 9.
  *Exemple* : `qte : tableau[1..10] d'entiers` (l. 18), mais `QuantiteTotale(qte : tableau d'entiers, n : entier)` (l. 115) ; `n > 10` est refusé (l. 29).
- **`←` range une valeur, `=` compare.** Autres signes : `<`, `>`, `<=`, `>=`, `+`, `-`, `*`.
  *Exemple* : `livraison = 1` (l. 46) compare ; `port ← 0` (l. 48) range.
- **Un booléen se teste une fois avec `= Vrai` (leçon 5), ensuite seul, ou avec `NON`.**
  *Exemple* : `Si paye = Vrai Alors` (l. 84), puis `Si trouve Alors` (l. 65) et `NON trouve` (l. 58).
- **Les nombres prennent un point ; un pourcentage s'écrit en décimal.**
  *Exemple* : `port ← 4.90` (l. 21), `total * 0.10` pour 10 % (l. 109).
- **Les textes** : guillemets droits ; une espace avant « ? » ; un booléen se demande avec « (Vrai ou Faux) », une saisie bornée avec ses bornes ; les choix sont numérotés ; un montant est suivi de « € ».
  *Exemple* : `Écrire("Nombre d'articles (de 1 à 10) ?")` (l. 27), `Écrire("Livraison : 1 à domicile, 2 en point relais ?")` (l. 44).
- **Dans `Écrire`, une virgule sépare les éléments** ; les espaces se mettent dans les textes.
  *Exemple* : `Écrire("Prix de l'article ", i, " ?")` (l. 35).
- **Noms** : variables en un seul mot, initiale minuscule, `i` pour l'indice, `n` pour le nombre d'éléments ; algorithmes et procédures en verbe et nom, fonctions au nom de ce qu'elles renvoient, avec une majuscule.
  *Exemple* : `aPayer`, `iMax` ; `TraiterCommande`, `AfficherRecap` ; `Remise`, `QuantiteTotale`.
- **Indentation de 4 espaces par niveau** ; `Variables`, `Début` et `Fin` restent à la marge.
  *Exemple* : `trouve ← Vrai` (l. 60), dans un `Si` lui-même dans un `TantQue`, est décalé de 12 espaces.
- **Un appel sans valeur garde ses parenthèses vides.**
  *Exemple* : `AfficherEntete()` (l. 20).
- **Un paramètre porte le nom de son rôle dans le sous-programme**, pas forcément celui de la valeur donnée ; il peut aussi porter le même nom.
  *Exemple* : `AfficherRecap(nom : chaîne, montant : réel)` est appelée avec `client` et `aPayer` (l. 75, 100) ; `Remise(total : réel)` est appelée avec `total` (l. 51, 106).
- **Une fonction rend son résultat par `Retourner`**, au besoin dans chaque branche.
  *Exemple* : `Retourner total * 0.10`, sinon `Retourner 0` (l. 109, 111).
- **Ordre du fichier** : l'algorithme principal, puis les procédures, puis les fonctions, chacune dans l'ordre des leçons, puis l'algorithme de test, séparés par une ligne vide.
  *Exemple* : `TraiterCommande`, `AfficherEntete`, `AfficherRecap`, `Remise`, `QuantiteTotale`, `TesterRemise`.
- **`//` ne sert que dans l'algorithme de test**, pour le résultat attendu.
  *Exemple* : `Écrire(Remise(99.99)) // attendu : 0` (l. 129).
- **72 caractères au plus par ligne de code.**
  *Exemple* : la plus longue, `Fonction QuantiteTotale(qte : tableau d'entiers, n : entier) : entier` (l. 115), en fait 70.

## 5. La justesse

- **Toute boucle s'arrête** : un `Pour` a ses bornes, un `TantQue` de saisie attend une bonne réponse, une boucle d'essais a son compteur.
  *Exemple* : `TantQue NON paye ET essais < 3 Faire` s'arrête au plus tard au troisième essai (l. 79).
- **Un parcours s'arrête à la dernière case remplie**, pas à la taille du tableau.
  *Exemple* : `Pour i ← 1 à n Faire` (l. 52), et non jusqu'à 10.
- **Une recherche s'arrête dès qu'elle trouve, puis dit si elle a trouvé.**
  *Exemple* : `NON trouve` dans la condition (l. 58), puis `Si trouve Alors` (l. 65).
- **Le maximum part de la première case.**
  *Exemple* : `iMax ← 1`, puis `Pour i ← 2 à n Faire` (l. 68, 69).
- **Les données d'un même élément sont rangées au même indice, dans la même boucle.**
  *Exemple* : `prix[i] ← montant` et `qte[i] ← quantite` (l. 40, 41).
- **Un seuil se lit exactement** : « dès » ou « à partir de » s'écrit `>=`, « plus de » s'écrit `>`.
  *Exemple* : port offert dès 50 € : `total >= 50` (l. 47) ; signature pour plus de 100 € : `prix[i] > 100` (l. 59).
- **Le jeu d'essai encadre le seuil** : une valeur juste en dessous, une pile dessus, une au-dessus.
  *Exemple* : `Remise(99.99)`, `Remise(100)`, `Remise(150)` ; attendus : 0, 10, 15 (l. 129 à 131).

## 6. Les étiquettes

### Règles générales

- **Elles lisent le code comme on le lirait dans sa tête**, élément par élément, dans l'ordre, `Début` et `Fin` compris : au présent, sur un ton neutre, sans récit ni avis.
  *Exemple* : « aPayer reçoit la valeur de total, plus celle de port » (l. 50), et non « On ajoute les frais de port ».
- **Une à trois étiquettes par ligne de code.**
  *Exemple* : une pour `Fin` (l. 92), trois pour `Pour i ← 1 à n Faire` (l. 34).
- **72 caractères au plus par étiquette** ; une phrase plus longue continue sur l'étiquette suivante, après une virgule ou un deux-points.
  *Exemple* (l. 53) : « On affiche « Article », la valeur de i, « : », » puis « puis la valeur de la case i du tableau prix, et « € » ».
- **Pas de point final. Une majuscule au début**, sauf quand l'étiquette continue la phrase précédente ou commence par un nom, écrit tel quel.
  *Exemple* : « port reçoit la valeur 4.90 » (l. 21).
- **Les noms s'écrivent tels quels. Un texte affiché se cite entre « » quand il faut le distinguer** : la première fois qu'un texte est suivi d'une valeur, ou quand la ligne mêle plusieurs textes et valeurs ; sinon, on dit « le texte entre guillemets ».
  *Exemple* : « On affiche le texte « Bonjour », puis la valeur de client » (l. 24) ; plus loin : « On affiche le texte entre guillemets, puis la valeur de i » (l. 66).
- **La première fois qu'une notion apparaît, dans l'ordre des leçons, la lecture est complète et une explication s'ajoute ; ensuite, la lecture est courte.**
  *Exemple* : le premier `Pour` a trois étiquettes (l. 34), le suivant une seule : « Pour i allant de 1 à n, on exécute les lignes suivantes, jusqu'à FinPour » (l. 52).
- **Les mots de la notion sont mis en avant, là où chacun paraît pour la première fois** dans l'ordre des leçons : algorithme, instruction, variable, type, chaîne, booléen, réel, entier, condition, boucle, tableau, procédure, appel, paramètre, fonction, locale, commentaire. Ils tremblent dans la page.
  *Exemple* : « variables » dans « Ici commence la liste des variables, jusqu'à Début » (l. 2), « condition » dans « Sinon, si la condition est fausse, on exécute les lignes suivantes » (l. 89).
- **Une condition simple se lit en une phrase ; une condition avec `ET`, `OU` ou `NON` en trois temps** : l'annonce, la condition en mots, ce qu'on exécute. La première fois, on dit si les deux comptent.
  *Exemple* : « Si trouve vaut Vrai, alors on exécute la ligne suivante » (l. 65) ; mais l. 47 : « Si la condition qui suit est vraie : » / « membre vaut Vrai et total est supérieur ou égal à 50 : il faut les deux, » / « alors on exécute les lignes suivantes, jusqu'à FinSi ».

### Les signes en mots

| Code | En mots | Exemple |
|---|---|---|
| `<` / `>` | est plus petit que / est plus grand que | « n est plus petit que 1 » (l. 29) |
| `<=` / `>=` | est inférieur ou égal à / est supérieur ou égal à | « i est inférieur ou égal à n » (l. 58) |
| `=` | est égal à | « livraison est égal à 1 » (l. 46) |
| `ET` | et ; la première fois : « il faut les deux » | l. 47 |
| `OU` | ou ; la première fois : « l'un des deux suffit » | l. 29 |
| `b` (booléen) / `NON b` | b vaut Vrai / b ne vaut pas Vrai | « trouve ne vaut pas Vrai » (l. 58) |
| `+` / `-` / `*` | plus / moins / multiplié par | « montant multiplié par quantite » (l. 39) |
| `t[i]` | la case i du tableau t ; ensuite, la case i de t | « la case i de prix » (l. 70) |

### Les modèles

Les « · » séparent les étiquettes d'une même ligne.

| Élément | Étiquettes | Exemple |
|---|---|---|
| `Algorithme X` | La suite du code est un algorithme, dont le nom suit · Son nom : X, en un seul mot ; ensuite : … dont le nom suit : X | l. 1 ; l. 127 |
| `Variables` | Ici commence la liste des variables, jusqu'à Début · Une variable est une case nommée, où l'algorithme range une valeur | l. 2 |
| `Variables` d'un sous-programme | Ici commence la liste de ses variables à elle, jusqu'à Début · Elles n'existent que dans la fonction : on les dit locales | l. 116 |
| Déclaration | Une variable nommée X, de type T ; pour le premier de chaque type : « : elle contient du texte », « : elle vaut Vrai ou Faux », « : un nombre à virgule », « : un nombre sans virgule » | l. 3, 4, 5, 9 |
| Tableau | Une variable nommée X, de type tableau : une suite de cases · Ses cases sont numérotées de 1 à N · Chacune contient un T ; ensuite : … de type tableau, aux cases numérotées de 1 à N · Chacune contient un T | l. 15 ; l. 18 |
| Variable locale déjà nommée ailleurs | …, distincte du X de l'algorithme | l. 117 |
| `Début` | Ici commencent les instructions, exécutées de haut en bas ; dans un sous-programme : … de la procédure, … de la fonction ; dans le test : Ici commencent ses instructions | l. 19, 95, 107, 128 |
| `X ← V` | X reçoit la valeur V ; d'une variable : X reçoit la valeur de Y | l. 21 ; l. 71 |
| `X ← A + B` | X reçoit la valeur de A, plus celle de B | l. 50 |
| `X ← X + …` | X reçoit sa propre valeur, plus … ; pour + 1 : X reçoit sa propre valeur plus 1 : X augmente de 1 | l. 39 ; l. 62 |
| `T[i] ← V` | La case numéro i du tableau T reçoit la valeur de V | l. 40 |
| `Écrire("…")` | On affiche le texte entre guillemets, tel quel | l. 22 |
| `Écrire("…", X, "…")` | On affiche le texte « … », la valeur de X, puis « … » | l. 35 |
| `Lire(X)` | On attend une valeur tapée au clavier, et X la reçoit ; pour un nombre : On attend un nombre tapé au clavier, et X le reçoit ; dans une boucle qui redemande : On attend un nouveau nombre (une nouvelle valeur)… | l. 23 ; l. 28 ; l. 31 |
| `Si` simple | Si [condition], alors on exécute la ligne suivante (les lignes suivantes, jusqu'à FinSi ou Sinon) | l. 65, 108 |
| `Si` composé | Si la condition qui suit est vraie : · [condition en mots], · alors on exécute les lignes suivantes, jusqu'à FinSi | l. 47 |
| `Sinon` | Sinon, si la condition est fausse, on exécute la ligne suivante (les lignes suivantes) ; dans une fonction : Sinon, on exécute plutôt la ligne suivante | l. 61, 89 ; l. 110 |
| `FinSi` | Fin du Si ; la première fois : Fin du Si : la suite s'exécute dans tous les cas | l. 49 ; l. 91 |
| `TantQue` | Tant que la condition qui suit est vraie : · [condition en mots], · on répète les lignes suivantes, jusqu'à FinTantQue | l. 29 |
| `FinTantQue` | Fin des lignes à répéter : on remonte tester la condition | l. 32 |
| `Pour`, la première fois | Pour i allant de 1 à n : · i reçoit 1, puis 2, puis 3, et ainsi de suite jusqu'à n, · et pour chaque valeur, on exécute les lignes suivantes, jusqu'à FinPour | l. 34 |
| `Pour`, ensuite | Pour i allant de A à B, on exécute les lignes suivantes, jusqu'à FinPour | l. 52, 69 |
| `FinPour` | Fin des lignes à répéter : on recommence avec la valeur suivante de i ; la première fois, en plus : Après la valeur n, la boucle s'arrête | l. 42 |
| `Répéter` / `Jusqu'à` | On exécute les lignes suivantes, jusqu'à la ligne Jusqu'à · Puis on recommence, jusqu'à ce que la condition qui suit soit vraie : · [condition en mots] | l. 43, 46 |
| Appel de procédure | On exécute la procédure X, écrite plus bas · Ses parenthèses vides : on ne lui donne aucune valeur ; ensuite : On exécute de nouveau la procédure X | l. 20 ; l. 86 |
| Appel avec valeurs | On exécute la procédure X, en lui donnant deux valeurs : · celle de A, puis celle de B, dans cet ordre | l. 75 |
| Appel de fonction | … le résultat de F(a) · F(a) : on exécute la fonction F, en lui donnant a · L'appel est remplacé par le résultat qu'elle renvoie | l. 51 |
| `Procédure X()` | La suite du code est une procédure : un petit algorithme à part, · qu'on exécute en l'appelant par son nom : X · Ses parenthèses vides : elle ne reçoit aucune valeur | l. 94 |
| `Procédure X(p, q)` | La suite du code est une procédure, dont le nom suit : X · Ses paramètres : p, de type T, et q, de type U · À l'appel, ils reçoivent les valeurs données, dans le même ordre | l. 100 |
| `Fonction X(p) : T` | La suite du code est une fonction : une procédure qui renvoie une valeur · Son nom : X ; son paramètre : p, de type U · Après les parenthèses, « : T » : elle renvoie une valeur de type T | l. 106 |
| `Retourner V` | On renvoie V, et la fonction s'arrête | l. 109, 124 |
| `FinProcédure` | Ici la procédure s'arrête ; on reprend juste après son appel | l. 98 |
| `FinFonction` | Ici se termine le code de la fonction | l. 113 |
| Ligne de test | On affiche le résultat de la fonction F, à qui on donne v · Après //, un commentaire : le résultat attendu, ici r ; ensuite : On affiche le résultat de F, à qui on donne v ; attendu : r | l. 129 ; l. 130 |
| `Fin` | Ici l'algorithme s'arrête | l. 92 |

### Les explications de la première fois

Elles s'ajoutent à la lecture, une seule fois, là où la notion paraît pour la première fois dans l'ordre des leçons.

| Leçon | Notion | Explication | Ligne |
|---|---|---|---|
| 2 | Variable | Une variable est une case nommée, où l'algorithme range une valeur | l. 2 |
| 2 | Nombre à virgule | Dans un nombre, le point remplace la virgule | l. 21 |
| 3 | Plusieurs éléments affichés | La virgule sépare les éléments affichés, l'un après l'autre | l. 24 |
| 5 | Comparaison | le signe = compare deux valeurs, sans rien ranger, à la différence de ← | l. 84 |
| 5 | Fin d'un Si | Fin du Si : la suite s'exécute dans tous les cas | l. 91 |
| 7 | Fin d'une boucle Pour | Après la valeur n, la boucle s'arrête | l. 42 |
| 8 | Priorité des calculs | La multiplication, notée *, se calcule avant l'addition | l. 39 |
| 17 | Appel sans valeur | Ses parenthèses vides : on ne lui donne aucune valeur | l. 20 |
| 18 | Paramètres | À l'appel, ils reçoivent les valeurs données, dans le même ordre | l. 100 |
| 19 | Appel de fonction | L'appel est remplacé par le résultat qu'elle renvoie | l. 51 |
| 19 | Type renvoyé | Après les parenthèses, « : réel » : elle renvoie une valeur de type réel | l. 106 |
| 20 | Variables locales | Elles n'existent que dans la fonction : on les dit locales | l. 116 |
| 21 | Commentaire | Après //, un commentaire : le résultat attendu, ici 0 | l. 129 |

## 7. Les paramètres d'un sujet

Ce sont les seules choses à choisir pour un nouveau sujet ; tout le reste se garde.

| Paramètre | Ce qu'il faut choisir | Leçons | Dans le cas actuel |
|---|---|---|---|
| Situation | une situation de la vie courante où le programme rend un service concret, du début à la fin | toutes | une commande dans une boutique en ligne |
| Nom de l'algorithme | un verbe et un nom, en un seul mot | 1 | `TraiterCommande` |
| Utilisateur | son nom (une chaîne) et une qualité qu'il a ou non (un booléen) | 2, 3 | `client`, `membre` |
| Valeur fixe | un réel fixé au départ, que la condition composée peut changer | 2, 6 | `port ← 4.90` |
| Calcul | la somme due, à partir d'un total et de la valeur fixe | 4 | `aPayer ← total + port` |
| Décision | une confirmation oui ou non, et un message pour chaque cas | 5 | `paye` : « Commande validée » ou « Paiement refusé : commande annulée » |
| Condition composée | la qualité de l'utilisateur ET un seuil sur le total | 6 | `membre ET total >= 50` : port offert |
| Éléments saisis | ce que l'on compte, de 1 à N, et pour chacun un réel et un entier | 7, 9 | de 1 à 10 articles, chacun avec `montant` et `quantite` |
| Accumulation | ce qu'on additionne à chaque tour | 8 | `total ← total + montant * quantite` |
| Choix à redemander | deux options ou plus, numérotées | 10 | `livraison` : 1 à domicile, 2 en point relais |
| Essais limités | ce qu'on retente, et combien de fois au plus | 11 | le paiement, 3 essais |
| Tableaux | deux listes de N cases, l'une de réels, l'autre d'entiers | 12, 16 | `prix`, `qte` |
| Élément recherché | un critère, et ce qu'il entraîne pour le premier élément qui le remplit | 14 | un article à plus de 100 € : livraison contre signature |
| Maximum | ce qu'entraîne l'élément le plus grand | 15 | l'article le plus cher : assurance transport |
| Procédure sans paramètre | un en-tête fixe | 17 | `AfficherEntete` : « Boutique en ligne », « Service des commandes » |
| Procédure avec paramètres | un récapitulatif de deux valeurs | 18 | `AfficherRecap(nom, montant)` |
| Fonction | un calcul à seuil, qui renvoie une valeur au-dessus du seuil et une autre en dessous | 19 | `Remise(total)` : 10 % dès 100 €, sinon 0 |
| Fonction avec tableau | une synthèse du tableau d'entiers | 20 | `QuantiteTotale(qte, n)` : les objets à préparer |
| Valeurs de test | juste sous le seuil, pile dessus, au-dessus | 21 | 99.99, 100, 150 |
| Textes affichés | les questions et les messages, courts et polis | toutes | « Nom du client ? », « Entre 1 et 10, s'il vous plaît » |

## 8. Changer de sujet, étape par étape

1. Choisir une situation où chaque paramètre de la section 7 trouve un rôle naturel, et vérifier pour chaque leçon la phrase type (section 1).
2. Fixer chaque paramètre.
3. Écrire le code en suivant les 21 leçons dans l'ordre (section 2), les règles de placement (section 3), du code (section 4) et de justesse (section 5).
4. Écrire les étiquettes avec les modèles et les explications de la première fois (section 6).
5. Vérifier qu'à la fin de chaque leçon, rien n'est utilisé avant d'être déclaré et d'avoir reçu une valeur.
