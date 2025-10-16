# Gladiator Tracker – PWA Bundle

Dieses Paket enthält:
- `index.html` (deine komplette App – deutsch, mit allen Funktionen)
- `manifest.json` (PWA-Manifest)
- `sw.js` (Service Worker für Offline)
- `icons/` (App-Icons mit deinem Logo)

## Deployment – GitHub **neu aufsetzen**
**Variante A: Alles löschen & neu hochladen (GitHub App am iPhone)**
1. In der GitHub-App ins alte Repo gehen → **⋯** → **Delete this repository** (oder auf `Settings → Danger Zone → Delete this repository`).
2. Neues **Public** Repo erstellen: z. B. `gladiator-tracker`.
3. Reiter **Code** → **Add file → Upload files** → den Inhalt aus diesem Zip **direkt** hochladen (nicht in Unterordner).
4. Commit bestätigen.

**Variante B: Repo behalten, nur Dateien ersetzen**
1. Im Repo: **Add file → Upload files** → alle Dateien aus diesem Zip markieren → hochladen.
2. „**Commit changes**“ → vorhandene Dateien überschreiben.

## GitHub Pages aktivieren
`Settings → Pages → Build and deployment → Source: Deploy from a branch`
- Branch: `main`
- Folder: `/ (root)`
- Speichern. Nach kurzer Zeit erscheint die **Live‑URL** oben.

## iPhone als App installieren
1. Live‑URL in **Safari** öffnen.
2. Teilen‑Icon → **Zum Home-Bildschirm** → **Hinzufügen**.

## Backup
Alle Daten bleiben nur auf deinem Gerät (localStorage, Key `gladiatorTracker_personal_v2`). Export/Import über den Tab **Import**.
