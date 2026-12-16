# tantie-jeanine

Maquette de refonte du site du restaurant **Le Charbon Chez Jeanine** (Marcory et Riviera Bonoumin, Abidjan). C'est une seule page, `index.html`, sans outil de compilation.

## Modifier la carte

La carte complète est lue dans `carte-modele.csv`. Il n'y a pas de code à toucher.

- Ouvrez le fichier avec Excel, Google Sheets ou LibreOffice. Gardez les colonnes `Catégorie, Nom, Description, Prix, Disponible`.
- **Ajouter un plat** : ajoutez une ligne. Les plats s'affichent dans l'ordre du fichier, et les catégories apparaissent dans l'ordre de leur première ligne.
- **Masquer un plat** pour un temps : mettez `non` dans la colonne `Disponible`.
- **Prix** : vous pouvez écrire du texte libre (`6 000 FCFA`, `dès 2 500 FCFA`, `3 500 / 7 000 FCFA`). Si la case est vide, aucun prix ne s'affiche.
- Enregistrez au format CSV. La virgule et le point-virgule (le format d'Excel en français) sont acceptés.

Une copie de la carte est aussi intégrée dans `index.html` (balise `<script id="csv0">`). Elle sert quand le fichier CSV ne peut pas être lu, par exemple si on ouvre la page en double-cliquant dessus. Une fois le site en ligne, c'est toujours le CSV qui fait foi. Pensez à recopier le CSV dans cette balise de temps en temps, pour que la copie de secours reste à jour.

## Photos

Les photos du restaurant sont dans `img/jeanine/`, au format WebP. `og.jpg` est l'image qui apparaît quand on partage le lien sur WhatsApp ou Facebook. Une fois le site en ligne, remplacez dans `index.html` le chemin `img/jeanine/og.jpg` de la balise `og:image` par l'adresse complète (`https://…/img/jeanine/og.jpg`), car ces services exigent une adresse absolue.

## Mettre en ligne

Le dossier peut être publié tel quel sur GitHub Pages, Netlify ou n'importe quel hébergement statique.
