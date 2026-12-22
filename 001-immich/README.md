# 001 – Google Fotos kündigen: Immich auf dem eigenen Server

**Video:** [Link folgt nach Veröffentlichung]
**Gedreht mit:** Immich [Versionsnummer eintragen] · Stand: [Datum eintragen]

In diesem Video installieren wir [Immich](https://immich.app) mit Docker Compose,
verbinden die Handy-App, holen die Fotos aus Google Fotos und richten das Backup ein.

Maßgeblich ist immer die offizielle Anleitung:
<https://docs.immich.app/install/docker-compose>

---

## 1. Voraussetzungen

Laut [offizieller Anforderungsseite](https://docs.immich.app/install/requirements):

| Bereich | Minimum | Empfohlen |
| --- | --- | --- |
| Betriebssystem | 64-Bit-Linux (z. B. Debian, Ubuntu) | – |
| Arbeitsspeicher | 6 GB | 8 GB |
| Prozessorkerne | 2 | 4 |

Wichtige Hinweise aus der Anleitung:

- **Ältere Prozessoren:** Seit Immich v3 braucht der Machine-Learning-Container auf
  amd64 die Mikroarchitektur **x86-64-v2** (die meisten CPUs ab etwa 2012).
  In einer **VM** einen passenden CPU-Typ wählen (z. B. `x86-64-v2` oder `host`).
- **Datenbank:** `DB_DATA_LOCATION` am besten auf eine lokale SSD legen –
  **nie auf ein Netzlaufwerk**.
- **Proxmox-Nutzer:** Docker in einem LXC-Container wird nicht empfohlen, eine VM
  funktioniert gut.
- **Speicherplatz:** Vorschaubilder und umgewandelte Videos brauchen etwa 10–20 %
  zusätzlich zur Größe deiner Mediathek.
- **Docker:** die offizielle Docker Engine aus dem Docker-Repository verwenden,
  nicht das alte `docker.io`-Paket der Distribution. Immich braucht den Befehl
  `docker compose` (mit Leerzeichen), nicht `docker-compose`.

## 2. Installation

```bash
mkdir ~/immich-app
cd ~/immich-app

wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O .env https://github.com/immich-app/immich/releases/latest/download/example.env

nano .env
```

In der `.env` diese Werte anpassen – die übrigen Zeilen bleiben, wie sie sind:

| Variable | Was eintragen | Hinweis |
| --- | --- | --- |
| `UPLOAD_LOCATION` | Ordner für deine Fotos, z. B. `/srv/immich/library` | neuer Ordner mit genug freiem Platz |
| `DB_DATA_LOCATION` | Ordner für die Datenbank, z. B. `/srv/immich/postgres` | lokale SSD, kein Netzlaufwerk |
| `DB_PASSWORD` | eigenes Passwort statt `postgres` | **nur A–Z, a–z und 0–9**, keine Sonderzeichen oder Leerzeichen |
| `TZ` | `Europe/Berlin` | die Raute (`#`) am Zeilenanfang entfernen |
| `IMMICH_VERSION` | Standard `v3` lassen oder eine feste Version eintragen | |

Passwort aus Buchstaben und Ziffern erzeugen:

```bash
openssl rand -hex 24
```

Container starten und prüfen:

```bash
docker compose up -d
docker compose ps
```

Danach im Browser öffnen: `http://<IP-deines-Servers>:2283`
Das **erste Konto**, das du anlegst, wird Administrator.

## 3. Handy-App

1. Immich-App aus dem App Store bzw. Google Play installieren.
2. Serveradresse eintragen: `http://<IP-deines-Servers>:2283`
3. Anmelden, in der Sicherung die gewünschten Alben (meist „Kamera“) auswählen und
   die Sicherung einschalten.

> So eingerichtet sichert das Handy nur im Heimnetz. Sicherer Fernzugriff ohne
> Portfreigabe kommt in Video 005.

## 4. Fotos aus Google Fotos importieren

**Export bei Google:**

1. <https://takeout.google.com> öffnen.
2. Alles abwählen, nur **Google Fotos** auswählen.
3. Als Format **ZIP**, als Dateigröße **50 GB** wählen und den Export erstellen.
4. Warten, bis Google per Mail Bescheid gibt (je nach Menge Stunden bis Tage), dann
   **alle** ZIP-Dateien in einen Ordner herunterladen.

**Import mit [immich-go](https://github.com/simulot/immich-go)** (Community-Projekt,
nicht von Immich selbst):

1. In Immich: Profilbild → Kontoeinstellungen → **API-Schlüssel** → neuen Schlüssel
   erstellen. Den Schlüssel wie ein Passwort behandeln.
2. immich-go für dein Betriebssystem von den
   [Releases](https://github.com/simulot/immich-go/releases) herunterladen.
3. Auf dem Rechner mit den ZIP-Dateien ausführen:

```bash
immich-go upload from-google-photos --server=http://<IP-deines-Servers>:2283 --api-key=<DEIN_API_SCHLUESSEL> /pfad/zu/takeout-*.zip
```

4. Ergebnis in Immich prüfen (Datum, Orte, Alben).
5. Den API-Schlüssel danach wieder löschen.

> **Fotos bei Google erst löschen, wenn alles kontrolliert ist und ein Backup des
> Servers existiert.**

## 5. Backup

Laut [Backup-Anleitung](https://docs.immich.app/administration/backup-and-restore):

- Immich empfiehlt die **3-2-1-Regel**: 3 Kopien, 2 verschiedene Speicher, 1 Kopie
  außer Haus.
- Immich erstellt **automatisch Datenbank-Sicherungen**: standardmäßig täglich um
  2:00 Uhr, die letzten 14 werden aufbewahrt, abgelegt in `UPLOAD_LOCATION/backups`.
  Einstellbar unter Administration → Einstellungen → Database Dump Settings.
- Diese Sicherungen enthalten **nur die Metadaten, keine Fotos**.
- Deshalb den **kompletten `UPLOAD_LOCATION`-Ordner** sichern. Unverzichtbar sind
  mindestens `library`, `upload` und `profile`.
- Wiederherstellen der Datenbank: Administration → Maintenance →
  „Restore database backup“.

Ausführliches Backup-Konzept: Video 006.

## 6. Häufige Fehler

| Fehlermeldung / Problem | Lösung |
| --- | --- |
| `unknown shorthand flag: 'd' in -d` oder `permission denied` auf `.env` | Veraltete Docker-Version, z. B. das `docker.io`-Paket. Offizielle Docker Engine installieren. |
| Fehler zu `start_interval` im Healthcheck | Braucht Docker Engine v25 oder neuer. Docker aktualisieren oder die Zeile `start_interval` im Abschnitt `database` der `docker-compose.yml` auskommentieren. |
| Container starten nicht, Datenbankfehler | Prüfen, ob `DB_PASSWORD` nur Buchstaben und Ziffern enthält. |
| `docker-compose: command not found` oder Validierungsfehler | `docker compose` mit Leerzeichen verwenden. |
| Gesichtserkennung und Suche funktionieren nicht (VM) | CPU-Typ der VM auf `x86-64-v2` oder `host` stellen. |

Dein Fehler ist nicht dabei? [Issue öffnen](https://github.com/serverhausmeister/videos/issues/new/choose).

## Links

- Immich: <https://immich.app>
- Offizielle Dokumentation: <https://docs.immich.app>
- immich-go: <https://github.com/simulot/immich-go>
- Google Takeout: <https://takeout.google.com>
