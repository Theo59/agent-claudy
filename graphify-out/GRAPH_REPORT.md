# Graph Report - .  (2026-06-29)

## Corpus Check
- 53 files · ~70,128 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 432 nodes · 642 edges · 46 communities (30 shown, 16 thin omitted)
- Extraction: 96% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 14 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_macOS Menubar App (Swift)|macOS Menubar App (Swift)]]
- [[_COMMUNITY_Session Focus & Window Management|Session Focus & Window Management]]
- [[_COMMUNITY_Frontend App Logic (public)|Frontend App Logic (public/)]]
- [[_COMMUNITY_Frontend App Logic (site copy)|Frontend App Logic (site/ copy)]]
- [[_COMMUNITY_Floating Window App (Swift)|Floating Window App (Swift)]]
- [[_COMMUNITY_VS Code Extension Config Schema|VS Code Extension Config Schema]]
- [[_COMMUNITY_Session Auto-Discovery|Session Auto-Discovery]]
- [[_COMMUNITY_Core Project Concepts & Docs|Core Project Concepts & Docs]]
- [[_COMMUNITY_Package Manifest & VS Code Extension|Package Manifest & VS Code Extension]]
- [[_COMMUNITY_Config System|Config System]]
- [[_COMMUNITY_Settings Panel UI|Settings Panel UI]]
- [[_COMMUNITY_Site Terminal Demo|Site Terminal Demo]]
- [[_COMMUNITY_Crypto Donation Panel|Crypto Donation Panel]]
- [[_COMMUNITY_UI Screenshot (Demo Image)|UI Screenshot (Demo Image)]]
- [[_COMMUNITY_Claudy Brand SVG Mark|Claudy Brand SVG Mark]]
- [[_COMMUNITY_Site Favicon & Branding|Site Favicon & Branding]]
- [[_COMMUNITY_Claude Code Hook Integration|Claude Code Hook Integration]]
- [[_COMMUNITY_macOS Native Notifications|macOS Native Notifications]]
- [[_COMMUNITY_Claude Mute Utility|Claude Mute Utility]]
- [[_COMMUNITY_CLI Report Tool|CLI Report Tool]]
- [[_COMMUNITY_Avatar Photo (public)|Avatar Photo (public/)]]
- [[_COMMUNITY_Install Script|Install Script]]
- [[_COMMUNITY_App Icon Assets|App Icon Assets]]
- [[_COMMUNITY_Pixel Art Reference Photo|Pixel Art Reference Photo]]
- [[_COMMUNITY_Bitcoin Donation QR|Bitcoin Donation QR]]
- [[_COMMUNITY_EthereumEVM Donation QR|Ethereum/EVM Donation QR]]
- [[_COMMUNITY_Avatar Canvas Renderer (public)|Avatar Canvas Renderer (public/)]]
- [[_COMMUNITY_Avatar Canvas Renderer (site)|Avatar Canvas Renderer (site/)]]
- [[_COMMUNITY_Avatar Photo (site)|Avatar Photo (site/)]]
- [[_COMMUNITY_OG Social Preview Image|OG Social Preview Image]]
- [[_COMMUNITY_Login Item Auto-Start|Login Item Auto-Start]]
- [[_COMMUNITY_Solana Donation QR|Solana Donation QR]]
- [[_COMMUNITY_Site Demo SSE Feed|Site Demo SSE Feed]]
- [[_COMMUNITY_Menubar Build Script|Menubar Build Script]]
- [[_COMMUNITY_DMG Build Script|DMG Build Script]]
- [[_COMMUNITY_Floating Window Build Script|Floating Window Build Script]]
- [[_COMMUNITY_Login Item Uninstall|Login Item Uninstall]]
- [[_COMMUNITY_Project Root Concept|Project Root Concept]]
- [[_COMMUNITY_Google Site Verification|Google Site Verification]]
- [[_COMMUNITY_OG Image Mark SVG|OG Image Mark SVG]]
- [[_COMMUNITY_OG Image Gradient|OG Image Gradient]]
- [[_COMMUNITY_OG Image Subtitle|OG Image Subtitle]]
- [[_COMMUNITY_OG Image SVG Asset|OG Image SVG Asset]]
- [[_COMMUNITY_OG Image Tagline|OG Image Tagline]]
- [[_COMMUNITY_OG Image Title|OG Image Title]]

## God Nodes (most connected - your core abstractions)
1. `AppController` - 32 edges
2. `AppController` - 12 edges
3. `README.md — Project Documentation` - 11 edges
4. `site/index.html — Landing Page (GitHub Pages)` - 10 edges
5. `syncCard()` - 9 edges
6. `syncCard()` - 9 edges
7. `Project CLAUDE.md — Instructions & Architecture Journal` - 9 edges
8. `Claudy Focan — Character from Dikkenek (François Damiens, avatar identity)` - 8 edges
9. `Agent` - 7 edges
10. `reconcile()` - 7 edges

## Surprising Connections (you probably didn't know these)
- `public/index.html — Main App UI` --semantically_similar_to--> `site/demo-app.html — Serverless Demo Preview (fake SSE feed)`  [INFERRED] [semantically similar]
  public/index.html → site/demo-app.html
- `GitHub Actions: Deploy Landing to GitHub Pages` --references--> `site/demo-app.html — Serverless Demo Preview (fake SSE feed)`  [INFERRED]
  .github/workflows/pages.yml → site/demo-app.html
- `tools/gen-donations.cjs (QR generator)` ----> `Bitcoin Donation QR Code`  [EXTRACTED]
  tools/gen-donations.cjs → media/qr/btc.svg
- `Bitcoin Donation QR Code` ----> `public/donations.json (BTC wallet source)`  [EXTRACTED]
  media/qr/btc.svg → public/donations.json
- `tools/gen-donations.cjs (QR generator)` ----> `public/donations.json (BTC wallet source)`  [EXTRACTED]
  tools/gen-donations.cjs → public/donations.json

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Crypto Donation Flow: FUNDING.yml → DONATIONS.md ← donations.json (self-custody, no third-party)** — github_funding, donations, concept_self_custody_donations [EXTRACTED 1.00]
- **GitHub Pages Deployment: Workflow deploys site/ (landing + demo preview)** — github_workflows_pages, site_index, site_demo_app [EXTRACTED 1.00]
- **Claudy Mark SVG <symbol> Defined Once, Reused via <use> Across All UI Files** — concept_claudy_mark_svg, public_index, site_index, site_demo_app [EXTRACTED 1.00]

## Communities (46 total, 16 thin omitted)

### Community 0 - "macOS Menubar App (Swift)"
Cohesion: 0.09
Nodes (22): CGFloat, Cocoa, Agent, AppController, findNode(), glyph(), label(), projectRoot() (+14 more)

### Community 1 - "Session Focus & Window Management"
Cohesion: 0.08
Nodes (36): ancestry(), classify(), focusSession(), procInfo(), run(), agents, asText(), broadcast() (+28 more)

### Community 2 - "Frontend App Logic (public/)"
Cohesion: 0.11
Nodes (29): applyDensity(), applyDisplay(), applyManualOrder(), commitRename(), connect(), createCard(), customName(), effectiveName() (+21 more)

### Community 3 - "Frontend App Logic (site/ copy)"
Cohesion: 0.11
Nodes (29): applyDensity(), applyDisplay(), applyManualOrder(), commitRename(), connect(), createCard(), customName(), effectiveName() (+21 more)

### Community 4 - "Floating Window App (Swift)"
Cohesion: 0.10
Nodes (23): Bool, Carbon.HIToolbox, Error, AppController, applyHotkey(), configHotkey(), DragStrip, installGlobalHotKey() (+15 more)

### Community 5 - "VS Code Extension Config Schema"
Cohesion: 0.09
Nodes (23): default, description, type, default, description, type, default, description (+15 more)

### Community 6 - "Session Auto-Discovery"
Cohesion: 0.16
Nodes (16): activityCache, capCache(), createDiscovery(), effortCache, encodeProjectDir(), gatherSwarm(), isSafeId(), labelCache (+8 more)

### Community 7 - "Core Project Concepts & Docs"
Cohesion: 0.24
Nodes (21): Project CLAUDE.md — Instructions & Architecture Journal, Agent States: working / idle / needs_input / offline, AI Agent Visualizer — Core Product Concept, Claudy Focan — Character from Dikkenek (François Damiens, avatar identity), Claudy Mark SVG Symbol (Ray-Ban Aviators + Horseshoe Moustache) — defined once, reused everywhere via <use>, DNS Rebinding and CSRF Protection — loopback-only Host + Origin restriction, Hybrid Mode: Auto-discovery (working/idle) + Hook (needs_input red alert), Pixel Art Avatar Derived from Real Photo (background cut, 64x64) (+13 more)

### Community 8 - "Package Manifest & VS Code Extension"
Cohesion: 0.11
Nodes (18): activationEvents, bin, claudy-report, categories, description, displayName, engines, node (+10 more)

### Community 9 - "Config System"
Cohesion: 0.19
Nodes (13): BY_KEY, coerce(), FALSY, fileObj, get(), HOME, load(), meta() (+5 more)

### Community 10 - "Settings Panel UI"
Cohesion: 0.27
Nodes (12): badge(), build(), demoSection(), flash(), hotkeyControl(), loadConfig(), open(), optionRow() (+4 more)

### Community 11 - "Site Terminal Demo"
Cohesion: 0.32
Nodes (10): gif(), line(), play(), post(), set(), snapshot(), spin(), swarmSet() (+2 more)

### Community 12 - "Crypto Donation Panel"
Cohesion: 0.31
Nodes (8): build(), isConfigured(), load(), open(), paymentUri(), qrSvg(), render(), walletCard()

### Community 13 - "UI Screenshot (Demo Image)"
Cohesion: 0.36
Nodes (8): Agent Card Component, Agent Name Label ('Claudy #1', 'Claudy #3'), Claudy Focan Pixel Art Avatar, Claudy Focan Quote (Michael Jackson), Speech Bubble (BD Style), Status Tooltip ('Claudy #3 — en travail'), Agent Claudy UI Screenshot, Working Status ('en travail')

### Community 14 - "Claudy Brand SVG Mark"
Cohesion: 0.36
Nodes (8): Aviator Glasses (Ray-Ban Style), Claudy App Brand Identity, Brow Bar (Barre de Front), Double Bridge (Double Pont), Horseshoe Mustache (Moustache en Fer à Cheval), Left Lens (Teardrop Frame), Right Lens (Teardrop Frame, Mirrored), Claudy SVG Brand Mark

### Community 15 - "Site Favicon & Branding"
Cohesion: 0.43
Nodes (8): Aviator Glasses Motif, Claudy Brand Mark, Claudy Brand Mark, Favicon Color Scheme, Gold on Dark Color Scheme, Horseshoe Mustache Motif, Site Favicon, Site Favicon SVG

### Community 16 - "Claude Code Hook Integration"
Cohesion: 0.47
Nodes (5): CLEAR_EVENTS, localBase(), main(), readStdin(), SET_EVENTS

### Community 17 - "macOS Native Notifications"
Cohesion: 0.33
Nodes (5): UNNotification, UNNotificationPresentationOptions, UNNotificationResponse, UNUserNotificationCenter, Void

### Community 18 - "Claude Mute Utility"
Cohesion: 0.60
Nodes (4): main(), readJson(), SIDECAR, writeJsonAtomic()

### Community 19 - "CLI Report Tool"
Cohesion: 0.60
Nodes (4): main(), parseArgs(), STATES, usage()

### Community 20 - "Avatar Photo (public/)"
Cohesion: 0.40
Nodes (5): Claudy Avatar Face, François Damiens (Claudy Focan), Horseshoe mustache (moustache en fer à cheval), Photographic portrait close-up, Transparent/alpha background (détouré)

### Community 21 - "Install Script"
Cohesion: 0.83
Nodes (3): say(), install.sh script, warn()

### Community 22 - "App Icon Assets"
Cohesion: 0.67
Nodes (4): Aviator Glasses Visual Element, Horseshoe Mustache Visual Element, Dark Squircle Background, Claudy App Icon SVG

### Community 23 - "Pixel Art Reference Photo"
Cohesion: 0.67
Nodes (4): Claudy Focan Character (Dikkenek), Pixel Art Derivation Source, Claudy Focan Reference Photo (François Damiens), Visual Features: Horseshoe Mustache, Receding Hairline

### Community 24 - "Bitcoin Donation QR"
Cohesion: 0.67
Nodes (4): public/donations.json (BTC wallet source), tools/gen-donations.cjs (QR generator), BIP-21 Bitcoin Payment URI Protocol, Bitcoin Donation QR Code

### Community 25 - "Ethereum/EVM Donation QR"
Cohesion: 0.67
Nodes (4): EVM Donation Address, Ethereum / EVM Network, EVM Donation QR Code, EIP-681 Payment URI

### Community 28 - "Avatar Photo (site/)"
Cohesion: 0.67
Nodes (4): Site Claudy Avatar Photo, Horseshoe Mustache Visual Element, Photorealistic Portrait Style, François Damiens (Claudy Focan)

### Community 29 - "OG Social Preview Image"
Cohesion: 0.50
Nodes (4): agent-claudy brand logo (aviator glasses + horseshoe mustache, golden on dark), Feature bullets: Visualiseur local · open source (MIT) · macOS · zéro dépendance, OG Social Preview Image, Tagline: Tes agents Claude Code, en têtes de Claudy.

### Community 31 - "Solana Donation QR"
Cohesion: 1.00
Nodes (3): Solana Donation QR Code, Solana Pay URI, Solana Wallet Address H1Viz1tBoAFjZ1yE6M4cZx8vbiEV2h2mUf3ZTixg2x6p

## Knowledge Gaps
- **94 isolated node(s):** `SET_EVENTS`, `CLEAR_EVENTS`, `SIDECAR`, `STATES`, `build-bar.sh script` (+89 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **16 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `AppController` connect `macOS Menubar App (Swift)` to `macOS Native Notifications`, `Floating Window App (Swift)`?**
  _High betweenness centrality (0.022) - this node is a cross-community bridge._
- **Why does `contributes` connect `VS Code Extension Config Schema` to `Package Manifest & VS Code Extension`?**
  _High betweenness centrality (0.006) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `site/index.html — Landing Page (GitHub Pages)` (e.g. with `Brief — Site Vitrine agent-claudy (Design Doc)` and `README.md — Project Documentation`) actually correct?**
  _`site/index.html — Landing Page (GitHub Pages)` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `SET_EVENTS`, `CLEAR_EVENTS`, `SIDECAR` to the rest of the system?**
  _94 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `macOS Menubar App (Swift)` be split into smaller, more focused modules?**
  _Cohesion score 0.09302325581395349 - nodes in this community are weakly interconnected._
- **Should `Session Focus & Window Management` be split into smaller, more focused modules?**
  _Cohesion score 0.07827260458839407 - nodes in this community are weakly interconnected._
- **Should `Frontend App Logic (public/)` be split into smaller, more focused modules?**
  _Cohesion score 0.11051693404634581 - nodes in this community are weakly interconnected._