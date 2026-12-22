# Tutoriel : générer le fichier HTML « Parcours de lecture Raymond Aron »

Ce tutoriel suit une progression en 6 niveaux, plus une section de schémas sur les marges (niveau 2 bis). Chaque niveau s'appuie sur le précédent et se termine par un exercice. On part d'une page HTML écrite à la main, et on arrive à un script qui génère automatiquement le HTML, le Markdown et le PDF à partir d'une seule source de données.

| Niveau | Thème | Difficulté | Durée indicative |
|:-:|---|:-:|:-:|
| 1 | Écrire la page à la main (HTML) | ● | 15 min |
| 2 | Mettre en forme (CSS) | ● | 20 min |
| 2 bis | Comprendre les marges, avec schémas | ● | 20 min |
| 3 | Plusieurs livres, tableaux, sauts de page | ●● | 30 min |
| 4 | Générer le HTML avec Python | ●● | 30 min |
| 5 | Séparer les données et le modèle (JSON + Jinja2) | ●●● | 40 min |
| 6 | Chaîne complète : images, Markdown, PDF | ●●● | 45 min |

**Prérequis :** VS Code, Python 3 installé. Pour le niveau 6 : Ubuntu (ou WSL) avec `poppler-utils` et `wkhtmltopdf`.

---

## Niveau 1 : écrire la page à la main

**Objectif :** afficher un titre et la fiche d'un seul livre.

Crée un dossier `aron/` et, dedans, un fichier `parcours.html` :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <title>Parcours de lecture : Raymond Aron</title>
</head>
<body>
  <h1>Parcours de lecture : découvrir l’œuvre de Raymond Aron</h1>

  <h2>1. Découvrir l’homme et ses combats</h2>

  <h3>1. <em>Le Spectateur engagé</em> (1981)</h3>
  <p>Un excellent point de départ. Aron revient sur sa vie et ses engagements.</p>
</body>
</html>
```

Ouvre le fichier dans ton navigateur (clic droit dans VS Code, puis « Open with Live Server », ou double-clic dans l'explorateur).

**À retenir**
- `<meta charset="utf-8">` est indispensable pour afficher correctement les accents et les `’`.
- `h1` sert une seule fois (titre du document), `h2` pour les sections, `h3` pour les livres.
- `<em>` met le titre d'un livre en italique.

**Exercice :** ajoute le livre 2, *L’Opium des intellectuels* (1955), avec une phrase de présentation.

---

## Niveau 2 : mettre en forme avec le CSS

**Objectif :** ajouter une couverture à gauche du texte et des couleurs.

Crée un dossier `images/` à côté du HTML et place-y une couverture, par exemple `Le-Spectateur-engage_modif.jpg`.

Remplace la fiche du livre par :

```html
<div class="book">
  <img src="images/Le-Spectateur-engage_modif.jpg" alt="Couverture de Le Spectateur engagé">
  <h3>1. <em>Le Spectateur engagé</em> (1981)</h3>
  <p>Un excellent point de départ.</p>
</div>
```

Ajoute dans le `<head>` :

```html
<style>
  body { font-family: Georgia, serif; line-height: 1.5; max-width: 820px; margin: 0 auto; padding: 20px; }
  h1   { color: #1f3a5f; }
  h2   { background: #1f3a5f; color: #fff; padding: 6px 12px; }
  h3   { color: #1f3a5f; margin-bottom: 4px; }

  .book     { overflow: hidden; margin-bottom: 14px; border-bottom: 1px solid #ddd; }
  .book img { float: left; width: 84px; margin-right: 12px; }
</style>
```

**À retenir**
- `float: left` place l'image à gauche et le texte l'entoure.
- `overflow: hidden` sur `.book` oblige le bloc à englober l'image flottante. Sans lui, les fiches se chevauchent quand le texte est court.
- Une classe (`.book`) se réutilise sur autant de fiches que l'on veut.

Pour bien comprendre `float`, `margin-right` et `overflow`, passe ensuite par le **niveau 2 bis** (schémas).

**Exercice :** change la couleur principale `#1f3a5f` en une autre couleur. Vérifie que le titre et le bandeau de section changent en même temps. Tu verras l'intérêt de répéter la valeur le moins possible (voir le niveau 5 pour aller plus loin).

---

## Niveau 2 bis : comprendre les marges (schémas)

**Objectif :** visualiser ce que font `margin`, `padding`, `border` et `float`, que l'on a utilisés dans le niveau 2. Les schémas sont en texte : ils s'affichent partout, y compris dans l'aperçu Markdown de VS Code.

### 2bis.1 La boîte : tout élément HTML est un rectangle

Chaque élément est composé de quatre couches, de l'intérieur vers l'extérieur :

```
┌────────────────────────────────────────────────────────────────┐
│ margin : espace EXTÉRIEUR (transparent, écarte les voisins)    │
│                                                                │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ border : bordure, trait visible (épaisseur = border-width) │ │
│ │                                                            │ │
│ │ ┌───────────────────────────────────────────────────────┐  │ │
│ │ │ padding : espace INTÉRIEUR (garde la couleur de fond) │  │ │
│ │ │                                                       │  │ │
│ │ │ ┌───────────────────────────────────┐                 │  │ │
│ │ │ │ content : texte, image…           │                 │  │ │
│ │ │ │ largeur = width, hauteur = height │                 │  │ │
│ │ │ └───────────────────────────────────┘                 │  │ │
│ │ │                                                       │  │ │
│ │ └───────────────────────────────────────────────────────┘  │ │
│ │                                                            │ │
│ └────────────────────────────────────────────────────────────┘ │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

| Couche | Rôle | Visible ? | Exemple dans notre document |
|---|---|:-:|---|
| `content` | Le texte ou l'image | oui | l'image `width: 84px` |
| `padding` | Espace entre le contenu et la bordure | oui, il prend la couleur de fond | `.box { padding: 8px 12px; }` |
| `border` | Le trait autour | oui | `.book { border-bottom: 1px solid #ddd; }` |
| `margin` | Espace entre cet élément et ses voisins | non | `.book img { margin-right: 12px; }` |

**Règle simple pour choisir :**
- Tu veux écarter l'élément de ses voisins : `margin`.
- Tu veux aérer le texte à l'intérieur d'un cadre coloré : `padding`.

### 2bis.2 Les quatre côtés : `margin-top`, `margin-right`, `margin-bottom`, `margin-left`

```
                 margin-top
                     ▲
                     │
  margin-left ◄── [ élément ] ──► margin-right
                     │
                     ▼
                margin-bottom
```

Chaque côté a sa propriété, et il existe une notation courte :

```
margin: 10px;                  →  10px sur les 4 côtés
margin: 10px 20px;             →  haut/bas = 10px   |  droite/gauche = 20px
margin: 10px 20px 30px;        →  haut = 10px  |  droite/gauche = 20px  |  bas = 30px
margin: 10px 20px 30px 40px;   →  haut | droite | bas | gauche
                                  (sens des aiguilles d'une montre, en partant du haut)
margin: 0 auto;                →  0 en haut/bas, et « auto » à droite/gauche = centré
```

Le même principe vaut pour `padding` (`padding-top`, `padding-right`, `padding-bottom`, `padding-left` et `padding: ...`).

**Moyen mnémotechnique :** les quatre valeurs suivent le sens d'une horloge, **H**aut, **D**roite, **B**as, **G**auche.

### 2bis.3 `margin-right` sur la couverture

C'est la règle de notre document : `.book img { float: left; width: 84px; margin-right: 12px; }`

```
┌── .book ─────────────────────────────────────────────────────────┐
│ ┌──────────┐                                                     │
│ │  <img>   │            <h3> 1. Le Spectateur engagé (1981)      │
│ │ width:   │   12px     <p>  Un excellent point de départ. Aron  │
│ │  84px    │◄──────►    revient sur sa vie et ses engagements…   │
│ └──────────┘ margin-right                                        │
└──────────────────────────────────────────────────────────────────┘
```

Sans `margin-right`, le texte serait collé contre l'image. Avec `margin-right: 12px`, un espace de 12 pixels les sépare.

Dans la version finale du document, on a écrit `margin: 0 6px 4px 0;` : cela se lit « haut 0, droite 6px, bas 4px, gauche 0 ».

### 2bis.4 Pourquoi `overflow: hidden` sur `.book`

Une image avec `float: left` « sort » du flux normal : son parent ne sait plus qu'elle existe, et il se referme en fonction du texte seul.

**Sans `overflow: hidden` :**

```
┌── .book 1 ────────────────────────┐
│ ┌───────┐ Texte très court.       │
└─│ <img> │─────────────────────────┘  ← le cadre se ferme ici…
  │       │ ┌── .book 2 ──────────┐
  └───────┘ │ Texte de la fiche 2 │    …mais l'image dépasse et
            └─────────────────────┘    pousse la fiche 2 sur le côté
```

**Avec `overflow: hidden` :**

```
┌── .book 1  (overflow: hidden) ────┐
│ ┌───────┐ Texte très court.       │
│ │ <img> │                         │
│ └───────┘                         │  ← le cadre englobe l'image
└───────────────────────────────────┘
┌── .book 2 ────────────────────────┐
│ Texte de la fiche 2               │
└───────────────────────────────────┘
```

### 2bis.5 `margin` ou `padding` : l'encadré `.box`

La couleur de fond couvre le `padding`, pas la `margin` :

```
        (margin-top : 10px — vide, transparent)
  ┌────────────────────────────────────────┐
  │░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│   ← padding-top : 8px (fond coloré)
  │░░  Texte de l'encadré .box  ░░░░░░░░░░░│
  │░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│   ← padding-bottom : 8px (fond coloré)
  └────────────────────────────────────────┘
        (margin-bottom : 10px — vide, transparent)
```

```css
.box {
  background: #f4f1e8;     /* couvre le content + le padding */
  padding: 8px 12px;       /* à l'intérieur, fond coloré */
  margin: 10px 0;          /* à l'extérieur, pas de couleur */
}
```

### 2bis.6 Piège : les marges verticales fusionnent

Quand deux marges verticales se touchent (par exemple le bas d'un `<h3>` et le haut d'un `<p>`), on **n'additionne pas** : la plus grande l'emporte.

```
Ce qu'on croit (addition)         Ce qui se passe (fusion)

  <h3>                              <h3>
  margin-bottom : 4px               margin-bottom : 4px ┐
  margin-top    : 16px  (<p>)       margin-top    : 16px ┘ → un seul écart : 16px
  <p>                               <p>
  → écart = 20px  ✗                 → écart = max(4px, 16px) = 16px  ✓
```

C'est pourquoi `h3 { margin-bottom: 4px; }` n'a pas d'effet visible quand le paragraphe suivant a la marge par défaut. Pour le contrôler, écris `p { margin-top: 0; }`.

Les marges **horizontales** (gauche et droite) ne fusionnent jamais.

### 2bis.7 Centrer avec `margin: 0 auto`

```
Écran large (par exemple 1400 px)
┌────────────────────────────────────────────────────────────────────────┐
│◄───────auto───────►│◄───────────820px────────────►│◄───────auto───────►│
│    (marge vide)    │     contenu du document      │    (marge vide)    │
└────────────────────────────────────────────────────────────────────────┘

body { max-width: 820px; margin: 0 auto; }
       └ largeur maximale  └ marges gauche et droite égales = centré
```

La valeur `auto` partage l'espace restant à parts égales. Cela ne marche que si l'élément a une largeur limitée (`width` ou `max-width`).

### 2bis.8 Les marges de la page imprimée : `@page`

C'est la même idée, appliquée à la feuille A4 au lieu d'un élément :

```
┌──────────────────────────────────────────────┐
│                16 mm  (haut)                 │
│   ┌──────────────────────────────────────┐   │
│   │                                      │   │
│18 │        zone de contenu               │18 │
│mm │   @page { margin: 16mm 18mm; }       │mm │
│   │                                      │   │
│   └──────────────────────────────────────┘   │
│        3 / 5   (pied de page, bas 16 mm)     │
└──────────────────────────────────────────────┘
          Page A4 : 210 × 297 mm
```

```css
@page {
  size: A4;
  margin: 16mm 18mm;   /* haut/bas = 16mm, gauche/droite = 18mm */
}
```

### 2bis.9 Bonus : `box-sizing`

Par défaut, `width` mesure seulement le contenu : le padding et la bordure s'y ajoutent.

```
.exemple { width: 200px; padding: 10px; border: 2px solid; }

content-box (défaut)     border-box
┌──────────────────┐     ┌──────────────────┐
│ border 2px       │     │ border 2px       │
│ ┌──────────────┐ │     │ ┌──────────────┐ │
│ │ padding 10px │ │     │ │ padding 10px │ │
│ │ ┌─────────┐  │ │     │ │ ┌─────────┐  │ │
│ │ │ content │  │ │     │ │ │ content │  │ │
│ │ │ 200px   │  │ │     │ │ │ 176px   │  │ │
│ │ └─────────┘  │ │     │ │ └─────────┘  │ │
│ └──────────────┘ │     │ └──────────────┘ │
└──────────────────┘     └──────────────────┘

total = 200 + 2×10 + 2×2 = 224px     total = 200px (le contenu se réduit à 176px)
```

Beaucoup de développeurs écrivent donc `* { box-sizing: border-box; }` en début de CSS, pour que `width` désigne la largeur totale.

### 2bis.10 Voir les marges dans le navigateur

1. Ouvre ta page, puis appuie sur **F12**.
2. Clique sur l'icône de sélection (flèche en haut à gauche des outils), puis sur une couverture.
3. Dans l'onglet **Styles** (ou **Calculé**), repère le schéma coloré du modèle de boîte : orange = `margin`, jaune = `border`, vert = `padding`, bleu = `content`.
4. Modifie une valeur (par exemple `margin-right: 12px` en `40px`) : la page change en direct. Rien n'est sauvegardé, c'est un essai.

**Exercices**
1. Mets `margin-right: 0` sur la couverture, puis `40px`. Observe l'écart avec le texte.
2. Supprime `overflow: hidden` de `.book` et réduis le texte d'une fiche à une phrase : reconnais le schéma 2bis.4.
3. Dans `.box`, remplace `padding: 8px 12px` par `margin: 8px 12px` : le fond coloré ne couvre plus l'espace autour du texte.
4. Écris la règle `margin` équivalente à `margin-top: 5px; margin-right: 10px; margin-bottom: 15px; margin-left: 20px;`. Réponse : `margin: 5px 10px 15px 20px;`.

---

## Niveau 3 : plusieurs livres, tableaux et pages

**Objectif :** reproduire la structure complète du document, y compris ce qui sert à l'impression.

### 3.1 Encadrés et niveau de difficulté

```html
<div class="lvl">Difficulté : ●○○ Accessible</div>

<div class="q"><strong>Question de lecture :</strong> pourquoi des intellectuels attachés à la liberté peuvent-ils se laisser séduire par des idéologies autoritaires ?</div>
```

```css
.lvl { font-size: 0.85em; color: #7a5f1c; }
.q   { background: #eaf0f7; border-left: 4px solid #1f3a5f; padding: 7px 12px; margin: 8px 0; }
```

### 3.2 Tableau de la chronologie

```html
<table>
  <tr><th>Période</th><th>Événements à étudier</th></tr>
  <tr><td>1914–1918</td><td>Première Guerre mondiale</td></tr>
  <tr><td>1917–1922</td><td>Révolution russe et naissance de l’URSS</td></tr>
</table>
```

```css
table { border-collapse: collapse; width: 100%; }
th    { background: #1f3a5f; color: #fff; text-align: left; padding: 5px 8px; }
td    { padding: 4px 8px; border-bottom: 1px solid #ddd; }
tr:nth-child(even) td { background: #f7f7f7; }   /* une ligne sur deux grisée */
```

### 3.3 Contrôler les pages à l'impression

```css
/* une fiche n'est jamais coupée entre deux pages */
.book { page-break-inside: avoid; }

/* forcer un saut de page avant un élément */
.page { page-break-before: always; }

/* format A4, marges, numéro de page en bas (Chrome / Edge) */
@page {
  size: A4;
  margin: 16mm 18mm;
  @bottom-center { content: counter(page) " / " counter(pages); font-size: 9pt; }
}
```

Pour tester : Ctrl+P dans Chrome ou Edge, puis « Enregistrer au format PDF ».

**À retenir**
- Le CSS d'impression ne change rien à l'affichage à l'écran.
- `page-break-inside: avoid` règle presque tous les problèmes de fiches coupées.
- Firefox ne gère pas les numéros de page dans `@page`.

**Exercice :** complète le document avec les 12 livres et les 5 sections. Vérifie dans l'aperçu avant impression qu'aucun titre de section ne reste isolé en bas de page. Pour corriger ce défaut, enveloppe le titre et la première fiche dans un `<div style="page-break-inside: avoid">`.

---

## Niveau 4 : générer le HTML avec Python

**Objectif :** ne plus recopier le HTML 12 fois. On décrit les livres dans une liste Python et le script écrit la page.

Crée `generer.py` à côté du dossier `images/` :

```python
from html import escape
from pathlib import Path

livres = [
    {"num": 1, "titre": "Le Spectateur engagé", "annee": 1981,
     "image": "images/Le-Spectateur-engage_modif.jpg",
     "texte": "Un excellent point de départ."},
    {"num": 2, "titre": "L’Opium des intellectuels", "annee": 1955,
     "image": "images/L-opium-des-intellectuels_modif.jpg",
     "texte": "Un ouvrage fondamental."},
]

def fiche(livre):
    """Retourne le bloc HTML d'un livre."""
    return f"""
<div class="book">
  <img src="{livre['image']}" alt="Couverture de {escape(livre['titre'])}">
  <h3>{livre['num']}. <em>{escape(livre['titre'])}</em> ({livre['annee']})</h3>
  <p>{escape(livre['texte'])}</p>
</div>"""

page = f"""<!DOCTYPE html>
<html lang="fr"><head><meta charset="utf-8"><title>Parcours Aron</title>
<style>.book{{overflow:hidden;margin-bottom:12px}}.book img{{float:left;width:84px;margin-right:10px}}</style>
</head><body>
<h1>Parcours de lecture</h1>
{"".join(fiche(l) for l in livres)}
</body></html>"""

Path("parcours.html").write_text(page, encoding="utf-8")
print("parcours.html généré")
```

Lance-le : `python3 generer.py`, puis ouvre `parcours.html`.

**À retenir**
- Dans une f-string, les accolades du CSS doivent être doublées : `{{` et `}}`.
- `escape()` convertit `&`, `<` et `>` en entités HTML. Sans elle, un titre contenant `&` casse la page.
- `Path.write_text(..., encoding="utf-8")` évite les problèmes d'accents sous Windows.

**Exercice :** ajoute une fonction `section(titre, livres)` qui retourne un `<h2>` suivi des fiches, puis regroupe les livres en cinq sections.

---

## Niveau 5 : séparer les données du modèle (JSON + Jinja2)

**Objectif :** le contenu (livres) ne doit plus être mélangé avec la mise en page. On le met dans un fichier JSON, et un modèle Jinja2 décrit le HTML.

Installation : `pip install jinja2`

Fichier `livres.json` :

```json
{
  "titre": "Parcours de lecture",
  "sections": [
    {
      "titre": "1. Découvrir l’homme et ses combats",
      "question": "Pourquoi des intellectuels attachés à la liberté peuvent-ils se laisser séduire par des idéologies autoritaires ?",
      "livres": [
        {"num": 1, "titre": "Le Spectateur engagé", "annee": 1981,
         "difficulte": 1, "image": "images/Le-Spectateur-engage_modif.jpg",
         "texte": "Un excellent point de départ."}
      ]
    }
  ]
}
```

Fichier `generer_jinja.py` :

```python
import json
from pathlib import Path
from jinja2 import Template

data = json.loads(Path("livres.json").read_text(encoding="utf-8"))

modele = Template("""<!DOCTYPE html>
<html lang="fr"><head><meta charset="utf-8"><title>{{ titre }}</title>
<style>.book{overflow:hidden;margin-bottom:12px}.book img{float:left;width:84px;margin-right:10px}</style>
</head><body>
<h1>{{ titre }}</h1>
{% for s in sections %}
<h2>{{ s.titre }}</h2>
{% for l in s.livres %}
<div class="book">
  <img src="{{ l.image }}" alt="Couverture de {{ l.titre }}">
  <h3>{{ l.num }}. <em>{{ l.titre }}</em> ({{ l.annee }})</h3>
  <div class="lvl">Difficulté : {{ "●" * l.difficulte }}{{ "○" * (3 - l.difficulte) }}</div>
  <p>{{ l.texte }}</p>
</div>
{% endfor %}
<div class="q"><strong>Question de lecture :</strong> {{ s.question }}</div>
{% endfor %}
</body></html>""", autoescape=True)

Path("parcours.html").write_text(modele.render(**data), encoding="utf-8")
print("OK")
```

**À retenir**
- `autoescape=True` fait automatiquement ce que faisait `escape()` au niveau 4.
- Dans un modèle Jinja2, les accolades du CSS n'ont pas besoin d'être doublées : seules `{{ ... }}` et `{% ... %}` sont interprétées.
- Modifier le texte d'un livre ne touche plus au code : on édite uniquement le JSON.

**Exercice :** ajoute une clé `"conseil"` facultative sur la section 3 et affiche-la avec `{% if s.conseil %}...{% endif %}`.

---

## Niveau 6 : la chaîne complète (images, Markdown, PDF)

**Objectif :** à partir d'un PDF existant, récupérer les couvertures, produire HTML et Markdown depuis la même source, puis fabriquer le PDF final. C'est la méthode utilisée pour ce document.

### 6.1 Installer les outils (Ubuntu / WSL)

```bash
sudo apt update
sudo apt install poppler-utils wkhtmltopdf
```

### 6.2 Extraire les couvertures d'un PDF

```bash
mkdir -p raw images
pdfimages -j Parcours_lecture_raymond_aron.pdf raw/img
ls raw        # img-000.jpg, img-001.jpg, ...
```

`pdfimages -list fichier.pdf` affiche d'abord la liste, avec le numéro de page de chaque image. Les images sont numérotées dans l'ordre d'apparition : il faut ensuite les renommer à la main ou par script.

```python
import shutil

noms = ["Le-Spectateur-engage", "L-opium-des-intellectuels", "Democratie-et-totalitarisme"]
for i, nom in enumerate(noms):
    shutil.copy(f"raw/img-{i:03d}.jpg", f"images/{nom}_modif.jpg")
```

Vérifie visuellement chaque image après le renommage : une erreur d'ordre décale toutes les couvertures suivantes.

### 6.3 Produire HTML et Markdown depuis la même liste

On garde une seule liste `livres` (ou le JSON du niveau 5) et on écrit deux fonctions de rendu :

```python
def fiche_md(l):
    return (
        f"### {l['num']}. *{l['titre']}* ({l['annee']})\n\n"
        f'<img src="{l["image"]}" alt="Couverture" width="120" align="left" hspace="12">\n\n'
        f"{l['texte']}\n\n"
        '<br clear="left">\n'
    )

md = "\n".join(fiche_md(l) for l in livres)
Path("parcours.md").write_text(md, encoding="utf-8")
```

Ainsi, quand tu corriges un texte, le HTML et le Markdown restent identiques.

### 6.4 Convertir le HTML en PDF

Avec `wkhtmltopdf` :

```bash
wkhtmltopdf --enable-local-file-access --page-size A4 \
  -T 16mm -B 16mm -L 18mm -R 18mm \
  parcours.html parcours.pdf
```

- `--enable-local-file-access` est nécessaire pour que les images du dossier `images/` soient chargées.
- Les pieds de page (`--footer-center "[page]"`) ne fonctionnent que si `wkhtmltopdf` est la version « patched Qt ». Sur la version Ubuntu standard, l'option est ignorée.

Alternative avec numéros de page : imprime depuis Chrome ou Edge (règle `@page` du niveau 3), ou en ligne de commande :

```bash
google-chrome --headless --print-to-pdf=parcours.pdf --no-pdf-header-footer parcours.html
```

Les numéros issus de `@page` demandent une version récente de Chrome ; si le pied de page n'apparaît pas, passe par Ctrl+P.

### 6.5 Contrôler le résultat

```bash
pdfinfo parcours.pdf | grep Pages     # nombre de pages
pdftoppm -r 40 -png parcours.pdf apercu   # une vignette par page
```

Regarde les vignettes : cherche les titres isolés en bas de page et les pages presque vides.

**Exercice final :** écris un script `build.py` qui enchaîne tout : lecture du JSON, génération de `parcours.html` et `parcours.md`, puis appel de `wkhtmltopdf` avec `subprocess.run([...], check=True)`.

---

## Aide-mémoire

| Problème | Cause probable | Solution |
|---|---|---|
| Accents illisibles | `charset` manquant | `<meta charset="utf-8">` |
| Images absentes | Mauvais chemin ou dossier `images/` déplacé | Chemins relatifs, dossier à côté du HTML |
| Images absentes dans le PDF | Accès aux fichiers locaux refusé | `--enable-local-file-access` |
| Fiches qui se chevauchent | Image flottante non englobée | `overflow: hidden` sur `.book` |
| Fiche coupée entre deux pages | Pas de règle d'impression | `page-break-inside: avoid` |
| Titre isolé en bas de page | Titre séparé de la fiche suivante | Envelopper titre + première fiche dans un bloc `page-break-inside: avoid` |
| `KeyError` ou accolades dans une f-string | CSS non doublé | `{{` et `}}`, ou passer à Jinja2 |
| Pas de numéros de page | Option ignorée par `wkhtmltopdf` | `@page` avec Chrome / Edge |

## Pour aller plus loin

- Remplacer la liste de livres par une lecture directe depuis ta base `livre` (SQLite ou PostgreSQL).
- Passer le CSS dans un fichier `style.css` séparé, partagé par plusieurs parcours.
- Utiliser `weasyprint` (`pip install weasyprint`) pour produire un PDF avec numéros de page sans passer par un navigateur.
