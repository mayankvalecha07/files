# FoodieHub Restaurant — Day 1 Assignment

A static restaurant website built with plain HTML + CSS (Flexbox, Grid, hover states, media queries).

## Folder structure
```
foodiehub-restaurant/
├── index.html
├── style.css
├── README.md
└── images/
    ├── Margherita Pizza.avif
    ├── Classic Burger.avif
    ├── Indian Samosa.avif
    ├── Pasta.avif
    ├── chocolate cake.jpg
    ├── Donuts.webp
    ├── FoodieHub Restaurant.avif
    └── food.avif
```

## Before you upload
The `images/` folder is currently empty. Drop your own photos into it using the **exact filenames** listed above (case-sensitive) — `index.html` already points to those paths, so nothing else needs to change. If you'd rather use different filenames, just find-and-replace the `src="images/..."` paths in `index.html`.

## Uploading the raw code to GitHub
Run these commands from inside the `foodiehub-restaurant` folder:

```bash
git init
git add .
git commit -m "Day 1 Assignment: FoodieHub Restaurant"
git branch -M main
git remote add origin https://github.com/<your-username>/Day1-Assignment.git
git push -u origin main
```

If the repo already exists on GitHub with a commit in it (like your screenshot shows), pull first to avoid a conflict:
```bash
git remote add origin https://github.com/<your-username>/Day1-Assignment.git
git pull origin main --allow-unrelated-histories
git add .
git commit -m "Add index.html, style.css and images"
git push -u origin main
```
