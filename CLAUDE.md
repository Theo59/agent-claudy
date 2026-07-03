# agent-claudy

Visualiseur local d'agents IA. Chaque agent = une tête de **Claudy Focan** (*Dikkenek*) en pixel art dérivé d'une photo (`public/face.png`). Têtes dans une grille responsive de cases BD ; statut = contour silhouette coloré (drop-shadow sur l'alpha) ; bulle de réplique en haut de chaque case ; essaim de mini-têtes pour les sous-agents/workflows. Cible : macOS, navigateur local, avec ou sans VSCode.

## Stack & commandes

- **Backend** : Node.js ≥ 18, ESM, `http` natif + SSE. Zéro dépendance npm.
  Config : `server/config.js` → `~/.config/claudy/config.json`, pilotée via `/api/config`, hot-apply. Précédence défauts < fichier < env.
- **Frontend** : HTML/CSS + `<canvas>`, pas de bundler. UI en tuiles compactes responsives ; pictos texte mono en coins hauts (mode TL, effort TR) ; ligne d'activité outil·modèle sous le nom.
- **Extension VS Code** : `extension/extension.cjs` (CommonJS). Manifeste dans `package.json`. Spawn le serveur via `process.execPath + ELECTRON_RUN_AS_NODE`, affiche l'UI en webview (iframe `asExternalUri`). F5 via `.vscode/launch.json`.
- **Intégration** : `bin/claudy-report.js` (CLI) + `bin/claudy-hook.js` (hook Claude Code, installable via commande VS Code).
- **App menubar** : `mac/claudy-bar.swift`, build via `mac/build-bar.sh`. Émet les notifications natives (`UserNotifications`), route le clic → `/api/focus/:id`.

| Action | Commande |
| --- | --- |
| Lancer le serveur | `npm start` / `node server/server.js` |
| Dev (reload) | `npm run dev` |
| Extension | **F5** dans VS Code |
| UI navigateur | http://127.0.0.1:4310 (port via `CLAUDY_PORT` ; port non-std → exporter aussi `CLAUDY_URL`) |
| Pousser un état | `node bin/claudy-report.js <id> <état>` |
| Vérif syntaxe | `node --check <fichier>.js` (`.cjs` inclus) |

États d'agent : `working`, `idle`, `needs_input`, `offline`.

## Workflow Git

- **Branche dédiée par tâche** (`feat/…`, `fix/…`, `docs/…`). Jamais sur `main` directement.
- Commits atomiques, format [Conventional Commits](https://www.conventionalcommits.org/) : `feat:`, `fix:`, `docs:`, `refactor:`…
- Ne commiter/pusher que sur demande explicite.

## Architecture clé (decisions non-évidentes)

- **Découverte** (`server/discover.js`) : scanne `~/.claude/sessions/<PID>.json`, filtre les PID vivants, `waiting → needs_input` (Claude ≥ 2.1.187). `isActive = busy || waiting` pour scanner l'essaim même quand le parent attend un dialog.
- **Essaim** : transcripts sous-agents dans `…/subagents/agent-<id>.jsonl` ; workflows sous `…/subagents/workflows/wf_<id>/journal.jsonl`. Statut par tête : done/working/failed. Faux-rouge évité : échec déclaré seulement quand le journal est figé.
- **Snapshot** fusionne 3 sources : découverte + agents manuels + overlay `overrides` (needs_input, TTL 10 min).
- **Logo** : `<symbol id="claudy-mark">` dans `index.html`, réutilisé partout via `<use>`. Aviateurs Ray-Ban + moustache fer à cheval.
- **Sécurité** : Host non-loopback rejeté (anti-DNS-rebinding) ; Origin cross-site rejetée (anti-CSRF) ; `sessionId` validé contre path-traversal ; Maps/caches bornés.
- **Donations** : `public/donations.json` (source unique, 3 wallets). QR via `public/vendor/qrcode.js` (vendorisé MIT, chargé en ESM via `new Function()` pour éviter l'issue CJS/ESM). `tools/gen-donations.cjs` régénère `DONATIONS.md` + QR SVG statiques (`media/qr/`).
- **DnD** : ordre persisté en `localStorage` (`claudy:order`). `draggable` désactivé pendant l'édition du nom.

## Journal de bord

### 2026-06-25 — Donations crypto
Panneau in-app self-custody (BTC/ETH/SOL) + bouton Sponsor GitHub. Source unique `public/donations.json`. QR côté client. `tools/gen-donations.cjs` → `DONATIONS.md` + SVGs. **À faire** : remplacer les `REMPLACER_*` par les vraies adresses, relancer le générateur, tester une transaction.

### 2026-06-25 — DnD cartes + compaction
Glisser-déposer HTML5, ordre en localStorage. Hauteur fixe retirée (essaim affiche toutes les mini-têtes = effet wahou). Compaction `.card` (gap 6, padding 6, bulle margin-bottom 15).

### 2026-06-25 — Pictos texte mono dans les coins hauts
Emoji remplacés par pilules texte uppercase 8px (mode TL, effort TR, top:-13px). ULTRA = arc-en-ciel animé + halo violet sur la silhouette. Ligne d'activité = nom brut d'outil, pas d'emoji.

### 2026-06-25 — Mode/effort/activité affichés sur les cartes
`discover.js` lit `permissionMode` + effort incrémental depuis le transcript (mémoïsé par taille). Ligne `.activity` (outil · modèle) sous le nom ; `waitingFor` au survol de la bulle rouge.

### 2026-06-25 — Audit sécu + durcissement
Anti-DNS-rebinding + anti-CSRF dans `server.js`. Path-traversal bloqué. Écriture atomique `settings.json`. CSP webview. LaunchAgent robuste (résout node au runtime, signe ad-hoc). Repo public nettoyé.

### 2026-06-25 — Statut `waiting` → workflows redevenus visibles
Bug : `waiting` → idle au lieu de `needs_input`. Fix : `mapStatus(waiting→needs_input)`, `isActive(busy||waiting)` pour le scan de l'essaim.

### 2026-06-24 — Essaim : statut par tête + compteur
Journal workflow (`journal.jsonl`) → done/working/failed par tête. Compteur `X✓ Y✗ Z◔ / total`. Anti-faux-rouge : échec déclaré seulement si journal figé.

### 2026-06-24 — Logo aviateur + notifications menubar
Logo SVG (symbol centralisé). Notifications via Swift `UserNotifications` (route clic → `/api/focus/:id`). Build `mac/build-bar.sh` (icns + signature ad-hoc).

### 2026-06-24 — Config UI + panneau ⚙ + menubar launcher
`server/config.js` → `~/.config/claudy/config.json`, hot-apply. Panneau `settings.js` (`<dialog>` natif). Menubar : démarrer serveur, réglages, démarrer au login.

### 2026-06-24 — Contour silhouette + essaim de sous-agents
Statut = `drop-shadow` sur l'alpha canvas (suit la silhouette). Découverte sous-agents via fichiers `subagents/`, mtime frais < 25 s = actif.

### 2026-06-24 — Auto-découverte sessions + mode hybride
`server/discover.js` scanne `~/.claude/sessions/`. Hook réduit à `needs_input` (`/api/notify`). Snapshot fusionne découverte + manuels + overlay.

### 2026-06-24 — Design cases BD (bulle haut, contour fondu, queue courbe)
Ordre DOM : bulle → avatar → nom. Bulle pleine largeur, queue en virgule courbe (masque SVG). Fond transparent, bordure crème `--frame` 3px, bulle fondue dans la bordure. Police `clamp(8px, 6.2cqi, 12px)`.

### 2026-06-23 — Construction v0.1 → v0.2 (pixel art, extension VS Code, revue sécu)
Avatar : pixel art dessiné à la main → photo dérivée (`tools/derive-face.cjs`, flood-fill détourage). UI tuiles compactes + anneau de statut → cases BD. Extension VS Code (spawn serveur, webview, barre d'état). Revue adversariale 10 bugs corrigés (coercition champs, parsing URL, aria-live dédié).
