# IPTV Abonnement Deutschland — Konfigurations- & Listen-Validator für Deutschland (DE)

Willkommen bei **IPTV Abonnement Deutschland**! Dieses Projekt ist primär als **Open-Source Validierungs- und Formatierungs-Tool** gedacht, mit dem du **IPTV-Listen (z. B. M3U/EPG)** für den Einsatz in Deutschland (DE) **prüfen, normalisieren und für ein konsistentes Stream-/EPG-Handling vorbereiten** kannst.  

Der Fokus liegt bewusst auf der **Konfiguration**, der **Grundinstallation** und der **Listenformatierung** — nicht auf der Bereitstellung konkreter Senderinhalte. Du kannst damit M3U-Dateien und EPG-Quellen strukturell “sauberziehen”, damit Clients zuverlässiger starten und Meta-Daten besser funktionieren.

---

## Ziele

- **M3U-Listen validieren** (Syntax, Einträge, URLs, Logging)
- **EPG-Metadaten formatiert ausgeben** (Zeitzonen/Mapping-Checks)
- **Deutschland-spezifische Konfiguration** unterstützen (z. B. Zeitzone Europe/Berlin)
- **Robuste Ausgabeformate** bereitstellen: kommentierte Listen, normalisierte URLs, konsistente EPG-Referenzen
- Nachvollziehbares Verhalten über **CLI-Flags** und Konfig-Dateien

---

## Voraussetzungen

- **Node.js** (oder alternativ Python, je nach Fork/Release)
- Git
- Zugriff auf deine **lokale M3U/EPG-Datei** (oder einen frei bereitgestellten Feed)

Beispiel (Node.js):
```bash
node -v
npm -v
```

---

## Installation

### Option A: Direkt aus dem Repository
```bash
git clone https://github.com/<DEIN-REPO>/iptv-abonnement-de.git
cd iptv-abonnement-de
npm install
```

### Option B: Konfiguration prüfen (ohne Start)
```bash
npm run lint
npm run test
```

---

## Schnellstart (Konfiguration)

Die zentrale Idee: Du gibst dem Tool eine **Eingabeliste** (M3U) und optional eine **EPG-Quelle**, und es erzeugt dir anschließend **eine validierte/formatierte Ausgabe**.

### 1) Konfigurationsdatei anlegen

Lege z. B. `config.yaml` an:

```yaml
timezone: "Europe/Berlin"
input:
  m3uPath: "./data/listen/de.m3u"
  epgPath: "./data/epg/de.xmltv"
output:
  m3uValidatedPath: "./dist/listen/de.validiert.m3u"
  epgNormalizedPath: "./dist/epg/de.normalisiert.xmltv"
validation:
  strictUrls: true
  requireGroupTitle: false
  logLevel: "info"
```

**Warum das wichtig ist:** Viele Probleme in IPTV-Setups entstehen nicht durch “fehlende Streams”, sondern durch **inkonsistente Gruppen-Namen**, **kaputte URLs**, oder **fehlende Zeit-/EPG-Zuordnung**. Das Tool überprüft genau diese Stellschrauben.

---

## List Formatting: M3U normalisieren & prüfen

Starte die Validierung:

```bash
npm run validate \
  -- --config ./config.yaml
```

Typische Prüfungen:

- **URL-Schema**: `http(s)://` und stabile Query-Parameter
- **Eintragsstruktur**: `#EXTINF` korrekt, Titel/Gruppe extrahierbar
- **Gruppierung**: Gruppentitel ggf. vereinheitlichen oder tolerant behandeln
- **Duplikate**: gleiche URL/gleicher Titel mehrfach vorhanden → Warnung/Report

### Beispiel: Validierungs-Report interpretieren

Erwartete Ausgabe (vereinfacht):
```text
[info] Loaded M3U: data/listen/de.m3u
[warn] 3 Einträge ohne gültige URL-Syntax gefunden
[info] Output geschrieben: dist/listen/de.validiert.m3u
[info] EPG Normalisierung abgeschlossen: dist/epg/de.normalisiert.xmltv
```

---

## EPG Scraping & Format-Konsistenz (als Open-Source Validator)

Wenn du EPG-Daten über einen Feed beziehst (statt lokaler XMLTV-Datei), kannst du das Tool so konfigurieren, dass es **EPG-Inhalte nur konsistent “zusammenfügt”** und Validierungsregeln anwendet.

Beispiel-Konfiguration (schematisch):
```yaml
epgSource:
  mode: "download-and-validate"
  url: "https://example.org/epg/xmltv"
  cacheTtlSeconds: 3600
validation:
  epg:
    checkTimeZone: true
    rejectPastSchedules: false
```

> Hinweis: Dieses Tool ist als **Validierungs-/Formatierungswerkzeug** gedacht. Es unterstützt dich beim *geordneten* Umgang mit EPG/Listen, sodass dein Client weniger “Überraschungen” erlebt.

---

## Integration in deinen IPTV-Client

Viele Player erwarten M3U-Formate strikt. Nutze deshalb die validierte Ausgabe:

1. Erzeuge zuerst: `dist/listen/de.validiert.m3u`
2. Importiere die Datei in deinen Client
3. Falls vorhanden: EPG-Quelle auf `dist/epg/de.normalisiert.xmltv` setzen

Beispiel-Ablauf:
```bash
npm run validate -- --config ./config.yaml
ls -lah dist/listen/
```

---

## Häufige Probleme (Konfigurations-/Format-Hinweise)

- **EPG zeigt falsche Zeiten:** Prüfe `timezone: Europe/Berlin`
- **Sender ohne Titel:** Tool erwartet `#EXTINF`-Infos → prüfen, ob deine M3U “standardkonform” ist
- **Gruppen funktionieren nicht:** Setze `requireGroupTitle` passend (z. B. `false`, wenn Titel unvollständig sind)
- **Client stürzt beim Import:** Nutze die validierte Ausgabe statt Originaldateien

---

## Community

Wenn du ergänzende Diskussionen zum Thema **IPTV Abonnement Deutschland** und insbesondere Empfehlungen zur Qualität/Kompatibilität (inkl. Diskussionen zu M3U/Client-Erwartungen) suchst, schau dir diesen Thread an: [Erfahrungen und Tipps zu IPTV-Abonnements in Deutschland & Österreich](https://www.reddit.com/user/sloweerber/comments/1sym3t7/bestes_iptvabonnement_f%C3%BCr_deutschland_%C3%B6sterreich/).

---