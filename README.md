# 🌐 Séance — Révision HTML/CSS + CSS Diner
### ⏱️ Durée : 3 heures

---

## 📅 Plan de la séance

| Durée | Partie | Contenu |
|-------|--------|---------|
| 30 min | 🔁 Révision rapide | Quiz oral + questions |
| 45 min | 🧱 Nouveaux trucs CSS | 4 notions nouvelles avec pratique |
| 15 min | ☕ Pause | — |
| 30 min | 🎯 Mini projet | Il code une page de A à Z |
| 15 min | 🎮 Intro CSS Diner | Expliquer comment ça marche |
| 45 min | 🥗 CSS Diner | Niveaux 1 à 20 |
| 20 min | 🏆 Défi final | Niveaux 21 à 32 |

---

---

# 🔁 PARTIE 1 — Révision rapide *(30 min)*

> Tu poses les questions à voix haute. Il répond sans regarder ses notes.  
> Si il bloque → il cherche dans son mémo → tu expliques.

---

## Questions orales

**HTML :**
- C'est quoi la différence entre `<h1>` et `<h2>` ?
- Comment on fait une liste ?
- C'est quoi une balise `<div>` ?
- C'est quoi `class="..."` ?

**CSS :**
- Comment on change la couleur du texte ?
- Comment on change la couleur du fond ?
- Comment on centre le texte ?
- C'est quoi `font-size` ?
- C'est quoi `padding` ?
- C'est quoi `border-radius` ?

---

## Mini exo éclair *(10 min)*

> Ouvre VS Code → crée `revision.html` → code ça de mémoire :

```
- Un gros titre avec ton prénom
- Un paragraphe avec ta phrase préférée
- Une liste de 3 choses que tu aimes
- Le fond de la page en bleu foncé
- Le texte en blanc
- Le titre en jaune et centré
```

### ✅ Correction attendue

```html
<style>
  body {
    background-color: #1a1a2e;
    color: white;
    font-family: Arial;
    text-align: center;
    padding: 30px;
  }
  h1 {
    color: gold;
    font-size: 48px;
  }
</style>

<h1>Mon Prénom</h1>
<p>Ma phrase préférée.</p>
<ul>
  <li>Chose 1</li>
  <li>Chose 2</li>
  <li>Chose 3</li>
</ul>
```

---

---

# 🧱 PARTIE 2 — Nouveaux trucs CSS *(45 min)*

> 4 notions nouvelles. Chacune = explication + code + il teste.

---

## 🆕 Notion 1 — `margin` (espace extérieur)

### Explication
> `padding` = espace **à l'intérieur** d'une boîte  
> `margin` = espace **à l'extérieur** d'une boîte — entre les éléments

```
┌─────────────────┐
│    margin       │  ← espace dehors
│  ┌───────────┐  │
│  │  padding  │  │  ← espace dedans
│  │  CONTENU  │  │
│  └───────────┘  │
└─────────────────┘
```

### À taper dans VS Code

```html
<style>
  .boite {
    background-color: lightblue;
    padding: 20px;
    margin: 30px;
    border-radius: 10px;
  }
</style>

<div class="boite">Boite 1</div>
<div class="boite">Boite 2</div>
<div class="boite">Boite 3</div>
```

### ✋ À toi !
> Change `margin: 30px` en `margin: 5px` → que se passe-t-il ?  
> Puis essaie `margin: 80px`.

---

## 🆕 Notion 2 — `box-shadow` (ombre)

### Explication
> `box-shadow` ajoute une **ombre** sous une boîte.  
> C'est ce qui donne l'effet "carte" ou "bouton 3D".

```css
box-shadow: 5px 5px 15px black;
/*          ↑    ↑    ↑
          droite bas  flou        */
```

### À taper dans VS Code

```html
<style>
  .carte {
    background-color: white;
    padding: 30px;
    border-radius: 15px;
    margin: 40px auto;
    width: 250px;
    text-align: center;
    box-shadow: 5px 5px 20px gray;
  }
</style>

<div class="carte">
  <h2>Ma carte avec ombre</h2>
  <p>C'est stylé non ?</p>
</div>
```

### ✋ À toi !
> Remplace `gray` par `blue`, puis par `gold`.  
> Change `20px` en `50px` → l'ombre devient énorme !

---

## 🆕 Notion 3 — `transition` (animation douce)

### Explication
> `transition` fait que les changements se font **en douceur**  
> au lieu d'être instantanés.  
> On l'utilise souvent avec `:hover` (quand la souris passe dessus).

### À taper dans VS Code

```html
<style>
  .bouton {
    background-color: #e74c3c;
    color: white;
    font-size: 20px;
    padding: 15px 30px;
    border-radius: 10px;
    display: inline-block;
    transition: background-color 0.3s;
  }

  .bouton:hover {
    background-color: #c0392b;
  }
</style>

<div class="bouton">Passe ta souris ici !</div>
```

### ✋ À toi !
> Change `0.3s` en `1s` → l'animation devient lente !  
> Essaie d'ajouter aussi dans `:hover` : `font-size: 24px;`  
> Puis ajoute `font-size 0.3s` dans la transition.

---

## 🆕 Notion 4 — `:hover` (effet souris)

### Explication
> `:hover` = "quand la souris est dessus".  
> On peut changer **n'importe quelle propriété CSS** au survol.

### À taper dans VS Code

```html
<style>
  body {
    font-family: Arial;
    padding: 30px;
  }

  .carte {
    background-color: #f0f0f0;
    padding: 20px;
    border-radius: 12px;
    margin: 10px;
    width: 200px;
    display: inline-block;
    text-align: center;
    transition: background-color 0.3s, transform 0.3s;
  }

  .carte:hover {
    background-color: #f9ca24;
    transform: scale(1.1);
  }
</style>

<div class="carte">🎮 Jeux vidéo</div>
<div class="carte">🎵 Musique</div>
<div class="carte">⚽ Foot</div>
```

### ✋ À toi !
> Change les emojis et les textes par tes 3 choses préférées !  
> Essaie `transform: scale(1.3)` pour un effet encore plus grand.

---

---

# ☕ PAUSE *(15 min)*

---

---

# 🎯 PARTIE 3 — Mini projet : Ma page de profil *(30 min)*

> Il code **tout seul** une page de profil.  
> Tu es là si il bloque, mais tu ne codes pas à sa place.

---

## La consigne

```
Crée un fichier  profil.html  dans VS Code.

Ta page doit avoir :

✅ Ton nom en gros titre centré
✅ Un emoji qui te représente (grand, genre 80px)
✅ Une courte description de toi en <p>
✅ Une liste de tes 3 passions
✅ Une liste de tes 3 super-pouvoirs imaginaires
✅ Un fond sombre et texte clair
✅ Au moins UNE ombre (box-shadow)
✅ Au moins UN effet hover
```

---

## ✅ Exemple de résultat (à montrer à la fin seulement)

```html
<style>
  body {
    background-color: #2d3436;
    color: white;
    font-family: Arial;
    text-align: center;
    padding: 40px;
  }
  h1 { color: #f9ca24; font-size: 48px; }
  h2 { color: #fd79a8; }
  .emoji { font-size: 80px; }
  .carte {
    background-color: #636e72;
    border-radius: 16px;
    padding: 20px;
    max-width: 400px;
    margin: 20px auto;
    box-shadow: 4px 4px 20px black;
    transition: transform 0.3s;
  }
  .carte:hover { transform: scale(1.03); }
  ul { list-style: none; padding: 0; font-size: 18px; }
  li { margin: 8px 0; }
</style>

<h1>Super Ali</h1>
<div class="emoji">🦸</div>
<p>Développeur, explorateur, génie du code.</p>

<div class="carte">
  <h2>Mes passions</h2>
  <ul>
    <li>🎮 Jeux vidéo</li>
    <li>🐉 Pokémon</li>
    <li>💻 Coder</li>
  </ul>
</div>

<div class="carte">
  <h2>Mes super-pouvoirs</h2>
  <ul>
    <li>⚡ Coder en 2 secondes</li>
    <li>👻 Devenir invisible</li>
    <li>🧠 Tout retenir</li>
  </ul>
</div>
```

---

---

# 🎮 PARTIE 4 — CSS Diner *(1h)*

## 🔗 Ouvre ce lien : [https://flukeout.github.io](https://flukeout.github.io)

---

## C'est quoi CSS Diner ?

> Un **jeu** où tu dois écrire du CSS pour sélectionner des assiettes et des boîtes.  
> À chaque niveau, tu dois trouver quels éléments sont visés.  
> C'est comme un escape game... avec du code ! 🎯

---

## Avant de commencer — explication rapide *(5 min)*

> En CSS, on peut cibler les éléments HTML de plusieurs façons :

```css
/* Par balise */
p { }          /* tous les <p> */
div { }        /* tous les <div> */

/* Par classe */
.rouge { }     /* tout ce qui a class="rouge" */

/* Par id */
#titre { }     /* ce qui a id="titre" */

/* Enfant direct */
div p { }      /* les <p> qui sont DANS un <div> */
```

---

## 🥗 Niveaux CSS Diner

### 🟢 Niveaux 1 à 8 — Les bases *(20 min)*

| Niveau | Ce qu'on apprend | Indice si il bloque |
|--------|-----------------|---------------------|
| 1 | Cibler une balise | `plate` |
| 2 | Cibler une balise | `bento` |
| 3 | Cibler par id | `#fancy` |
| 4 | Cibler une balise dans une autre | `plate apple` |
| 5 | Cibler par class | `.small` |
| 6 | Combiner balise + class | `orange.small` |
| 7 | Cibler dans un id | `#fancy plate` |
| 8 | Virgule = plusieurs cibles | `plate, bento` |

---

### 🟡 Niveaux 9 à 14 — Intermédiaire *(20 min)*

| Niveau | Ce qu'on apprend | Indice si il bloque |
|--------|-----------------|---------------------|
| 9 | Tout cibler | `*` |
| 10 | Tout dans une boite | `plate *` |
| 11 | Enfant direct | `plate > apple` |
| 12 | Premier enfant | `:first-child` |
| 13 | Enfant d'un type | `:only-child` |
| 14 | Dernier enfant | `:last-child` |

---

### 🔴 Niveaux 15 à 20 — Avancé *(20 min)*

| Niveau | Ce qu'on apprend | Indice si il bloque |
|--------|-----------------|---------------------|
| 15 | 3ème enfant | `:nth-child(3)` |
| 16 | Pair/impair | `:nth-child(even)` |
| 17 | Premier de son type | `:first-of-type` |
| 18 | Énième de son type | `:nth-of-type(2)` |
| 19 | Énième de son type | `:nth-of-type(2n+1)` |
| 20 | Premier de son type dans boite | `plate:first-of-type` |

---

## 🏆 Défi final — Niveaux 21 à 32 *(20 min)*

> Si il arrive jusque là, c'est excellent.  
> Laisse-le essayer seul — donne des indices seulement si il est bloqué depuis 3 minutes.

| Niveau | Concept |
|--------|---------|
| 21-24 | `:only-of-type`, `:last-of-type` |
| 25-27 | `:empty`, `:not()` |
| 28-32 | Sélecteurs d'attributs `[attr]` |

---

---

# 🧠 Bilan de la séance

## Ce qu'on a révisé
- Balises HTML : `h1` `h2` `p` `ul` `li` `div`
- CSS de base : `color` `background-color` `font-size` `padding` `border-radius`

## Ce qu'on a appris de nouveau
- `margin` — espace extérieur
- `box-shadow` — ombre
- `transition` — animation douce
- `:hover` — effet au survol
- `transform: scale()` — agrandir au survol

## Ce qu'on a pratiqué avec CSS Diner
- Cibler par balise, classe, id
- Cibler les enfants
- Les pseudo-classes (`:hover`, `:first-child`, `:nth-child`...)

---

# 🔜 Prochaine séance

> On attaque **JavaScript** — on va faire bouger, cliquer, et réagir notre page web. ⚡
