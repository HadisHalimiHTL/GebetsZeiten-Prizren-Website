# Nur Prizren — Gebetszeiten & Qibla

Eine statische, sichere Web-App für die **Gebetszeiten in Prizren (Kosovo)** inklusive **Qibla-Kompass**, **Tasbih-Zähler**, **Quran-Versen / Duas** und den **islamischen Feiertagen 2026 (BIK)**.

## Live auf GitHub Pages veröffentlichen (100% kostenlos & Read-Only)

1. Erstelle auf GitHub ein neues **öffentliches** Repository (z. B. `prizren-gebetszeiten`).
2. Lade die HTML-Datei als **`index.html`** in das Hauptverzeichnis (`/`) hoch.
3. Gehe zu **Settings → Pages → Build and deployment**:
   - Source: `Deploy from a branch`
   - Branch: `main` / Ordner: `/ (root)` → **Save**.
4. Nach ~1–2 Minuten ist deine Seite weltweit erreichbar unter:
   `https://<dein-github-name>.github.io/prizren-gebetszeiten/`

## Maximale Sicherheit (jeder kann lesen, niemand kann ändern)

- **Kein Backend / keine Datenbank:** Es gibt keinen Server, keinen Login und keine Datenbank, die gehackt werden könnte.
- **2FA aktivieren:** Aktiviere in deinen GitHub-Kontoeinstellungen unbedingt die **Zwei-Faktor-Authentifizierung (Passkey oder Authenticator-App)**.
- **Branch Protection / Ruleset auf `main`:**
  - *Settings → Rules → Rulesets → New branch ruleset*
  - Ziel-Branch: `main`
  - Aktiviere: **Restrict deletions**, **Block force pushes**, und **Require a pull request before merging** (so kann niemand versehentlich oder unbefugt direkt auf `main` pushen).
- **HTTPS erzwingen:** Stelle sicher, dass unter *Settings → Pages* der Haken bei **Enforce HTTPS** gesetzt ist.
- **Keine Geheimnisse im Repo:** Speichere niemals Passwörter, Tokens oder private API-Keys im Code.

## Qibla-Daten (Prizren, Kosovo)
- **Koordinaten:** `42.2153° N, 20.7415° E`
- **Qibla-Winkel (Geografisch / True North):** `136,5° Südost (SO)`
- **Magnetische Peilung (Kompass 2026):** `131,2°` (Missweisung ca. `+5,3° O`)
- **Distanz zur Kaaba:** `2.916 km`
