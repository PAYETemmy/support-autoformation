# Règles des étiquettes du Hello World problématisé

Chaque morceau du code est caché sous une étiquette. L'étiquette porte une question (`q`) ; le morceau de code, révélé quand on la décolle, en est la réponse. Chaque morceau a aussi une explication (`e`), écrite dans les données de la page.

Ces règles valent pour toute nouvelle étiquette. Les exemples sont pris dans la page.

---

## 1. La question (`q`)

- **Elle décrit un besoin, pas l'objet, en langage courant ; l'explication nomme la solution technique.**
  *Exemple* : « Quel nom porte la sortie normale du texte, celle qu'on lit à l'écran ? », et non « Qu'est-ce que `cout` ? ».
- **Elle a du sens pour quelqu'un qui part de zéro.** Aucun mot technique : ni « flux », ni « fonction », ni « type », ni « instruction ».
- **Elle dit ce qu'est la réponse (un mot, un nom, un signe, un nombre, un texte, un fichier…) et précise assez son rôle pour qu'une seule réponse convienne.** Elle commence donc par « Quel mot… », « Quel signe… », « Quel nombre… », plutôt que par « Comment… » ou « Où… ». Pour vérifier : une fois l'étiquette décollée, aucune autre réponse ne doit convenir.
  *Exemple* : « Quel nombre veut dire, par convention, que tout s'est bien passé ? » (`0`), et non « Comment dire que tout s'est bien passé ? ».
- **Elle s'appuie sur les questions précédentes ; l'ensemble raconte un parcours.**
  *Exemple* : « Quel signe pousse le texte dans **cette sortie** ? » vient après `cout`.
- **Pour l'écrire, se demander : « Sans ce morceau de code, qu'est-ce qui manquerait ? »**, puis formuler la question que se poserait celui à qui ça manque, en précisant ce qu'est la réponse.
- **Une étiquette par morceau de code, même le plus petit** (`;`, `()`, `{`). Un morceau qui revient reçoit une question différente à chaque fois.
  *Exemple* : « Quel signe marque la fin d'un ordre donné à la machine ? », puis « Et quel signe, de nouveau, marque la fin de cet ordre-là ? ».
- **La question est courte** : une phrase, qui tient sur une étiquette.
- **Parfois, elle fait apparaître un second problème, moins évident.**
  *Exemple* : « Quel nom termine la ligne, et force le texte à s'afficher aussitôt ? » (`std::endl`).

## 2. L'explication (`e`)

- **Elle commence par le nom technique exact, puis dit ce qu'il fait**, souvent après deux-points. Pour un morceau qui agit, elle commence par le verbe.
  *Exemples* : « L'opérateur d'insertion : il pousse une valeur dans le flux. » ; « Quitte la fonction et renvoie une valeur… ».
- **Elle répond à la question de l'étiquette, à toutes ses parties.**
  *Exemple* : pour `std::endl`, le saut de ligne et le vidage du tampon.
- **C'est là, et seulement là, qu'arrive le vocabulaire technique** : directive, flux, espace de noms, tampon.
- **Elle relie la notion à ce programme** : « ici le système », « ce programme ne reçoit rien », « fin de main, fin du programme ».
- **Elle est courte** : une ou deux phrases.
- **Elle reste exacte et nuance ce qui n'est pas toujours vrai** : « relié en général au terminal », « par convention ».
- **Elle peut ajouter une précision utile** : une autre façon d'écrire (`(int argc, char* argv[])`), une convention (« l'omettre revient au même »), un détail concret (« 13 caractères »).
- **Quand un morceau revient, elle renvoie à la première fois et ne dit que ce qui est nouveau.**
  *Exemple* : « Le même point-virgule, qui termine cette fois l'instruction return. »
