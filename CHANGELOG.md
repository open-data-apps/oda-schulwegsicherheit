# Changelog

## 1.42.3 - 2026-12-08

- Die Schulsuche erkennt vertauschte Buchstaben auch in Wortanfängen. Exakte Treffer erhalten Vorrang. Einzelbuchstaben in Schulnamen erzeugen keine unscharfen Treffer mehr.
- Die Vorschläge zeigen die Trefferzahl und lassen sich schrittweise erweitern. Bezirk und Ortsteil sind durchsuchbar, wenn die Datenquelle sie liefert.

## 1.42.2 - 2026-12-08

- Links zur Schule zeigen das Schulumfeld. Ein Startpunkt aus einem geteilten Link wird nur mit zwei ausgefüllten, numerischen Koordinaten übernommen.
- Die README verlinkt die amtliche Berliner Unfall-CSV für den Direktabruf aus der App.

## 1.42.1 - 2026-12-08

- Amtliche Schulstandorte können direkt als GeoJSON vom Kartendienst geladen werden. Die App akzeptiert Unfall-CSV-Dateien auch ohne ZIP.
- Bei einem Ausfall der Unfallquelle bleiben Schulsuche und Routing verfügbar. Die Karte kennzeichnet fehlende Unfalldaten.

## 1.42.0 - 2026-12-08

- SchulwegSafe unterstützt regionale Instanzen mit eigenen Schul- und Unfalldaten. Kartenstart und Adresssuche orientieren sich an den geladenen Schulen.
- Unfallpunkte werden entlang der gesamten Route ausgewertet. Bei CSV-Dateien ohne vollständige Kinderangabe zeigt die App historische Fallzahlen.
- Die öffentliche Adresssuche startet erst nach Bestätigung. Bei mehreren Treffern wählen Nutzerinnen und Nutzer den Startpunkt selbst.

## 1.41.8 - 2026-11-03
- DOCS: Lizenztexte der mitgelieferten Bibliotheken ergänzt: `app/vendor/THIRD-PARTY-NOTICES.md` nennt Version, Herkunft und Lizenz je Bibliothek, liegt im Lieferpaket (`make zip`) und ist im README-Abschnitt „Lizenz“ verlinkt. Keine Änderung an App-Code oder Konfiguration.

## 1.41.7 - 2026-11-03
- DOCS: MIT-Lizenz ergänzt: `LICENSE` liegt im Repository und im Lieferpaket (`make zip`), das README hat einen Abschnitt „Lizenz“. Keine Änderung an App-Code oder Konfiguration.
- DOCS: Alte Store-Screenshots unter `docs/screenshots/archive/2026-10-13/` entfernt; sie bleiben über den Git-Tag `archive/screenshots-2026-10-13` abrufbar.

## 1.41.6 - 2026-10-15
- FIX: Kopfzeile bei 360 px ohne Überlauf (Template): Logo- und Burger-Spalte passen sich der Breite an, das Menü-Symbol ragt nicht mehr über den rechten Rand. Keine Änderung an App-Code oder Konfiguration.

## 1.41.5 - 2026-10-15
- DOCS: Neue Store-Screenshots: je drei Desktop- (1440 × 1000) und Mobile-Aufnahmen (390 × 844) der aktuellen App, aufgenommen auf der Dev-Instanz. Bisherige Bilder nach `docs/screenshots/archive/2026-10-13/` verschoben. Keine Änderung an App-Code oder Konfiguration.

## 1.41.4 - 2026-10-14
- DOCS: Datenschutzerklärung (Paket und lokale Config) um den verbindlichen Bibliotheken-Baustein ergänzt; README-Liste der kontaktierten Drittanbieter an die Datenschutzerklärung angeglichen und Proxy-Formulierung ohne Standard-Baustein neu gefasst. Keine Änderung an der App-Logik.

## 1.41.3 - 2026-10-13
- FIX: Standard-Fehleranzeige gibt präzisere Tipps: ein „Failed to fetch“ ohne Proxy-Kontext erhält einen Netzwerk-Hinweis statt `proxyAktiv`; der 404-Hinweis gilt nur noch für echte HTTP-404-Antworten und nennt den lokal fehlenden Proxy/Relay statt pauschal „Datensatz auf dem Portal nicht gefunden“.

## 1.41.2 - 2026-10-09
- FIX: Burger-Menü öffnet und schließt mit der nativen Bootstrap-Animation; app-eigene Display-Regeln blockieren die Öffnungsphase nicht mehr.
- TEST: Browserregression für Desktop, Mobil, reduzierte Bewegung, Fokus, Escape, Hintergrundklick und Menünavigation.

## 1.41.1 - 2026-10-09
- FIX: F-126: Proxy-Endpunkt bei /app/index.html ohne HTML-Dateinamen aufbauen; absolute Ziel-URL im path-Parameter erhalten.
- TEST: Zwölf Proxy-Regressionen für Verzeichnis- und Dateieinstieg, gebuchte Instanzpfade und vollständige Ziel-URLs beider Datenquellen.

## 1.41.0 - 2026-10-08
- CHG: App-spezifische Einwilligungsabfrage und Speicherung eines Einwilligungsstatus entfallen; Nominatim-Vorschläge werden ab vier Zeichen nach 450 ms Tipp-Pause angefragt. Die Browserfreigabe für den Gerätestandort bleibt davon unabhängig.
- CHG: Der leere `routeServiceUrl`-Standard bleibt bestehen; der öffentliche OSRM-Dienst ist nur für Auto vorgesehen. Fuß- und Radwege überspringen ihn; nach Fehler oder unbrauchbarer Primärroute folgt genau ein automatischer FOSSGIS-Versuch. Abbruch löst keinen Folgeversuch aus; ohne Route gibt es keinen Score und die Instanzkonfiguration bleibt unverändert.
- DOC: Aktuelle Beschreibung, Datenschutzangaben, Konfigurationshilfen und README an Routing-Fallback, Datenübertragungen, Cache, Anbieterbedingungen und Kartenhinweise angepasst.

## 1.40.6 - 2026-10-08
- FIX: App-eigene Oberflächen-, Einwilligungs-, Hilfe- und Standardtexte verwenden ä, ö, ü und ß statt ASCII-Umschreibungen; technische Schlüssel, URLs und fremde Datensatznamen bleiben unverändert.
- FIX: Bereits zwischengespeicherte, von der App erzeugte Unfalltitel zeigen ebenfalls „Fußverkehr“; andere Titel werden nicht pauschal verändert.
- TEST: Regressionen für sichtbare Texte, kompakte Fußweg-Bewertung und beide Unfallcache-Formate; die Schulsuche unterstützt weiterhin „Österfeld“, „Oesterfeld“ und „Osterfeld“.

## 1.40.5 - 2026-10-08
- FIX: Der oeffentliche OSRM-Autodienst wird nicht mehr als Fuss-/Radrouting ausgegeben; ohne geeignete Route gibt es keinen Score.
- ENH: Bewusst waehlbarer FOSSGIS-Fallback mit getrennten Fuss-/Rad-/Autoprofilen, eigener Endpunkt-Einwilligung, sichtbaren Nutzungsgrenzen und mindestens einer Sekunde Anfrageabstand je Dokument; kein automatischer Dienstwechsel.
- FIX: Adresswechsel und Widerruf verwerfen veraltete Routen und Adressantworten; laufende Routingabrufe werden abgebrochen.
- FIX: Mehrteilige Schulsuche verlangt alle Suchbegriffe. Der belegte Quellfehler der Oesterfeldschule wird gezielt korrigiert, auch in vorhandenen Schuldaten-Caches.
- TEST: App-eigene Regressionstests fuer Routing, Fallback, Einwilligung, Ratenbegrenzung, asynchrone Eingabewechsel und Suche; README, Datenschutz und Paket-/Lokalkonfiguration abgeglichen.

## 1.40.4 - 2026-10-02
- ENH: Verwendete ODAS-Dienste in `odas-services` deklariert.

## 1.40.3 - 2026-09-10
- **FIX (SWS-B1):** `assetPromises` behielt eine **abgelehnte** Promise im Modulcache — nach einem fehlgeschlagenen Bibliotheks-Ladevorgang scheiterte jeder weitere Versuch (auch in anderen Instanzen) sofort identisch, ohne erneutes Laden. Fehlversuche werden jetzt verworfen (`loadScriptOnce`, `loadStylesheetOnce`).
- **FIX (SWS-B2):** IndexedDB-Verbindungen wurden nie geschlossen: `readCacheEntry`/`writeCacheEntry` öffneten je Aufruf eine Verbindung, die für die restliche Sitzung offen blieb. Jetzt `db.close()` im `finally` (Ressourcenleck; offene Verbindungen können in Firefox Versions-Upgrades blockieren).
- **TECH (SWS-B3):** `isLeerErgebnis` entfernt; `addToHead` gibt `""` statt `undefined` zurück.
- **Unverändert:** die eigene Fetch-/Consent-Architektur (F-26/F-37, dokumentierte Sonderarchitektur), `renderPageOverride`, `isRuntimeActive`/`requestVersion`-Guards und der Vorgänger-Cleanup.

## 1.40.2 - 2026-09-08
- **FIX:** Variante-A-Verdrahtung (F-92): Quellen-Infobox und Typprüfung (csv-zip/statische Datei, beide Quellen) vor dem ersten Fetch über `renderOdasFehler`; eigene Fetch-Architektur unverändert (1.40.1 -> 1.40.2).

## 1.40.1 - 2026-09-07
- **FIX:** Frictionless-Härtung: Koordinaten-Typ auf `string` korrigiert (Komma-Dezimaltrennzeichen im Rohwert, App normalisiert); beide 404-Beispiele auf funktionierende Defaults angeglichen; `urlDaten` bewusst nicht ergänzt (App liest es nicht — Config-Minimalismus). ZIP-Slot bleibt (Code entpackt per JSZip; Validator entpackt nicht — dokumentierte Ausnahme).

## 1.40.0 - 2026-08-25
- **CHG:** `proxyAktiv`-Schalter wiedereingeführt (Default `nein`) und `shouldUseProxy()` geöffnet: Der ODAS-Proxy erlaubt seit Plattform-Update 2026-08-24 mehrere konfigurierte Quelle-Origin gleichzeitig, damit laufen mit `proxyAktiv: ja` auch GitHub-Raw und OpenGeodata.NRW über den Proxy. Direktmodus unverändert Standard.


## 1.39.0 - 2026-08-25
- **CHG:** Proxy-Aufruf sendet die vollständige Ziel-URL statt nur Pfad+Query, damit die neue Origin-Allowlist-Prüfung der ODAS-Plattform greift (bisher implizite Auflösung gegen den ersten konfigurierten `apiurl`).


## 1.38.0 - 2026-08-22
- **CHG:** `version` in `app-package.json` zu `app-version` umbenannt.
- **ENH:** Top-Level-Feld `app-package-version` ergänzt (Wert `"2"`: mehrere benannte API-URLs über `instanz-config.apiurls`).

## 1.37.0 - 2026-08-21
- **CHG:** Die skalaren Felder `schoolsDataUrl` und `accidentDataUrl` durch das Array-Feld `apiurls` ersetzt (`typ: "array"`, Einträge `schulen`, `unfallatlas`). Neuer Standard portfolioweit; `routeServiceUrl` und `geocodingServiceUrl` bleiben unverändert eigene Felder (Dienst-Endpunkte, keine Datenressourcen). `app.js` liest die beiden Datenquellen jetzt über `getOdasApiUrl(configdata, "<name>")`.

## 1.36.0 - 2026-08-20
- Markdown-Metadaten: Paketbeschreibungen auf echtes Markdown umgestellt, exakte Identität Top-Level/Instanz hergestellt, lokale HTML-Fixture semantisch gespiegelt.

## 1.35.0 - 2026-08-20
- FIX: Generierte IDs tragen jetzt durchgängig die Instanzkennung (F-71)
- FIX: Eigenimplementierter CSV-Parser durch vendorte PapaParse ersetzt (F-72)
- FIX: Für die Schulweg-Analyse nicht relevante Unfalldatensätze werden jetzt gezählt und als Hinweis angezeigt (F-73)

## 1.34.0 - 2026-08-20
- FIX: `evaluateRoute()` prüft `runtime.requestVersion` jetzt an allen 5 Aufrufstellen mit echtem Async-Gap zwischen Inkrement und Prüfung — der bestehende Mechanismus war zuvor toter Code (F-70)

## 1.33.0 - 2026-08-18
- `proxyAktiv`-Schalter entfernt (`app-package.json`, `odas-config/config.json`): `shouldUseProxy()` schickt Fremdhosts wie GitHub/OpenGeodata.NRW ohnehin nie ueber den Proxy (Same-Origin-Pruefung), der Schalter hatte fuer die konfigurierten Quellen keine Wirkung. Begleitend die irrefuehrenden Proxy-Hinweise in Beschreibung und README auf den tatsaechlichen Direktabruf korrigiert. Verhalten unveraendert (`proxyAktiv` stand bereits auf `nein`).

## 1.32.0 - 2026-08-17
- `fetchJsonResource()` wirft jetzt bei nicht-JSON-Antworten (CSV, HTML, leerer Body) eine sprechende Konfigurationsfehlermeldung statt der rohen `JSON.parse`-Parserfehlermeldung (F-66)

## 1.31.0 - 2026-08-17
- **CHG:** `instanz-config`-`category`-Vokabular auf Deutsch umgestellt (`allgemein`, `beschreibung`, `datenherkunft`, `kontakt-rechtliches`, `sonstiges`); die entfallenen Kategorien `metrics` und `advanced` wurden auf `beschreibung` bzw. `sonstiges` verteilt

## 1.30.0 - 2026-08-12
- FIX: `app/index.html` auf den Template-Stand (F-47): Datei byte-gleich aus `oda-generic` übernommen — gültiges HTML, deutsche ARIA-Labels, Footer im Body; Titel und Fußzeile bleiben Platzhalter und werden zur Laufzeit aus der Instanz-Config überschrieben

## 1.29.0 - 2026-08-12
- FIX: Einwilligungs-Lesezugriff (`hasConsent`) in try/catch gekapselt, fail-closed — bei blockiertem Browserspeicher bricht die App-Initialisierung nicht mehr ab und es gehen keine Daten an Drittdienste (F-50)

## 1.28.0 - 2026-08-11
- FIX: XSS- und URL-Vertrag geschlossen (F-35): `safeHttpUrl` für die konfigurierten Schulen-/Unfall-Daten-URLs auf der Beschreibungsseite; ungültige Schemata rendern nur noch einen Button ohne Link
- FIX: Einwilligung endpoint-gebunden (F-37): Zustimmung gilt nur für das konfigurierte Geocoding-/Routing-Endpunktpaar (localStorage-Key mit Endpunkt-Identität, Consent-Version v2); Modul-Zustand und Übernahme-Mechanik entfernt, Abrufpfade prüfen `hasConsent()` mit den konfigurierten URLs

## 1.27.0 - 2026-08-10
- FIX: Laufzeitzustand pro App-Instanz isolieren (F-34)

## 1.26.0 - 2026-08-08
- CHG: Bootstrap-Ziele instanzeindeutig (F-32): Score-Modal (`#score-info-modal`), KPI-Kontext- (`#sws-kpi-kontext-<n>`) und Methodik-Ziele (`#sws-methodik-body`) um eine Instanzkennung ergänzt; die Kennung wird je Laufzeit in `createRuntime` geführt (`runtime.uid`)

## 1.25.0 - 2026-08-06
- FIX: Datenschutzangabe beschreibt den tatsaechlichen Stand nach dem Vendoring (Welle G)

## 1.24.0 - 2026-08-06
- FIX: Drittanbietersektion nennt keine Beim-Aufruf-Behauptung mehr (Welle G)

## 1.23.0 - 2026-08-06
- FIX: Drittanbieterliste "Beim Aufruf kontaktierte Drittanbieter" an das Vendoring angepasst — jetzt lokal ausgelieferte Bibliotheken (Leaflet.heat sowie JSZip) sind aus der Liste entfernt, weiterhin extern geladene Dienste (Kartenkacheln) bleiben genannt

## 1.22.0 - 2026-08-06
- FIX: Leaflet.heat und JSZip vendored in `app/vendor/` statt von CDN geladen (Vendoring Teil 3) — Standalone-Betrieb laedt die Zusatzbibliotheken nicht mehr extern

## 1.21.0 - 2026-08-06
- FIX: Leaflet.heat auf 0.2.0 exakt gepinnt (vorher ohne Versionsangabe — bei jedem Aufruf eine andere Version, Voraussetzung fuer Vendoring)

## 1.20.0 - 2026-08-04
- FIX: Datenschutzhinweis "Beim Aufruf kontaktierte Drittanbieter" an das Vendoring angepasst — jetzt lokal ausgelieferte Bibliotheken (Bootstrap/Leaflet/Chart.js) sind aus der Liste entfernt, weiterhin extern geladene Dienste (Kartenkacheln, Zusatzbibliotheken) bleiben genannt

## 1.19.0 - 2026-08-04
- FIX: Bootstrap, Leaflet vendored in `app/vendor/` statt von CDN geladen (F-07 Teil 2) — Standalone-Betrieb laedt diese Bibliotheken nicht mehr extern

## 1.18.0 - 2026-08-04
- FIX: `brandingCSS`/`brandingCSSFile` faelschlich als `"erforderlich": "ja"` deklariert (Kopierfehler seit Erstcommit); jetzt konsistent zum restlichen Portfolio auf `"nein"` gesetzt
- CHG: `loadPage`-Monkey-Patch fuer die Seite "beschreibung" durch den offiziellen Template-Hook `renderPageOverride(page)` (oda-generic 1.6.0) ersetzt (F-27b) — funktional unveraendert, aber ohne Abweichung von `app/app-base.js`

## 1.17.0 - 2026-08-04
- FIX: Drittanbieter (CDN, Kartendienste) in `datenschutz`-Default und README dokumentiert (F-07 Teil 1)
- FIX: Bootstrap CSS/JS auf einheitlich 5.3.8 gezogen (vorher gemischt 5.3.0/5.3.1 bzw. 5.3.0/5.3.0) (F-31)

## 1.16.0 - 2026-07-31
- FIX: Markdown-Reste in `beschreibung` durch HTML ersetzt (F-23), einschliesslich der
  lokalen Konfiguration; die F-26-Aussagen zur Uebertragung an externe Dienste bleiben
  inhaltlich unveraendert

## 1.15.0 - 2026-07-31
- CHG: assets/schema.json auf ein flaches Frictionless Table Schema gebracht (F-20)

## 1.14.0 - 2026-07-30

- **FIX:** Die Datenschutzangabe war unzutreffend. Sie sagte, die Position werde „nur fuer die laufende Bewertung im Frontend verarbeitet" — tatsaechlich gehen die eingegebene Adresse an den Geocoding-Dienst und die Koordinaten von Startpunkt und Schule an den Routing-Dienst. Der Text benennt jetzt beide Dienste, die uebertragenen Daten und den Zweck
- **ENH:** Vor der ersten Uebertragung an einen der beiden Dienste wird um Zustimmung gebeten. Ohne sie findet keine Uebertragung statt; Adresssuche und Routenberechnung bleiben deaktiviert, Kartenansicht, Schulsuche und Unfallpunkte funktionieren weiter. Die Entscheidung wird lokal gespeichert und ist jederzeit widerrufbar
- **FIX:** Die Adresssuche uebertrug bereits waehrend des Tippens an den Geocoding-Dienst, ohne dass ein Knopf gedrueckt werden musste. Sie wird jetzt erst nach erteilter Zustimmung ausgeloest
- **ENH:** Neuer Konfigurationsschluessel `geocodingServiceUrl`. Der Geocoding-Endpunkt war bisher fest im Code verdrahtet; Betreiber koennen jetzt wie beim Routing eine eigene Instanz hinterlegen. Der Hinweis und die Datenschutzangabe nennen den tatsaechlich konfigurierten Dienst
- **FIX:** `proxyAktiv` ist als `dropdown` mit den Werten `nein` und `ja` deklariert statt als freier `string`. Bisher schaltete ein Tippfehler still auf den Direktmodus
- **DOC:** README und App-Beschreibung benennen die Uebertragung an Dritte, die betroffenen Funktionen und die Konfigurationsschluessel fuer eigene Instanzen

## 1.13.0 - 2026-07-30

- **FIX:** Laufzeitfehler nach dem Laden der Konfiguration werden jetzt sichtbar gemeldet; die Base besitzt einen Fehlerpfad und maskiert die Meldung
- **FIX:** `getConfigUrl()` schneidet bei einer URL ohne abschliessenden Schraegstrich nicht mehr das letzte Verzeichnis ab
- **FIX:** Klick auf einen Hash-Link, der bereits die aktive Seite bezeichnet, rendert die Seite neu. Das uebernimmt jetzt `setupSamePageLinks()` der Base; der app-eigene Burger-Menue-Handler entfaellt
- **FIX:** Beim Wechsel auf die Beschreibungsseite wird die Karte der Startseite jetzt abgeraeumt. Der app-eigene `loadPage`-Override umging bisher den Aufraeumpfad der Base
- **ENH:** `app/app-base.js` ist wieder byte-identisch zum Template `oda-generic` 1.4.0. Das Freigeben von Karte, Geocoding-Timer und Cleanup-Callbacks laeuft ueber den neuen Hook `onPageLeave(page)` in `app/app.js`
- **ENH:** Die Asset-Pfad-Fallbacks in der Base entfallen. Die Pfade werden jetzt je Konfigurationsdatei passend angegeben: `app-package.json` fuehrt die Produktionsform `assets/...` (so liefert der ODAS-Live-Betrieb die App aus), `odas-config/config.json` die Testform `../assets/...` (Live-Server und Standalone). Der Fallback probierte bisher beide Formen durch

## 1.12.0 - 2026-07-24

- **FIX:** Laufzeit-Fehlermeldung wird vor der Anzeige HTML-maskiert (`escapeHtmlForBase`); ein Fehlertext kann kein Markup mehr in die Seite einschleusen (XSS)
- **FIX:** Startseiten-Renderer wird nun `await`et; bei asynchronen Apps erscheint kein kurzzeitiges `[object Promise]` in `#main-content`

## 21.07.2026 (Version 1.11.0)

- ENH: Standalone-Betrieb hinter Traefik ergaenzt (`STANDALONE=true make up`, `docker-compose.standalone.yml`, neuer `/config`-Endpunkt in `nginx.conf`), analog zur Schwester-App Unfallatlas.
- FIX: `Dockerfile` kopierte die App-Dateien auf die Wurzel des Nginx-Webroots statt nach `html/app`, wie es `nginx.conf` erwartet; funktionierte bisher nur zufaellig durch den Compose-Volume-Mount. Docker-Service in `docker-compose.yml` von `web` zu `oda-app` umbenannt.
- ENH: Regelbasierte Empfehlungen bei erhoehtem oder kritischem Risiko ("Empfehlungen"-Panel) auf Basis der bewerteten Unfallpunkte im Routenkorridor ergaenzt.
- ENH: Schul- und Unfalldaten werden im Browser (IndexedDB) zwischengespeichert; konfigurierbare Gueltigkeit ueber `cacheTtlStunden` (Standard 24 Stunden), Hinweis auf Zwischenspeicher-Nutzung im Datenfrische-Label.
- ENH: Vollstaendiger Share-Link (Schule, Startadresse, Wegtyp als URL-Parameter) inklusive "Link kopieren"-Button; ein geteilter Link laedt die identische Bewertung automatisch.
- ENH: Routenlinie wird abschnittsweise nach lokaler Unfallgewichtung eingefaerbt (Segment-Risiko), zusaetzlich zum bestehenden Gesamt-Score.
- FIX: Laufende Initialisierung, Routenberechnung und Standortsuche pruefen nach jedem Netzwerk-Abruf, ob die Seite zwischenzeitlich verlassen wurde, und brechen sonst sauber ab (verhindert Leaflet-Fehler auf einer bereits entfernten Karte, analog zu einem Fix in der Schwester-App Unfallatlas).
- ENH: Empfehlungen erscheinen jetzt direkt unter der Score-Anzeige in der Bedienleiste statt am Ende der Detailkacheln; generische Formulierungen ("Blick auf die Liste lohnt sich") wurden durch konkrete Orts-/Merkmalsangaben ersetzt.
- FIX: "Link kopieren"-Button in "Route teilen" umbenannt, damit die Share-Funktion erkennbar ist.
- FIX: Breite Kacheln (Relevante Unfallpunkte, Methodikbox, Weitere Infos) spannten auf Desktop-Breiten faelschlich nicht die volle Breite; "Routenbewertung" wirkte dadurch zusammengequetscht. Grid-Layout korrigiert und Spaltenverhaeltnis zugunsten von "Routenbewertung" angepasst.
- FIX: Der Score-Meter-Balken hatte seine Farbzonen fest auf eine 100er-Skala programmiert, obwohl "kritisches Risiko" schon ab 6 beginnt - dadurch wirkte der Balken fast durchgehend rot. Anzeige auf einen realistischen Referenzwert umgestellt; der Score-Rohwert und die technische Obergrenze (100) sind unveraendert.
- ENH: Empfehlungen bei kritischem Risiko enthalten jetzt konkrete Handlungsvorschlaege statt reiner Beschreibung (z.B. "Elternlotsen einsetzen", "auf Fussweg wechseln", "Abschnitt meiden") sowie einen Transparenz-Hinweis zu den automatisch verglichenen Routenvarianten (inkl. Hinweis auf andere Wegtypen und lokale Ansprechpartner, wenn keine Variante deutlich sicherer ist).

## 30.06.2026 (Version 1.10.0)

- ENH: KPI-Kontext (Schale 4 / TODO 1) fuer die Gefahren-Kennzahlen im Karten-Overlay ergaenzt – optionale Erklaertexte je Wert ueber ein ausklappbares ⓘ-Element (`kpiKontext1`–`kpiKontext4`, leer = kein Kontext).
- FIX: `datenquelleHinweis` und `datenStand` wurden in `normalizeConfig` nicht durchgereicht, wodurch die Methodikbox (Version 1.9.0) nie angezeigt wurde; Keys werden jetzt korrekt uebernommen.

## 16.06.2026 (Version 1.9.0)

- ENH: Methodikbox (ausklappbar) mit Datenquelle-Hinweis und Datenstand ergaenzt (`datenquelleHinweis`, `datenStand`).
- FIX: Datenquellen-Links auf der Beschreibungsseite als anklickbare Links dargestellt.

## 16.06.2026 (Version 1.8.0)

- ENH: Schale-4-Verstaendlichkeit ergaenzt – „Fuer wen ist diese App?"-Block in Beschreibung und README.
- ENH: Konfigurierbarer Abschnitt „Weitere Informationen" mit weiterfuehrenden Links (neues Feld `weiterfuehrendeLinks`, leer = ausgeblendet).
- ENH: Automatisches Datenfrische-Label, das den juengsten Unfalljahrgang (`UJAHR`) der geladenen Unfalldaten anzeigt.

## 05.06.2026 (Version 1.7.1)

- FIX: Filterung fuer ODAS-Proxy-Nutzung hinzugefuegt. Nur relative/interne Abrufe laufen ueber den Proxy, da dieser externe Domains (GitHub/OpenGeodata.NRW) nicht proxieren kann (behebt App-Fehler bei aktivem Proxy).
- FIX: Feldtyp `proxyAktiv` in `app-package.json` von `dropdown` auf `string` umgestellt (behebt Inkompatibilitaet mit manchen ODAS-Versionen).

## 05.06.2026 (Version 1.7.0)

- ENH: Hash-basiertes Routing fuer die Seitennavigation implementiert (ermoeglicht Browser vor/zurueck Navigation und Deep Linking/Bookmarks)
- ENH: Aufraeumprozess (teardownRuntime) bei Seitenwechseln integriert, um aktive Karteninstanzen und Timer sauber zu beenden

## 03.06.2026 (Version 1.6.0)

- ENH: Standortbestimmung mit Ladezustand, deaktiviertem Button und zweitem Ortungsversuch stabilisiert
- ENH: Routenbewertung als uebersichtlicher Score-Guide mit Skala, Schwellen und Faktoren dargestellt
- ENH: Standortmeldungen fuer unsichere Browser-Kontexte und Berechtigungsstatus nachgeschaerft

## 03.06.2026 (Version 1.5.0)

- ENH: Sichtbarer ODAS-Instanztitel auf Schulwegsicherheit BW umgestellt
- FIX: Fuzzy-Suche fuer Moerike/Maerike-Faelle praezisiert
- ENH: Score-Skala in der Routenbewertung erklaert
- ENH: Standortfehlermeldungen mit Desktop-/Mobile-Hinweisen erweitert

## 03.06.2026 (Version 1.4.0)

- ENH: Schulsuche mit Suchindex, Tippfehler-Toleranz, Umlaut-/OE-Normalisierung und besserer Ort-/Adress-Sortierung verbessert
- ENH: Doppelte Schuleintraege aus externen Schuldaten werden beim Laden zusammengefuehrt
- ENH: Ergebnisliste ist kompakter, unterscheidet gleiche Schulnamen ueber Ort/Adresse klarer und unterstuetzt Pfeiltasten plus Enter

## 03.06.2026 (Version 1.3.0)

- ENH: Schulsuche mit besserer Treffer-Sortierung, Adresskontext und geschlossenem Ergebniszustand verbessert
- ENH: Startkoordinaten durch Startadress-Suche, Kartenklick und Standortfunktion ersetzt
- ENH: Fuss-, Rad- und Autorouting ueber OSRM-kompatible Routen statt direkter Luftlinie integriert
- FIX: Routingbewertung nutzt nun echte Routengeometrien; bei fehlender Route wird kein direkter Fallback mehr angezeigt

## 03.06.2026 (Version 1.2.0)

- ENH: Layout auf kompakte Bedienleiste und grosse Kartenflaeche umgestellt
- ENH: Externe Schuldaten und Unfallatlas-CSV-ZIP als Laufzeitquellen integriert
- ENH: Unfallatlas-ZIP-Verarbeitung mit JSZip und schulwegrelevanter Filterung ergaenzt
- ENH: README, Makefile, app-package, Schema und lokale ODAS-Konfiguration bereinigt
- FIX: Lokale Beispieldaten und Testreste aus der App-Auslieferung entfernt
