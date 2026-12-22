# Serverhausmeister – Begleitmaterial zu den Videos

Hier liegen alle Befehle, Konfigurationsdateien und Links aus den Videos von
**[Serverhausmeister auf YouTube](https://www.youtube.com/@Serverhausmeister)** –
zum Kopieren statt Abtippen.

> Deine Daten. Dein Server. Verständlich erklärt.

## Videos

| Ordner | Video | Status |
| --- | --- | --- |
| [`001-immich`](001-immich/) | Google Fotos kündigen: Immich auf dem eigenen Server | in Arbeit |
| `002-homeserver-tour` | Was läuft auf meinem Homeserver? | geplant |
| `003-hardware-kaufberatung` | Der richtige Homeserver: Mini-PC, NAS oder alter PC? | geplant |
| `004-docker-grundlagen` | Docker und Docker Compose einfach erklärt | geplant |
| `005-fernzugriff` | Sicher von unterwegs zugreifen, ohne Portfreigabe | geplant |
| `006-backup-3-2-1` | 3-2-1-Backup für den Homeserver | geplant |
| `007-vaultwarden` | Vaultwarden: Passwortmanager selbst hosten | geplant |
| `008-paperless-ngx` | Paperless-ngx Schritt für Schritt | geplant |

Für jedes neue Video gibt es eine Vorlage in [`000-vorlage`](000-vorlage/).

## Bevor du loslegst

- **Versionen prüfen:** Software ändert sich. In jedem Ordner steht, mit welcher
  Version das Video gedreht wurde. Wenn sich seitdem etwas geändert hat, gilt die
  offizielle Anleitung des jeweiligen Projekts.
- **Befehle verstehen, nicht blind kopieren:** Lies jeden Befehl, bevor du ihn
  ausführst – besonders, wenn er mit `sudo` beginnt.
- **Keine echten Zugangsdaten veröffentlichen:** Passwörter, API-Schlüssel und
  echte `.env`-Dateien gehören nie in ein öffentliches Repository. Die
  [`.gitignore`](.gitignore) schützt dich vor den häufigsten Fehlern, wenn du dieses
  Repository für dich kopierst.
- **Backup zuerst:** Bevor du an einem laufenden System etwas änderst, sichere es.

## Fehler gefunden?

Ein Befehl funktioniert nicht oder eine Anleitung ist veraltet? Öffne ein
[Issue](https://github.com/serverhausmeister/videos/issues/new/choose) – am besten mit der Vorlage „Befehl funktioniert
nicht“. Korrekturen landen auch im angehefteten Kommentar unter dem Video.

## Lizenz

Die Befehle und Konfigurationsbeispiele stehen unter der [MIT-Lizenz](LICENSE).
Du darfst sie frei verwenden, auch für eigene Projekte. Alle Angaben ohne Gewähr.
