# rapport-tex-template

Skill d'agent permettant de convertir un fichier source (`.txt`, `.md`, `.docx`, `.pdf`, notes ou transcript) en compte rendu LaTeX (`.tex`) basé sur le template du Master STRI (Université de Toulouse), sans altérer ni reformuler le contenu fourni.

## Structure

```text
rapport-tex-template/
├── SKILL.md
└── templates/
    ├── main.tex
    ├── stri.png
    └── univ toulouse.png
```

## Installation globale

### Via liens symboliques

```bash
ln -s /chemin/vers/rapport-tex-template ~/.gemini/config/skills/rapport-tex-template
ln -s /chemin/vers/rapport-tex-template ~/.agents/skills/rapport-tex-template
ln -s /chemin/vers/rapport-tex-template ~/.claude/skills/rapport-tex-template
```

### Via `skills` CLI (une fois publié sur GitHub)

```bash
npx skills add <utilisateur>/<depot> -g
```
