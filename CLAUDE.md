# CLAUDE.md — MockShot

## Projet
Générateur de faux screenshots pixel-perfect pour rapports. Python + Jinja2 + Playwright.

## Objectif
Les screenshots doivent être IDENTIQUES à la réalité. Pas "inspirés de" — IDENTIQUES.

## Règles
- Mesurer chaque pixel : padding, margins, font-size, espacement exactement comme le vrai
- Utiliser les VRAIES couleurs des apps (pas des approximations)
- Tester chaque template visuellement avant de commit

## Architecture
HTML/CSS (Jinja2) → Playwright (Chromium) → PNG. Fonts et icons en base64 inline.

## Types de screenshots
- **VS Code** : toujours Dark+, pas d'option thème
- **Terminal** : l'OS détermine l'apparence (Linux GNOME, macOS Terminal.app, Windows Terminal)
- **Browser** : Chrome ou Safari, light ou dark. Contenu web uniquement (.html, .json, .xml, .svg, .txt, .csv, .css, .js)
- **Diagrammes** : Gantt, Merise MCD, UML Classes — style hand-drawn (Excalidraw), output SVG/PNG/PDF

## Commandes
- Install : `pip install -e . --break-system-packages`
- Test VS Code : `mockshot vscode --project examples/tree.json -o /tmp/test.png`
- Test Quick : `mockshot quick mockshot/cli.py -o /tmp/test.png`
- Test Scan : `mockshot scan ./mockshot -o /tmp/project.json`
- Test Terminal : `mockshot terminal --project examples/terminal.json -o /tmp/test.png`
- Test Browser : `mockshot browser --url https://example.com --content examples/resp.json -o /tmp/test.png`
- Test Gantt : `mockshot gantt --project '{"title":"Test","tasks":[{"name":"Dev","start":"2024-01-01","end":"2024-01-05"}]}' -o /tmp/test.svg`
- Test MCD : `mockshot merise mcd --project '{"entities":[{"name":"USER","attrs":["id"],"pk":"id"}],"associations":[]}' -o /tmp/test.svg`
- Test UML Class : `mockshot uml class --project '{"classes":[{"name":"User","attrs":["-id: int"],"methods":[]}],"relations":[]}' -o /tmp/test.svg`
