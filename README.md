# Shikhar Bhandari — Art Portfolio

A 3D walk-through museum built with three.js: `index.html` plus `images/artist.jpg`, `images/full` (large, 2000px) and `images/thumb` (grid, 800px).

## Deploy on Render

1. Put this `portfolio-site` folder in a GitHub repository (it can be the repository's root).
2. On render.com, choose **New → Blueprint**, pick the repository, and Render reads `render.yaml`.
   Or choose **New → Static Site**, leave the build command empty and set the publish directory to `.`.
3. Render gives you a free `*.onrender.com` address.

## Adding or editing artwork

Each artwork is one line in the `ART` list near the bottom of `index.html`:

```
["slug","Title","Medium","category","Description"]
```

Put `slug.jpg` in both `images/full` and `images/thumb`. Categories: horror, manga, portrait, myth, concept, figure, color, sculpture.


## Rooms
The five curated rooms are defined in `COLLECTIONS` in index.html. Each artwork belongs to exactly one room; the museum hangs them in room order.
