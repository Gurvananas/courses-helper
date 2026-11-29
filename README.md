# courses-helper

**Semainier des repas** : planning des repas de la semaine et liste de courses pour le Leclerc Drive.

La page `semainier.html` est publiée comme artifact Claude, avec une base de données partagée :
https://claude.ai/artifact/XYXAGeaxBwf9Xi8QSxgyqH

## Ce que fait l'app

- **Semaine** : vendredi → jeudi par défaut (réglable), midi (1) et soir (2), avec les mêmes codes que la note Android (V1, S2…).
  Un repas peut être « Ensemble », « Chacun » (un plat par personne), « Reste » d'un repas précédent ou « Aucun ».
- **Courses** : la liste se calcule à partir des ingrédients des plats, regroupée par rayon.
  On coche ce qui est dans le panier du drive. Un repas passe à ✓ quand tous ses ingrédients sont cochés.
  Chaque article a un bouton « Drive » (recherche dans votre magasin) ou « Produit » (lien vers le produit habituel).
- **Plats** : la bibliothèque des plats et de leurs ingrédients. Un plat sans ingrédients apparaît tel quel dans la liste.
- **Import / export** au format de la note Android (« V1 : Surgelés Gus - Plat Boune ☑️ »).

## Données (base partagée de l'artifact)

- `config/foyer` : prénoms, jour de début de semaine, modèle d'URL de recherche du drive (`{q}`), articles habituels.
- `plats/{id}` : `{ nom, ingredients: [{ nom, qte }], rienAAcheter }`.
- `ingredients/{slug}` : rayon et lien produit mémorisés pour un article.
- `semaines/{date du premier jour}` : `{ slots: { d0r1: {...} }, etat: { slug: "panier" | "maison" }, extras }`.
