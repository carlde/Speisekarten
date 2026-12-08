# Speisekarten Ulm

Durchsuchbare Speisekarten-Seite für Restaurants in Ulm und Umgebung.
Stand: 8. Dezember 2026, 29 Restaurants.

## Deploy

Bei jedem Push auf `main` lädt GitHub Actions die Seite per FTP auf den
Server hoch (Workflow `.github/workflows/deploy.yml`).

Dafür in GitHub unter Settings → Secrets and variables → Actions
folgende Secrets eintragen:

- `FTP_SERVER` – FTP-Server, z. B. `ftp.example.de`
- `FTP_USERNAME` – FTP-Benutzername
- `FTP_PASSWORD` – FTP-Passwort
- `FTP_SERVER_DIR` – Zielordner auf dem Server, z. B. `/public_html/speisekarten/`
