# MAINU — Projektstand
**Stand: 09.08.2026 · Übergabe für neuen Chat**

---

## Grundlagen

- **Name:** "Mainu" ist aktueller Arbeitsname, DPMA-Prüfung noch offen. Frühere Arbeitstitel (MainHandwerk, MainWerk, ProServe, BeNeat, ProfiPool) sind überholt. Alternativen falls Mainu scheitert: Mainwerk, Frenki (verworfen — Frenki Automobile GmbH Fulda existiert bereits).
- **Geschäftsmodell:** Vermittlungsplattform für geprüfte lokale Reinigungs- und Handwerksbetriebe. Start Würzburg, Phase 1 nur Reinigung.
- **Kernregel, nie verhandelbar:** Kein Festpreissystem — Kunde erfasst Objekt/Leistung, Partnerbetriebe geben eigene Angebote ab.
- **Geografische Strategie:** Mittelgroße Städte bis ca. 500.000 Einwohner in Süddeutschland, bewusst nicht Großstädte (dort dominieren bereits Helpling etc.). Start Würzburg + 20km-Ring, später Ochsenfurt/Kitzingen, dann Schweinfurt/Main-Spessart.

## Team

- **Jermaine:** alleiniger Gründer, rechtlich und öffentlich.
- **Seedi** (H.A.S Reinigung GbR), **Jannis** (Dreve Haus- und Gartenservice), **Kai** (Entrümpelungsfirma, Kaufmann im Großhandel): Berater/Experten, **keine Mitgründer**. Ihre Betriebe werden ganz normale Partnerbetriebe ohne Sonderstatus — Neutralitätsregel im AGB als einfacher Gleichbehandlungsgrundsatz gelöst.
- **VERTRAULICH — nie in Team-Dokumenten erwähnen:** Jermaines Vater und dessen Entwicklerteam übernehmen später die finale Produktentwicklung.

## Rechtliches

- Vollständiger **AGB-Entwurf** existiert (Kunden-AGB + Partner-AGB, 10 Seiten, 7 markierte Anwalt-Prüfpunkte). **Noch nicht von Anwalt geprüft, nicht rechtsverbindlich.**
- Firmenklassen: **Starter** (unter 2 Jahre, unter 5 MA, unter 100.000€ Umsatz), **Etabliert** (2–5 Jahre, 5–15 MA, 100.000–500.000€), **Partner Pro** (ab 5 Jahre, über 15 MA, über 500.000€). Schnellaufstieg-Regel: Mitarbeiterzahl+Umsatz können Alter überstimmen.
- Servicegebühr gestaffelt nach Klasse **und** Auftragswert, plus Mindestgebühr pro Auftrag (Prozentsatz und Mindestgebühr addieren sich nicht, höherer Wert gilt). Aktuelle Werte noch Entwurf, Orientierung: Starter 15–18%, Etabliert 12–15%, Partner Pro 8–10% (angelehnt an MyHammer 8–12%, bewusst unter Helplings kritisierten 25–32%).
- Umsatz-Cap 60–70% pro Betrieb (Scheinselbstständigkeits-Schutz). Mechanismus: Selbstauskunft alle 6 Monate + automatische Drosselung neuer Anfragen bei Annäherung an die Grenze.
- Gewerbe: **Umwidmung** (nicht Neuanmeldung) von Kleingewerbe — vorher Klamottenverkauf, jetzt Vermittlungsdienstleistung. Nicht erlaubnispflichtig nach §34c GewO.
- Widerrufsrecht bei Sofort-Buchungen: Checkbox-Verzicht nach §356 Abs. 4 BGB, muss auch technisch im Checkout stehen.

## Bewertungs- und Rangsystem

- **Sterne:** 1–5, Kommentarpflicht bei 1–2 Sternen, Durchschnitt erst ab der 5. Bewertung öffentlich, während Pilotphase manuelle Moderation.
- **Rang:** Bronze → Silber → Gold → Kristallklar → Diamantrein (Jermaines Favorit, Hybrid aus zwei Namensoptionen). **Team-Abstimmung mit Seedi/Jannis/Kai noch nicht final.**
- Schwellen: Silber ab 10 Aufträgen/Ø3,8 · Gold ab 25/Ø4,1 · Kristallklar ab 50/Ø4,4 · Diamantrein ab 100/Ø4,7.
- Firmenklasse bleibt intern (Servicegebühr/Versicherung), Rang ist kundensichtbar.

## Prototyp (mainu_prototype.html)

Single-File React/HTML, gebaut über Claude Code in Wellen. **Alle Wellen 1–4 (Punkte A–Z) sind fertig und im Chat durchgetestet.** Keine offenen Baustellen im Prototyp-Funktionsumfang — nächster sinnvoller Schritt ist reines Feintuning/Feedback aus dem Feld, kein neuer Screen-Grundbau.

### Architektur (Kurzüberblick für neue Chats)

- **Kein Build-Schritt, kein Server.** Eine HTML-Datei, React 18 + ReactDOM + Babel-Standalone als CDN-`<script>`-Tags, JSX direkt im Browser transpiliert (`<script type="text/babel">`). Läuft per Doppelklick/`file://`.
- **State-Routing ohne Router:** `App()` hält alle Top-Level-Flags (`zeigeLanding`, `rolle`, `tab`, `showHausverwaltung`, `showBewertung`, `zeigeStornoModal`, `showPartnerBewerbung`, …) als `useState` und rendert per Kaskade früher `if(x) return <Screen/>` — kein React-Router, keine URL-Historie.
- **Design-Tokens** als CSS-Custom-Properties in `:root` (Ink/Paper/Brass/Slate-Palette, `--r`/`--shadow` etc.) — bewusst weg von iOS-Blau. Typografie: Newsreader (Display) + IBM Plex Sans/Mono. Siegel-Element (gestrichelter Kreis + Häkchen) als durchgängiges Vertrauenssymbol.
- **Responsive-System:** CSS-Variable `--content-w` (Default 520px) statt fixer Breite; Scope-Klassen `.flow-scope`/`.dash-scope`/`.landing-scope` setzen sie per Media Query auf 560/880/960px für Buchungsflow/Dashboards/Landing. Mobile (<768px) bleibt exakt wie ursprünglich gebaut.
- **Icons:** kein npm, keine Emoji mehr (bis auf bewusst belassene ★/←/→/✓/✕) — echte Lucide-SVG-Pfade (MIT, v1.30.0) als inline React-Komponenten (`Icon`-Wrapper + `IconHome`, `IconLock`, `IconUser` usw.), Pfaddaten per `curl` vom offiziellen CDN geholt, nie aus dem Gedächtnis nachgebaut.
- **Adresserfassung:** strukturiert (Straße/Hausnr./PLZ/Ort-Dropdown/Stadtteil-Dropdown), bewusst **kein** Autocomplete/Geocoding — siehe Memory-Eintrag `adresserfassung_kein_autocomplete.md` für die Begründung. `ADRESSE_LEER` trägt vorbereitete, ungenutzte Geo-Felder (`latitude`/`longitude`/`formattedAddress`) für eine spätere echte API.
- **Karte:** Leaflet + CartoDB-Positron-Tiles, nie exakte Standorte, nur generische Marker um Würzburg.
- **Modals/Overlays:** einheitliches `.modal-overlay`/`.modal-sheet`-Muster. Wichtiger Stolperstein: Overlays dürfen **nicht** innerhalb eines Elements mit `.fade-up`-Animation gerendert werden — die Animation endet bei `transform:translateY(0)`, was laut CSS-Spec (jeder Transform-Wert ≠ `none`) einen neuen Containing Block für `position:fixed` erzeugt und das Overlay bei gescrollter Seite an der Scroll-Position statt am Viewport hängen lässt. Deshalb werden Overlays in `LiveTracking` als Geschwister außerhalb des `.fade-up`-Divs gerendert (Fragment-Wrapper).
- **Rollen-Umschalter:** Kunde/Partnerbetrieb/Hausverwaltung teilen sich **eine** Session (ein Segmented-Control oben, kein echtes Login) — dadurch können partner- und kundenseitige Aktionen sich gegenseitig auslösen (z.B. löst "Auftrag als abgeschlossen markieren" beim Partner direkt den Kunden-Bewertungsscreen aus).

### Wave 1–2 — fertig
Sofort/Termin-Verzweigung im Buchungsflow, Angebotsvergleich mit 3 Demo-Betrieben, Wartezustand, Partner-Dashboard (Anfragen/Aufträge/Rang), Hausverwaltungs-Modus (eigener Einstieg, Portfolio, Monatsbericht), Bewertungs-Erklär-Screen, Anonymisierungs-Kennzeichnung, Auftragswert-Anzeige, Partner-Monatsübersicht.

### Wave 3 — fertig
Zusatzleistungen nach Objekttyp gefiltert, Auftrags-Detailansicht (Partner + Hausverwaltung inkl. Firma/Preis), Landing-Page mit 3 Rollen-Karten, echte Karte (Leaflet), strukturierte Adresserfassung, Fotos an 4 Stellen (Landing-Hero + 3 Rollen-Karten, Unsplash), Desktop-Breakpoints, Lucide-Icons statt Emoji, Adress-Feinschliff (Ort-Dropdown, Schmalbild-Stapelung, Geo-Feld-Vorbereitung).

### Wave 4 — fertig (Punkte M–Z)
- **Korrekturen:** Zahlungstext ("Zahlung über Stripe abgesichert" überall einheitlich), Icon-Restfehler (Wohnung/Einfamilienhaus jetzt unterscheidbar), fünfte Zugangsart "Kunde vor Ort" inkl. Wochentag-Mehrfachauswahl bei "Tagesabhängig".
- **Bewertungsflow:** Sternebewertung 1–5 nach Auftragsabschluss, Pflicht-Kommentar bei 1–2 Sternen, Demo-Trigger auf Kunden- **und** Partnerseite (beide teilen sich denselben Screen).
- **Storno:** Bestätigungs-Dialog + Erfolgsmeldung, nur solange Status vor "Profi ist unterwegs".
- **Partnerbetrieb-Bewerbung:** echtes Formular (Firmenname, Gewerk-Mehrfachauswahl, Einsatzgebiet-Chips usw.) vor dem bisherigen Demo-Dashboard, das über einen Link weiterhin erreichbar bleibt.
- **"Mein Auftrag"** zeigt jetzt eine Liste mehrerer Demo-Aufträge statt nur einem aktiven.
- **Nachrichten-Demo-Chatscreen** hinter dem bislang funktionslosen "Nachricht"-Button.
- **Auftrags-Detailscreen** (von Kunde und Partner gemeinsam genutzt) zeigt jetzt Objekttyp, Zusatzleistungen, Zugangsart, Partnerbetrieb und Status auf demselben Detailniveau wie die Objektanlage.

### Bewusst verworfen
- Würzburg-Open-Data-Adressverzeichnis als Autocomplete-Quelle (nur 12 Verwaltungskontakte, keine Straßenliste) — siehe Memory.

### Wichtige Lektion
Claude Code hat keinen Zugriff auf diesen Chat-Verlauf — alle Spezifikationen müssen vollständig ausformuliert übergeben werden, "wie zuvor besprochen" funktioniert nicht. Dieses PROGRESS.md ist der Ersatz dafür.

## Zeitplan

- **September** ist der einzige Monat mit voller Kapazität für Feldarbeit: ca. 12–15 Hausverwaltungen, 10 AirBnB-Hosts, 5–10 Reinigungsbetriebe persönlich ansprechen.
- Ab Oktober: deutlich reduzierte Kapazität.
- **Pilot läuft komplett manuell** (Excel/WhatsApp/Telefon/PDF-Formular) — kein fertiges Produkt vor dem Pilot, der Prototyp ist reines Gesprächswerkzeug.
- Freigabe 2 (Zielmarke): mindestens 3 Hausverwaltungen + 5 AirBnB-Zusagen, sonst wird die Phase wiederholt statt übersprungen.

## Nächste Schritte

1. Prototyp ist funktional fertig (Wave 1–4) — nächster Schritt wäre gezieltes Feedback aus Testgesprächen, kein neuer Screen-Grundbau
2. Fachanwalt (AGB, Arbeitsrecht) und Steuerberater (Rechtsform, Kleinunternehmerregelung) kontaktieren
3. DPMA-Prüfung für "Mainu"
4. Rang-Namen und Servicegebühr-Prozentsätze final mit Seedi/Jannis/Kai abstimmen
5. September-Feldarbeit vorbereiten (Terminlisten Hausverwaltungen/AirBnB-Hosts/Betriebe)

## Feste Regeln — niemals brechen

- Immer **"Servicegebühr"**, nie "Provision" oder "Plattformgebühr"
- **Kein Festpreissystem**, unter keinen Umständen
- **Freigabe-Klausel** (Direktvertrag nach Erstvermittlung) dauerhaft entfernt
- Vater/Entwicklerteam **niemals** in Team-facing Dokumenten
- Jermaine wird am Anfang jeder Antwort mit Namen angesprochen, erwartet direkte, kritische statt beschönigende Rückmeldung
