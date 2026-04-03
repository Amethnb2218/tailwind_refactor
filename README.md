# FULLSTACK_PORTFOLIO

Application web statique de gestion de portfolio, refactorisée de HTML/CSS classique vers Tailwind CSS.

## 1) Presentation de Tailwind

Tailwind CSS est un framework utility-first qui permet de styler directement dans les classes HTML.
Au lieu d'ecrire beaucoup de CSS personnalise, on compose l'interface avec des utilitaires: couleurs, spacing, typo, responsive, etc.

## 2) Mise en place de l'environnement de developpement

Dans ce projet demo, Tailwind est integre via CDN:

- Script CDN: https://cdn.tailwindcss.com
- Configuration locale via objet `tailwind.config` dans chaque page HTML
- Polices Google Fonts pour une typographie plus expressive

### Etapes pour debutant

1. Ouvrir une page HTML du projet.
2. Verifier la presence du script CDN Tailwind dans la balise `<head>`.
3. Verifier la configuration `tailwind.config` (couleurs, typo, ombres).
4. Modifier une classe utilitaire directement dans le HTML (ex: `text-steel` -> `text-sky-700`).
5. Recharger la page et observer la difference.

## 3) Concepts utilises

### a) Couleurs

- Palette personnalisee (`navy`, `steel`, `amber`, `mist`) via `tailwind.config`
- Couleurs semantiques pour header, navigation, boutons, cartes

### b) Typographie

- Familles `Manrope` (corps) et `Space Grotesk` (titres)
- Gestion de la hierarchie avec `font-bold`, `font-extrabold`, `text-sm` a `text-5xl`

### c) Arriere-plan

- Gradients lineaires sur header/footer
- Radial gradients decoratifs en fond de page

### d) Dimensionnement

- Largeurs fluides: `max-w-6xl`, `max-w-4xl`
- Hauteur mini page: `min-h-screen`

### e) Bordures

- Bordures de separation et cartes: `border`, `border-slate-200`, `rounded-2xl`

### f) Espacement

- Espacement vertical/horizontal standardise avec `px-*`, `py-*`, `mt-*`, `space-y-*`

### g) Modificateurs

- Etats interactifs avec `hover:*`, `focus:*`
- Transparence et effets visuels avec `/90`, `/20`, etc.

### h) Boites flexibles

- Navigation en `flex`, `flex-wrap`, `justify-center`, `gap-*`

### i) Responsive design

- Breakpoints utilises: `md:*`, `lg:*`, `sm:*`
- Cartes projets en grille responsive

### j) Personnalisation

- Extension du theme Tailwind dans chaque page
- Tokens couleurs, polices et ombres adaptes au projet

## 4) References

- Tailwind CSS docs: https://tailwindcss.com/docs
- Tailwind responsive design: https://tailwindcss.com/docs/responsive-design
- Tailwind customization: https://tailwindcss.com/docs/configuration
- Google Fonts: https://fonts.google.com/

## 5) Demo

La demo montre la refactorisation complete des pages existantes:

- [index.html](index.html)
- [lister-projets.html](lister-projets.html)
- [detailler-projet.html](detailler-projet.html)
- [ajouter-projet.html](ajouter-projet.html)

Le fichier [styles.css](styles.css) est conserve comme historique CSS initial, mais les pages refactorisees utilisent principalement Tailwind.

## Historique pedagogique des commits

Les commits ont ete volontairement decoupes par theme pour faciliter l'apprentissage:

1. Migration de base vers Tailwind CDN
2. Couleurs
3. Typographie
4. Arriere-plan
5. Dimensionnement et espacement
6. Bordures + modificateurs (hover/focus)
7. Responsive design

## Pages prévues
- index.html (présentation et concepts HTML/CSS + références)
- lister-projets.html
- detailler-projet.html
- ajouter-projet.html

## Contraintes
- Uniquement HTML et CSS
- Template commun (entête, navigation, pied de page)
