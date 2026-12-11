## 1. Configuration problem

- Cause :

```html
<script src="https://cdn.tailwindcss.com">
```

- Fix : script removed in html

## 2. A class does not exist

- Cause : "text-primary-500" should be linked to a theme

```html
<p class="text-sm font-semibold uppercase tracking-widest text-primary-500">
  What you find inside
</p>
```

- Fix : "text-primary-500" replaced by "text-violet-300" to match the mockups

```html
<p class="text-sm font-semibold uppercase tracking-widest text-violet-300">
  What you find inside
</p>
```

## 3. Accessibility link broken

- Cause : no coherence between aria-labelledby="features-title" and h2

```html
<h2
  id="features-heading"
  class="mt-3 text-3xl font-bold text-white md:text-4xl"
></h2>
```

- Fix : h2 id replaced by features-title

```html
<h2
  id="features-title"
  class="mt-3 text-3xl font-bold text-white md:text-4xl"
></h2>
```

## 4. Layout broken on phone

- Cause : the grid layout was applying to all devices (3 columns)

```html
<div class="mt-14 grid grid-cols-3 gap-6"></div>
```

- Fix : 1 colonne for all except 3 columns starting from md (768px)

```html
<div class="mt-14 grid grid-cols-1 md:grid-cols-3 gap-6"></div>
```

## 5. Text modification

- Cause : "Discreet booths for discreet business, any night of the week." written instead of "No questions asked. Back booths, no records kept."

```html
<p class="mt-2 text-sm text-slate-400">
  Discreet booths for discreet business, any night of the week.
</p>
```

- Fix :

```html
<p class="mt-2 text-sm text-slate-400">
  No questions asked. Back booths, no records kept.
</p>
```

PROMPT for V2 of "What you find inside" block

Ajoute une feature avec 1 colonne (mobile-first) et 3 colonnes pour md (gap-4).

- Stack : HTML + Play CDN de Tailwind v4 (déjà chargé dans mon head donc pas besoin d’ajouter le script)
- Garde les sections id=XXX et Aria pour l’accessibilité
- Titres h3 et descriptif p de chaque card :

1. Titre : Live music nightly / Description : Sunset to sunrise, loud enough to drown out a bounty hunter.
2. Titre : Smugglers welcome / Description : No questions asked. Back booths, no records kept.
3. Titre : Droids: see house policy / Description : Limits on the floor. Power-down recommended.

- Prévoir un **`<article>`** par carte, avec une boîte d'icône arrondie, un **`<h3>`** et un paragraphe ;
- Ajoute une petite icône en lien avec le contexte de chaque card
- Chaque card a un aspect “dark glass”, une fine bordure claire, un flou, un léger effet de soulèvement au survol ;
- Utilise des couleurs issues uniquement de la palette Tailwind par défaut, puisque la page ne définit aucune couleur personnalisée ;
- Fais des modifications uniquement sur la section sélectionnée de **`index.html`**. Ne touche pas le reste du code.
- Prends en compte les problèmes que j’avais eu dans le code dans PROMPS.md
