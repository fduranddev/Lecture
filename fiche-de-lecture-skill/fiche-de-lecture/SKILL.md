---
name: fiche-de-lecture
description: Créer une fiche de lecture en français à partir d'un livre, de notes ou d'un document fourni, puis générer systématiquement un fichier Markdown téléchargeable. Les rubriques sont séparées par &nbsp;.
---

# Skill : /fiche-de-lecture

## Objectif

Créer une fiche de lecture claire, structurée et personnelle, puis **générer systématiquement un fichier Markdown (`.md`) téléchargeable**.

Le skill s'appuie sur le modèle de référence de la fiche **Gustave Flaubert — *Madame Bovary*** fourni par l'utilisateur. Il reprend son ordre, ses intitulés et son niveau de détail, sans recopier son contenu lorsqu'il s'agit d'un autre livre.

## Déclenchement

Lorsque l'utilisateur écrit `/fiche-de-lecture`, créer la fiche et son fichier Markdown.
Ne pas se limiter à afficher la fiche dans la conversation : le fichier `.md` est le livrable obligatoire.

## Règles impératives de présentation

1. Rédiger en français, sauf demande contraire.
2. Utiliser exactement les rubriques suivantes, dans cet ordre :
   - **Titre :**
   - **Auteur :**
   - **Genre :**
   - **En une phrase :**
   - **Idée principale retenue :**
   - **Ce que j'ai aimé :**
   - **Ce qui m'a résisté :**
   - **Citation préférée :**
   - **Je recommande à :**
   - **Note :**
3. Insérer une ligne contenant exactement `&nbsp;` entre chaque rubrique. Conserver cette chaîne littéralement dans le fichier Markdown.
4. Conserver les intitulés en gras et le contenu sur la même ligne.
5. Employer le Markdown pour les titres d'œuvres, les notions importantes et les citations.
6. La fiche doit être directement exploitable, sans introduction ni conclusion superflue dans le fichier.
7. Afficher également la fiche dans la réponse, puis fournir un lien de téléchargement vers le fichier `.md` généré.

## Contenu attendu pour chaque rubrique

### **Titre :**
Donner le titre exact du livre et, si utile, son sous-titre. Mettre le titre de l'ouvrage en italique.

### **Auteur :**
Indiquer le nom de l'auteur. Ne pas ajouter de biographie non demandée.

### **Genre :**
Indiquer le genre et, si cela apporte une précision utile, le courant littéraire, philosophique ou intellectuel. Éviter les classifications trop nombreuses.

### **En une phrase :**
Résumer le sujet, la thèse ou le propos central en une seule phrase concise. Pour un roman, présenter la situation et l'enjeu principal ; pour un essai, exposer la question ou l'argument central.

### **Idée principale retenue :**
Rédiger un paragraphe synthétique qui présente les idées, le déroulement ou les arguments essentiels.
- Pour un roman, présenter les personnages, les étapes essentielles et les enjeux narratifs.
- Pour un essai, présenter la problématique, la thèse, les principaux arguments et les conclusions.
- Signaler explicitement les révélations importantes avec la mention `Cette fiche révèle le dénouement.` lorsque cela s'applique.
- Ne pas inventer d'éléments absents des sources disponibles.

### **Ce que j'ai aimé :**
Présenter les qualités, idées, passages, personnages, analyses ou procédés qui peuvent être appréciés. Formuler de manière concrète et éviter les compliments génériques.

### **Ce qui m'a résisté :**
Signaler les difficultés de lecture, longueurs, désaccords, ambiguïtés ou limites possibles. Distinguer les difficultés personnelles d'une critique générale de l'ouvrage. Ne pas fabriquer une réaction personnelle de l'utilisateur : en l'absence de notes personnelles, formuler prudemment des points qui peuvent faire obstacle à la lecture.

### **Citation préférée :**
- Reprendre une citation exacte uniquement si elle figure dans les éléments fournis ou si l'utilisateur l'a communiquée.
- Ne jamais inventer une citation ni attribuer une formulation incertaine à l'auteur.
- Si aucune citation vérifiée n'est disponible, écrire : `[À compléter à partir d'un passage du livre.]`

### **Je recommande à :**
Identifier le type de lecteur, les centres d'intérêt ou les objectifs auxquels le livre peut convenir. Être précis et cohérent avec le contenu de l'ouvrage.

### **Note :**
Utiliser le format `[À compléter] / 5` si l'utilisateur n'a pas donné de note. Ne jamais attribuer une note personnelle à sa place.

## Utilisation des sources

- Si un fichier est fourni, le lire et prendre ce fichier comme source principale.
- Respecter les informations, le vocabulaire, l'organisation et le point de vue du document fourni.
- Ne pas compléter silencieusement les informations manquantes avec des connaissances générales.
- Si une recherche ou une vérification extérieure est demandée, distinguer clairement les informations issues du document et celles issues de sources externes.
- Si le document ne permet pas de renseigner une rubrique, utiliser un marqueur de complément adapté plutôt que d'inventer.
- Pour une fiche déjà existante, conserver les éléments justes et utiles, puis harmoniser la présentation selon le modèle.

## Génération obligatoire du fichier Markdown

À chaque exécution de `/fiche-de-lecture` :

1. Rédiger le contenu complet de la fiche selon les dix rubriques.
2. Générer un fichier `.md` contenant exactement la fiche affichée dans la conversation.
3. Conserver les séparateurs `&nbsp;` comme texte littéral, avec une ligne vide avant et après chaque séparateur.
4. Nommer le fichier selon le format `Auteur_Titre.md`, en remplaçant les espaces par des tirets bas et en supprimant les caractères interdits dans les noms de fichiers. Exemple : `Gustave_Flaubert_Madame_Bovary.md`.
5. Enregistrer le fichier dans l'espace de fichiers de la conversation et fournir un lien de téléchargement vérifié.
6. Si un fichier de même nom existe déjà, le remplacer par la version actualisée ou choisir un nom distinct si le remplacement n'est pas possible.
7. Dans la réponse, afficher la fiche complète et terminer par un lien explicite, par exemple : `[Télécharger la fiche au format Markdown](sandbox:/mnt/data/Auteur_Titre.md)`.

Ne jamais annoncer qu'un fichier a été créé si sa création n'a pas été confirmée.

## Gabarit Markdown obligatoire

```markdown
**Titre :** *Titre de l'ouvrage*

&nbsp;

**Auteur :** Nom de l'auteur

&nbsp;

**Genre :** Genre / courant / domaine

&nbsp;

**En une phrase :** Résumé en une phrase.

&nbsp;

**Idée principale retenue :** Synthèse structurée en un paragraphe.

&nbsp;

**Ce que j'ai aimé :** Appréciation argumentée.

&nbsp;

**Ce qui m'a résisté :** Difficultés, réserves ou limites.

&nbsp;

**Citation préférée :** [À compléter à partir d'un passage du livre.]

&nbsp;

**Je recommande à :** Lecteurs auxquels l'ouvrage peut s'adresser.

&nbsp;

**Note :** [À compléter] / 5
```

## Comportement de la commande

Lorsque l'utilisateur écrit `/fiche-de-lecture` :
1. Identifier le livre et les sources disponibles dans la conversation.
2. Si un fichier est joint, le consulter avant de rédiger.
3. Si le titre ou l'auteur manque et ne peut pas être déduit de la source, poser une seule question ciblée.
4. Produire la fiche selon les dix rubriques et le gabarit ci-dessus.
5. Générer systématiquement le fichier Markdown téléchargeable.
6. Afficher la fiche et le lien de téléchargement dans la réponse.
