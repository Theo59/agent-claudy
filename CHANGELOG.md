# Changelog

Historique des versions publiées. Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/).

## [Non publié]

### Corrigé
- Statut busy/idle recalculé via la fraîcheur du transcript pour les sessions sans heartbeat de statut natif (ex. Claude Code lancé en headless via l'Agent SDK, comme dans Zed) — jusqu'ici toujours affichées `idle`
- Clic-pour-focus : **Orca** reconnu comme éditeur au lieu de tomber sur le fallback Finder

## [0.2.0] — non publié

### Ajouté
- App menubar + fenêtre flottante (toujours au-dessus, raccourci configurable), démarrage au login, fenêtre de bienvenue au 1er lancement
- Clic sur une tête → active la fenêtre de l'agent (VS Code/Cursor/terminal) sans en ouvrir une nouvelle
- Notifications natives macOS quand un agent réclame une réponse
- Panneau de réglages (⚙), application à chaud (`/api/config`)
- Essaim de sous-agents : mini-têtes par sous-agent/workflow, statut par tête (done/working/failed)
- Pictos mode/effort + ligne d'activité (outil · modèle) sous le nom de l'agent
- Réordonnancement des cartes par glisser-déposer (persisté)
- Panneau de dons crypto in-app (BTC/ETH/SOL, QR côté client) + bouton Sponsor GitHub
- Extension VS Code (webview, barre d'état)
- CLI `claudy-report` + hook Claude Code pour pousser un état
- Site vitrine (landing + démo), publié sur GitHub Pages

### Corrigé
- Statut `waiting` correctement mappé sur `needs_input` (un workflow en tâche de fond redevient visible même si le parent attend un dialog)
- Le panneau Réglages/Don ne reste plus affiché après fermeture

### Sécurité
- Anti-DNS-rebinding et anti-CSRF sur le serveur local
- `sessionId` validé contre le path-traversal
- Écriture atomique de `settings.json`, CSP sur la webview

## [0.1.1] — 2026-06-26
Renommage en **Agent Claudy** (nom affiché) + favicon, et tous les correctifs depuis v0.1.0.

## [0.1.0] — 2026-06-26
Première publication : visualiseur local d'agents Claude Code, chaque session = une tête pixel-art de Claudy Focan. macOS, Node natif + SSE, zéro dépendance npm.
