# Modèle du sommaire

Le modèle est `modele-sommaire.html`. Il est vide exprès : on le copie, puis on le remplit.

Le sommaire rempli est `index.html`, dans le même dossier.

## Contenu

- Un bloc par chapitre, dans l'ordre du cours : le nom du chapitre, puis ses leçons.
- Une ligne par leçon : son numéro, son titre, et le lien vers sa page.
- Après les chapitres, une dernière ligne sans numéro ni nom de chapitre : « Types de définitions », vers `TYPES-DE-DEFINITIONS.md` (sa page sur GitHub).
- Rien d'autre : ni titre visible, ni texte d'introduction, ni icône.

## Code d'un chapitre

```html
<section>
  <h2>Structure fondamentale</h2>
  <ol>
    <li><a href="1-1-premier-flowchart/"><span class="n">1</span>Premier flowchart</a></li>
    <li><a href="1-2-declaration-flowchart-vertical/"><span class="n">2</span>Déclaration d'un flowchart vertical</a></li>
  </ol>
</section>
```

- Les blocs se placent dans `<main>`, après le titre caché.
- Le lien part du dossier `formation-flowchart/` : le nom du dossier de la leçon, suivi d'une barre oblique.
- Le numéro est celui de la leçon dans le cours, de 1 à 99.

## Apparence

- Fond noir OLED.
- Titres des leçons en blanc cassé ; numéros et noms de chapitre en gris.
- Une seule police, Inter ; les chiffres ont tous la même largeur, pour que les titres s'alignent.
- Une colonne de 640 px au plus, centrée.
- Survol, focus ou toucher : le texte de la ligne passe en violet clair.

## Téléphone

- Sous 600 px de large, chaque ligne fait au moins 44 px de haut, pour le doigt.
