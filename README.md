# SchulwegSafe

**SchulwegSafe** zeigt mögliche Schulwege und historische Unfallereignisse. Berlin und Baden-Württemberg können mit demselben App-Paket als eigene Instanzen eingerichtet werden.

Die App ist für die Verwendung im [Open Data App Store](https://open-data-app-store.de/) gemacht und entspricht der [Open Data App](https://open-data-apps.github.io/open-data-app-docs/open-data-app-spezifikation/).

Mehr zu Open Data Apps unter https://github.com/open-data-apps

---

## Funktionen

Die App ist eine Single Page Application (Webapp) mit:

- Logo-Anzeige
- Menü
- Seiten für Impressum, Datenschutz, Beschreibung, Kontakt, Hauptinhalt
- Inhaltsbereich
- Fußzeile

Die Konfiguration wird vom ODAS geladen. Die App zeigt folgende Inhalte:

- **Schulsuche**: Fehlertolerante Suche nach Schulname, Ort, Adresse, Postleitzahl und Schulform. Bezirk und Ortsteil sind durchsuchbar, wenn die Quelle sie liefert. Die Trefferzahl zeigt, wie viele passende Schulen es gibt. „Weitere anzeigen“ erweitert die Vorschläge in Schritten zu acht.
- **Kartenansicht**: Interaktive Leaflet-Karte mit OpenStreetMap-Kacheln. Der Startausschnitt richtet sich nach den geladenen Schulen.
- **Unfallauswertung**: Laden von Unfallereignissen aus einer CSV-Datei, optional im ZIP
- **Filterung**: Schulwegrelevante Unfälle mit Fuß- oder Radbezug an Werktagen zu Schulwegzeiten
- **Heatmap und Einzelpunkte**: Darstellung der Unfallpunkte im Umfeld einer ausgewählten Schule
- **Startadresse**: Suche einer Startadresse per Nominatim, Kartenklick oder Standortfunktion
- **Routing**: Konfigurierter Dienst oder öffentlicher OSRM-Autodienst als Primärdienst; bei Fehler oder unbrauchbarer Route folgt automatisch genau ein FOSSGIS-Versuch, Fuß und Rad überspringen den öffentlichen Autodienst
- **Routenauswertung**: Distanz, Dauer und historische Unfallpunkte bis 50 m neben der gesamten Route. Bei vollständig erfasster Kinderbeteiligung erscheinen zusätzlich die Kinderkennzahl und der gewichtete Score.
- **Standort-Hinweise**: Ladeanzeige, robuster zweiter Ortungsversuch und verständliche Meldungen bei Browserfreigabe, Desktop-Einschränkungen oder mobilen Standortdiensten

---

## Für wen ist diese App?

Die App richtet sich an Eltern, Schülerinnen und Schüler sowie an Schulen und Kommunen. Für die Bedienung ist kein spezielles Datenwissen erforderlich.

---

## Datenformat

Die App verarbeitet zwei externe Datenquellen:

- **Schuldaten** als JSON-Liste, Objekt mit `schools`, `data` oder `results` oder als GeoJSON-FeatureCollection mit WGS84-Punkten.
- **Unfalldaten** als CSV, optional in einem ZIP. Kernfelder sind `UJAHR`, `UWOCHENTAG`, `USTUNDE`, `IstRad`, `IstFuss`, `XGCSWGS84` und `YGCSWGS84`. `IstKind` ist optional. Bei fehlenden oder unvollständigen Angaben verwendet die App die Anzeige mit Fallzahlen.

Die ZIP-Datei wird im Browser mit JSZip gelesen. Standard lädt die App beide Quellen
direkt. Über den Konfigurationsschalter `proxyAktiv` (Default `nein`) können die Abrufe
alternativ über den ODAS-Proxy laufen: Seit dem Plattform-Update vom 2026-08-24 erlaubt
der Proxy mehrere konfigurierte Quelle-Origin gleichzeitig, also hier GitHub-Raw und
OpenGeodata.NRW. Die öffentlichen Schul- und Unfalldatensätze werden weiterhin mit
konfigurierbarer Gültigkeit (`cacheTtlStunden`, Standard 24 Stunden) in IndexedDB
zwischengespeichert.

---

## Kompatible Datensätze

| Konfiguration | Beschreibung | Beispiel |
| ------------- | ------------ | -------- |
| `apiurls.schulen` | JSON-Datei oder WFS-Abfrage mit GeoJSON | [Standarddaten Baden-Württemberg (JSON)](https://raw.githubusercontent.com/Datenschule/schulscraper-data/master/schools/baden-wuerttemberg.json) |
| `apiurls.unfallatlas` | Unfallereignisse als CSV oder CSV im ZIP | [Standarddaten Unfallatlas 2024 (ZIP)](https://www.opengeodata.nrw.de/produkte/transport_verkehr/unfallatlas/Unfallorte2024_EPSG25832_CSV.zip) |
| `routeServiceUrl` | Eigener Routing-Service mit `mode` (POST) oder passend vorbereitetem OSRM-Endpunkt | leer: öffentlicher OSRM-Dienst nur für Auto; Fuß/Rad überspringen ihn, FOSSGIS wird direkt genutzt |
| `geocodingServiceUrl` | Nominatim-kompatible Such-URL | leer für den öffentlichen Standard mit Suche per Enter oder „Route berechnen“ |

### Instanz für Berlin

- `apiurls.schulen` erhält die vollständige WFS-Abfrage, die die Schulstandorte als GeoJSON liefert. [WFS-Abfrage](https://gdi.berlin.de/services/wfs/schulen?service=WFS&version=2.0.0&request=GetFeature&typeNames=schulen%3Aschulen&count=2000&outputFormat=application%2Fjson&srsName=EPSG%3A4326) · [Katalogeintrag](https://daten.berlin.de/datensaetze/schulen-wfs-ebc64e18)
- `apiurls.unfallatlas` erhält die CSV-Adresse auf dem Download-Server des Amts für Statistik Berlin-Brandenburg. [Unfall-CSV 2021](https://download.statistik-berlin-brandenburg.de/c2b6d25afa19b607/8d9164595b8b/AfSBBB_BE_LOR_Strasse_Strassenverkehrsunfaelle_2021_Datensatz.csv) · [Katalogeintrag](https://daten.berlin.de/datensaetze/strabenverkehrsunfalle-nach-unfallort-in-berlin-2021)
- Setze `proxyAktiv` auf `nein`. Der Browser ruft beide Quellen direkt ab. Wenn die Unfallquelle ausfällt, bleiben Schulsuche und Routing nutzbar und die Unfallanzeige meldet den Ausfall.

---

### Systemvoraussetzungen

- Docker / Docker Compose
- Make
- Alternativ: VS Code Live Server für lokale Frontend-Tests

Die Entwicklung wurde unter Windows getestet.

### Starten

```bash
make build up
```

Die App wird gestartet und steht auf Port 8089 zur Verfügung: http://localhost:8089

Weil die App mit localhost gestartet wird, kann die Konfiguration lokal geladen werden.

### Lokale Entwicklung mit VS Code Live Server

Alternativ kann die App mit VS Code Live Server aus der Projektwurzel gestartet werden. Öffne dann `http://127.0.0.1:<live-server-port>/app/`; Live Server nutzt standardmäßig Port `5500`, projektlokal kann aber z.B. `5501` gesetzt sein.

Empfohlene ODAS-Einstellungen:

```json
{
  "liveServer.settings.host": "127.0.0.1",
  "liveServer.settings.root": "/",
  "liveServer.settings.file": "app/index.html"
}
```

`liveServer.settings.root` sollte für ODAS-Apps normalerweise `/` bleiben, damit `app/` und `odas-config/` gleichzeitig erreichbar sind. `getConfigUrl()` in `app/app-base.js` erkennt `localhost`/`127.0.0.1` automatisch und lädt dann `odas-config/config.json` direkt; dafür ist keine manuelle Anpassung mehr nötig, auch nicht vor ZIP-Erstellung und ODAS-Live-Auslieferung.

---

## Einsatzumgebungen

| Umgebung    | Start oder Auslieferung             | Konfiguration                        | Datenabruf                   |
| ----------- | ----------------------------------- | ------------------------------------ | ----------------------------- |
| Entwicklung | `make up` / `http://localhost:8090` | `odas-config/config.json`            | direkt                       |
| Standalone  | `STANDALONE=true make up`           | `odas-config/config.json`            | direkt                       |
| ODAS        | `make zip` / Veröffentlichung      | vom ODAS erzeugter Endpunkt `config` | direkt                       |

`make zip` erzeugt das Liefer-ZIP mit `app/`, `assets/`, `app-package.json` und `CHANGELOG.md`. Das ZIP ist ein Bauartefakt und wird nicht mitversioniert, sondern bei Bedarf mit `make zip` erzeugt.

Entwicklung und Standalone verwenden dieselbe lokale Datei `odas-config/config.json`. Der Config-Loader in `app/app-base.js` lädt sie auf `localhost` direkt unter `odas-config/config.json`. Bei einem Standalone-FQDN fragt er stattdessen `/config` ab; Nginx liefert dort über `nginx.conf` dieselbe gemountete Datei aus.

## Standalone-Betrieb hinter Traefik

Für den Standalone-Betrieb wird ein bereits vorhandener Traefik-Reverse-Proxy vorausgesetzt. Die App selbst liefert HTTP intern auf Port `80`; Traefik übernimmt FQDN, HTTPS-Zertifikat und Weiterleitung. Der App-Container veröffentlicht dabei keinen Host-Port.

Vor dem Start:

1. In `docker-compose.standalone.yml` den Platzhalter-FQDN `app1.example.com` durch den echten Hostnamen ohne Protokoll oder Pfad ersetzen.
2. `odas-config/config.json` an Betreiber, Datenquellen und rechtliche Texte anpassen.
3. Prüfen, dass Traefik das externe Docker-Netzwerk `proxynet`, den EntryPoint `websecure` und den Zertifikatsresolver `letsencrypt` verwendet.

Starten:

```bash
STANDALONE=true make up
```

Weitere Befehle:

```bash
STANDALONE=true make logs
STANDALONE=true make config
STANDALONE=true make ps
STANDALONE=true make down
```

Ohne `STANDALONE=true` verwenden dieselben Make-Ziele ausschließlich `docker-compose.yml` für die Entwicklung.

### Aufbau der App

Der Inhaltsbereich wird in `app/app.js` erstellt. App-spezifisches Styling liegt in `app/app.css`.

### Wichtige Dateien

| Datei | Beschreibung |
| ----- | ------------ |
| `app/app.js` | Hauptlogik: Datenladen, Aufbereitung, Karte, Filter, Bewertung |
| `app/app.css` | App-spezifisches Layout und Styling |
| `app-package.json` | App-Metadaten und Instanz-Konfiguration für ODAS |
| `assets/schema.json` | Schema der ausgewerteten Unfallatlas-Kernfelder |
| `assets/odas-app-icon.svg` | App-Icon |
| `odas-config/config.json` | Lokale Konfiguration für die Entwicklung |

---

## Kartenfunktion

Die App verwendet [Leaflet.js](https://leafletjs.com/) und [Leaflet.heat](https://github.com/Leaflet/Leaflet.heat). Die Karte nutzt OpenStreetMap-Kacheln und benötigt keinen Karten-API-Key. Hinweise zur Kartengrundlage und zum Routing sowie der kompakte Link [OpenStreetMap-Kartenfehler melden](https://www.openstreetmap.org/fixthemap) stehen direkt unter der Karte.

Der Geocoding-Dienst bevorzugt Treffer im Ausschnitt der geladenen Schulstandorte. Bei leerem `geocodingServiceUrl` wird der öffentliche Dienst `nominatim.openstreetmap.org` erst mit Enter oder „Route berechnen“ abgefragt. Für den öffentlichen Dienst gilt die [Nominatim-Nutzungsrichtlinie](https://operations.osmfoundation.org/policies/nominatim/), einschließlich der Begrenzung auf eine Anfrage pro Sekunde für die gesamte Anwendung. Ein eigener Dienst kann Vorschläge nach vier Zeichen und 450 ms Tipp-Pause unterstützen.

### Routing und automatischer FOSSGIS-Versuch

Ein gesetztes `routeServiceUrl` wird als primärer Routingdienst verwendet. Bleibt die Einstellung – wie im Standard – leer, nutzt die App `router.project-osrm.org` ausschließlich für Autorouten. Fuß- und Radwege überspringen diesen öffentlichen Autodienst; ein anderes Profilwort in der OSRM-URL ändert das zugrunde liegende Wegenetz nicht.

- Liefert ein geeigneter Primärdienst einen Fehler oder keine nutzbare Route, versucht die App automatisch genau einmal `routing.openstreetmap.de` (FOSSGIS).
- Bei leerem `routeServiceUrl` gehen Fuß- und Radwege direkt einmal an den geeigneten FOSSGIS-Dienst, statt den öffentlichen OSRM-Autodienst aufzurufen.
- Ein abgebrochener Routingaufruf löst keinen Ersatzversuch aus. Gibt auch der FOSSGIS-Versuch keine nutzbare Route zurück, zeigt die App keinen Score.
- Der automatische Versuch verändert `routeServiceUrl` oder die ODAS-Instanzkonfiguration nicht.

Sobald Schule und Startpunkt vorliegen, kann eine Route berechnet werden – nach Auswahl einer Adresse, Nutzung des Standort-Knopfs, einem Kartenklick oder beim Öffnen eines geteilten Links mit Koordinaten. Die öffentlichen FOSSGIS-Pfade `routed-foot`, `routed-bike` und `routed-car` verwenden getrennte Profile. Ein eigener Nicht-OSRM-Dienst erhält einen JSON-POST mit `from`, `to`, `schoolId` und `mode` (`foot`, `bike`, `car`). Ein eigener OSRM-Endpunkt muss selbst das zum Modus passende Wegenetz bereitstellen.

**Nutzungsbedingungen:** Für den öffentlichen [FOSSGIS-Routingdienst](https://routing.openstreetmap.de/about.html) gelten die [FOSSGIS-Nutzungsbedingungen](https://www.fossgis.de/arbeitsgruppen/osm-server/nutzungsbedingungen/), unter anderem eine Begrenzung auf höchstens eine Anfrage pro Sekunde, kein hohes Verkehrsaufkommen und keine gewerbliche Nutzung als wesentlicher Teil eines Angebots. Es gibt keine Verfügbarkeitsgarantie. Betreiber müssen die jeweils geltenden Bedingungen und die Eignung für ihren Einsatz selbst prüfen. Die App begrenzt Anfragen pro geöffneter Seite; das begrenzt nicht die Summe über alle Besucher und Browser-Tabs.

### Übertragung personenbezogener Angaben an Dritte

Adresssuche und Routenberechnung übertragen Angaben, die Rückschlüsse auf Wohnort und Schulweg zulassen:

| Funktion | Empfänger (Standard) | Übertragene Daten |
| --- | --- | --- |
| Adresssuche | `nominatim.openstreetmap.org` | Bestätigter Suchtext, gegebenenfalls Schulort und Ausschnitt der Schulstandorte |
| Autorouten bei leerem `routeServiceUrl` | `router.project-osrm.org` | Koordinaten von Startpunkt und Schule im URL-Pfad |
| FOSSGIS-Routing | `routing.openstreetmap.de` | Start- und Zielkoordinaten; Fuß-/Radwege bei leerem `routeServiceUrl` und einmaliger Ersatzversuch nach einem Fehler oder einer unbrauchbaren Route |
| Eigener Primärdienst | konfigurierte `routeServiceUrl` | Start- und Zielkoordinaten sowie Wegtyp (`foot`, `bike`, `car`) |

Sobald Schule und Startpunkt vorliegen, kann die Route durch eine Adressauswahl, den Standort-Knopf, einen Kartenklick oder einen geteilten Link mit Koordinaten ausgelöst werden. Bei Nutzung des Standort-Knopfs ist der Startpunkt die tatsächliche Position des Geräts. Die Browser- beziehungsweise Betriebssystemfreigabe für den Gerätestandort ist davon unabhängig: Sie steuert den Standortzugriff und ist keine gesonderte Freigabe der anschließenden Übertragung an einen Routingdienst.

Bei externen Anfragen werden technisch bedingt auch IP-Adresse und Browserkennung übertragen. Die App zeigt keine eigene Einwilligungsabfrage an und legt keinen app-spezifischen Einwilligungsstatus an. Die verantwortliche Stelle jeder konkreten Instanz muss die Rechtsgrundlage für diese Übermittlungen und ihre Informationspflichten selbst prüfen; diese technische Dokumentation nimmt keine rechtliche Bewertung vor.

Bei vollständig erfasster Kinderbeteiligung kann der Score Werte von 0 bis 100 annehmen. Kinderbeteiligung, Fuß-/Radbezug und neuere Unfälle erhöhen das Gewicht der Treffer. Sowohl die Berliner CSV 2021 als auch der Standarddownload des Unfallatlas 2024 enthalten kein Kindermerkmal. Für diese Quellen zeigt die App die gezählten historischen Unfallpunkte und Routenlängen.

## Datenquellen und Attribution

- Standard-Schuldaten für Baden-Württemberg von JedeSchule / Datenschule, CC0
- Standard-Unfalldaten aus dem Unfallatlas der Statistischen Ämter des Bundes und der Länder, bereitgestellt über OpenGeodata.NRW, Datenlizenz Deutschland Namensnennung 2.0
- Berliner Beispieldaten von der Senatsverwaltung für Stadtentwicklung, Bauen und Wohnen (Schulen, Datenlizenz Deutschland Zero 2.0) und vom Amt für Statistik Berlin-Brandenburg (Unfälle 2021, CC BY laut Katalog)
- Kartendaten: OpenStreetMap-Mitwirkende, ODbL
- Geocoding und Routing: OpenStreetMap/Nominatim und konfigurierbare Routingdienste; automatischer FOSSGIS-Ersatzdienst für Fuß-/Radwege und nach einem fehlgeschlagenen oder unbrauchbaren Primärversuch ([FOSSGIS](https://routing.openstreetmap.de/about.html))
- [OpenStreetMap-Kartenfehler melden](https://www.openstreetmap.org/fixthemap)

---

## Beim Aufruf kontaktierte Drittanbieter

Je nach Nutzung und Instanzkonfiguration werden folgende externe Server kontaktiert:

- `tile.openstreetmap.org` — Kartenkacheln; technisch bedingt werden IP-Adresse und Browserkennung übermittelt.
- `nominatim.openstreetmap.org` — Adresssuche mit bestätigtem Suchtext, Schulort und Ausschnitt der Schulstandorte.
- `router.project-osrm.org` — öffentliche Autorouten-Instanz, nur für den Wegtyp Auto bei leerem `routeServiceUrl`.
- `routing.openstreetmap.de` — FOSSGIS-Routing für Fuß- und Radwege bei leerem `routeServiceUrl` sowie als einmaliger automatischer Ersatzversuch nach einem Fehler oder einer unbrauchbaren Route; [Datenschutz](https://www.fossgis.de/datenschutzerklärung/) und [Nutzungsbedingungen](https://www.fossgis.de/arbeitsgruppen/osm-server/nutzungsbedingungen/).

Bei externen Anfragen werden technisch bedingt IP-Adresse und Browserkennung übermittelt. Ein eigener Geocoding- oder Routing-Endpunkt kann die jeweiligen öffentlichen Dienste ersetzen. Schul- und Unfalldaten werden abhängig von `proxyAktiv` direkt oder über den ODAS-Proxy abgerufen.

Diese Anbieter bleiben auch im Standalone-Betrieb extern; ein vollständig autarker Betrieb ohne Internetzugang ist derzeit nicht möglich. Alle Programmbibliotheken werden lokal aus `app/vendor/` ausgeliefert und nicht mehr extern geladen.

## Regressionstests

```bash
node --test tests/*.test.cjs
```

Die Menüanimation wird zusätzlich mit einem bereits installierten Playwright und Chrome geprüft (keine zusätzliche App-Abhängigkeit):

```bash
PLAYWRIGHT_MODULE=/pfad/zur/playwright-installation node --test tests/menu.browser.cjs
```

Der Browsertest prüft sichtbare Öffnungs-/Schließbewegung auf Desktop und Mobil, reduzierte Bewegung, Fokus, Escape, Hintergrundklick, Menünavigation und wiederholtes Öffnen.

Die Tests verwenden die tatsächliche App-Logik; nur Browser-Oberfläche und externe Netzantworten werden isoliert. Geprüft werden Modus-Sperre, automatische Routing-Fallbacks, Ratenbegrenzung, verworfene oder abgebrochene Routen, Adresssuche sowie Schulsuche und Cache-Aufbereitung.

Die Korrektur des Quellnamens `…sterfeldschule Grundschule Vaihingen` ist auf die bekannte ID `BW-129123` und genau diesen defekten Namen begrenzt. Referenz: [Landeshauptstadt Stuttgart – Österfeldschule](https://www.stuttgart.de/organigramm/adresse/oesterfeldschule), geprüft am 08.10.2026. Andere Namen/Auslassungszeichen werden nicht geraten oder pauschal ersetzt. Mehrteilige Suchanfragen müssen mit allen Begriffen zur Schule passen.

## Autor

(C) 2026, Ondics GmbH

## Lizenz

Der App-Code steht unter der [MIT-Lizenz](LICENSE), © 2026 Ondics GmbH. Mitgelieferte Bibliotheken unter `app/vendor/` behalten ihre eigenen Lizenzen; Versionen, Herkunft und vollständige Lizenztexte stehen in [`app/vendor/THIRD-PARTY-NOTICES.md`](app/vendor/THIRD-PARTY-NOTICES.md). Daten und Bilder aus den angebundenen Quellen behalten die Rechte der jeweiligen Quelle; die MIT-Lizenz gilt nicht für sie.
