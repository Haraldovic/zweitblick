# zweitblick – Landingpage (Entwurf)

Statische Seite, eine einzige Datei: `index.html`. Kein Build, keine Abhängigkeiten.

## Auf GitHub Pages veröffentlichen

1. Neues Repository anlegen und `index.html` (und diese README) hochladen.
2. Im Repo: **Settings → Pages** → Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)` → Save.
3. Nach 1–2 Minuten ist die Seite unter `https://<dein-name>.github.io/<repo>/` erreichbar.

## Eigene Subdomain (z. B. zweitblick.deinedomain.de)

1. Bei deinem Domain-Anbieter einen **CNAME-Eintrag** anlegen:
   `zweitblick` → `<dein-name>.github.io`
2. In GitHub unter **Settings → Pages → Custom domain** die Subdomain eintragen und speichern.
3. Sobald das Zertifikat da ist: **Enforce HTTPS** anhaken.

## Hinweis

Die Seite ist ein Entwurf und für Suchmaschinen gesperrt (`noindex`).
Vor dem echten Start entfernen und Impressum, Datenschutz, Fotos und Buchungslinks ergänzen.
