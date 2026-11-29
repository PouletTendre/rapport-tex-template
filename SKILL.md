---
name: rapport-tex-template
description: "Use when converting a file to STRI report .tex."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [latex, template, rapport, master-stri, toulouse]
    related_skills: [ocr-and-documents, docx]
---

# Compte rendu LaTeX — Template Master STRI

## Overview

Transforme un fichier envoyé par l'utilisateur (txt, md, docx, pdf, notes collées, transcript…) en document `.tex` propre utilisant le template Master STRI (Université de Toulouse) fourni dans le dossier `templates/` de ce skill (`templates/main.tex`).

**Règle d'or : le contenu de l'utilisateur n'est JAMAIS modifié, résumé, ni reformulé.** Le skill fait uniquement de la mise en forme LaTeX : aucun ajout de contenu, aucune suppression, aucune paraphrase.

**Règles obligatoires (demandes de Noah, 2026-09-14 et 2026-11-03) :**
- **Isolation stricte du projet (INTERDICTION FORMELLE ET ABSOLUE)** : Ne JAMAIS aller lire, inspecter, fouiller ni s'inspirer des autres dossiers ou anciens projets du workspace (ex: anciens TD comme `TD_Crise_ACME`, `TD_IGI_1300`, ou autres documents tiers). Ces dossiers passés n'ont STRICTEMENT RIEN À VOIR avec la tâche en cours. Traiter UNIQUEMENT et EXCLUSIVEMENT le fichier fourni par l'utilisateur pour le projet demandé. Toute consultation d'un autre dossier ou document passé est strictement proscrite.
- **Organisation en sous-dossier dédié (CRITIQUE)** : Pour chaque nouveau projet demandé par l'utilisateur, créer systématiquement un nouveau sous-dossier dédié (ex : `TD_<nom_du_projet>`). Y ranger tous les fichiers fournis par l'utilisateur, copier les logos depuis le dossier `templates/` de ce skill (`templates/univ toulouse.png`, `templates/stri.png`) et y placer le fichier `.tex` final. **Ne JAMAIS modifier ni écraser `main.tex` ou `templates/main.tex` à la racine**, qui doivent rester des modèles de référence vierges.
- **Toujours appliquer le skill `humanizer`** sur la prose du compte rendu avant livraison (prose seulement : codes listings, commandes, chemins, titres structurels et données restent intacts). Si le contenu vient directement de l'utilisateur mot pour mot, le lui signaler avant d'appliquer.
- **Toujours utiliser le skill `diagram-design`** quand le compte rendu a besoin de schémas/diagrammes (architectures, flux, séquences). Les diagrammes suivent le style de ce skill.

## When to Use

- L'utilisateur envoie un fichier et demande un compte rendu / conversion en `.tex` / mise en forme template.
- L'utilisateur mentionne le "template", "rapport STRI", "rapport LaTeX".
- Ne pas utiliser pour : rédiger ou résumer du contenu, ou un document LaTeX sans ce template.

## Workflow

### 1. Lire le fichier source

- `.txt` / `.md` → `read_file`.
- `.docx` → skill `docx` (extraction texte).
- `.pdf` → skill `ocr-and-documents` (pymupdf).
- Texte collé dans le message → l'utiliser tel quel.

### 2. Collecter les variables (clarify)

Demander en UNE seule fois (batch `clarify`), en sautant celles déjà fournies dans la demande :

- **Module** (ex : "Module : X")
- **Titre** et **description/sous-titre** de la page de garde
- **Auteurs** (prénoms + NOM, le template utilise `\textsc{NOM}`)
- **En-tête "Rapport X"** (le libellé du fancyhead — souvent le nom du module ou du projet)
- **Logos** : garder `univ toulouse.png` et `stri.png` par défaut ; demander les chemins si les logos sont différents ou absents du dossier de compilation.
- Optionnel : date autre que `\today`.

Ne jamais inventer une valeur : si l'utilisateur ne répond pas pour une variable, la redemander.

### 3. Mapper le contenu sur le template

Règle de mapping (fidèle au fichier source) :

| Source | LaTeX |
|---|---|
| Titre de niveau 1 (`#`, ou titre principal du fichier) | `\chapter{}` |
| Titre de niveau 2 (`##`) | `\section{}` |
| Titre de niveau 3 (`###`) | `\subsection{}` |
| Niveau 4+ | `\subsubsection{}` |
| Paragraphes | texte brut, séparés par ligne vide |
| Listes à puces | `itemize` (avec `enumitem`) |
| Listes numérotées | `enumerate` |
| Citations | `quote`/`\enquote` (csquotes est chargé) |
| Blocs de code | `lstlisting` (style java par défaut) |
| Tableaux | `tabularx` avec `Y` (colonne raggedright) ou `booktabs` |
| Liens | `\url{}` (xurl est chargé, pas d'escape manuel à ajouter) |

- Premier `\chapter{}` : si le document commence par une intro, c'est "Introduction" du template ; sinon les chapitres suivent l'ordre du source.
- Conclusion du source → `\chapter*{Conclusion}` + `\addcontentsline{toc}{chapter}{Conclusion}` (déjà en place dans le template).
- Titres en français → respecter les accents (le listings `literate` gère é è ê à ù ô î ç uniquement dans les blocs de code).

### 4. Échappements LaTeX (le seul "nettoyage" autorisé)

Caractères à échapper dans le texte hors mode math/code : `\` `$` `%` `&` `#` `_` `{` `}` `~` `^`. Les guillemets typographiques français « » restent tels quels (babel french + csquotes). Les `—`/`–` passent tels quels (utf8 + T1). Ça ne compte pas comme modification de contenu.

### 5. Livrer

- Écrire le fichier final dans son sous-dossier dédié (ex : `<nom-du-projet>/rapport_<nom-du-projet>.tex`), template complet + contenu inséré, variables remplacées. Ne jamais toucher à `main.tex` ou `templates/main.tex`.
- **Ne PAS compiler** — l'utilisateur compile lui-même.
- Envoyer/pointer le fichier `.tex` et lister les valeurs utilisées pour les variables (module, titre, auteurs, en-tête) dans la réponse.

## Common Pitfalls

1. **Reformuler le contenu** — interdit. Si une phrase semble bizarre, elle reste telle quelle.
2. **Oublier `\addcontentsline`** pour la conclusion (le template l'a déjà, ne pas le supprimer).
3. **Compiler** — ne pas le faire, sauf demande explicite.
4. **Échapper dans les blocs lstlisting** — ne pas échapper `%` ou `_` à l'intérieur d'un bloc de code.
5. **Le champ `\hypersetup{pdftitle, pdfauthor}`** doit refléter le titre et le premier auteur saisis.
6. **Ne pas inventer de chapitres** si le source n'en a pas : un contenu plat = sections sous le chapitre existant ou un seul chapitre au nom du sujet, à valider avec l'utilisateur.
7. **PIÈGE MAJEUR listings (validé 2026-10-12)** : le bloc `lstdefinestyle{java}` du template doit contenir `columns=fullflexible,` (sur la ligne `keepspaces=true,`). SANS ça, tectonic rend les listings en police proportionnelle (LMRoman) avec les doubles tirets `--` transformés en `U+2212` (tirets mathématiques) ET des espaces artificielles insérées entre chaque caractère (`--quick-sign-key` → `−− f u l l −generate−key`). Le fix exact dans le template : ligne `breaklines=true, columns=fullflexible,`. Vérification : le dump rawdict d'une page de listing doit montrer des spans `LMMono10-Regular` avec `--quick-sign-key` intact en un seul span. Ne pas ajouter `literate={--}` (inutile avec fullflexible, source de bugs).

## Verification Checklist

- [ ] Toutes les variables demandées ont une réponse explicite de l'utilisateur (aucune inventée)
- [ ] Contenu identique mot pour mot au source (sauf échappements LaTeX)
- [ ] Structure de titres fidèle au source (niveaux mappés, ordre conservé)
- [ ] `pdftitle`/`pdfauthor` cohérents avec la page de garde
- [ ] `humanizer` appliqué sur la prose (hors code/titres structurelles/données)
- [ ] Schémas réalisés via le skill `diagram-design` (si le document contient des diagrammes)
- [ ] Fichier `.tex` livré, pas compilé
