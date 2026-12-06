# Architecture — Open IAM Rule Editor

**Status:** Draft

<!--
**Hard Rule:** Diese Datei enthält *keine* Wellen, Slices, Commit-Hashes
oder Closure-Daten, **keine ADR-Bezüge** — die Sicht steht im
Stabilitäts-Rang über der ADR — und **keine Historie**: `Letzte Änderung`
oben ist ein Frische-Marker, kein Protokoll. Die zeitliche Schicht lebt in
`docs/plan/planning/in-progress/roadmap.md` und den späteren Closure-Notizen.
Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Architektur-Sicht.

-->

## 1. Komponenten-Übersicht

<!--
Regeln dieser Sektion: **Hier werden die `ARC-*` für Komponenten vergeben** —
eine Zeile je Kasten des Diagramms, damit es *eine* Stelle gibt. Die Kennung
ist eine Adresse, damit ein Slice sagen kann, welche Komponente er
berührt; sie ist **keine** Anforderung. Gezählt wird fortlaufend je Datei —
§3 setzt die Reihe fort, statt neu zu beginnen (Baseline-Regelwerk
`grundlagen-source-precedence.md` §ID-Schema als Klammer, §Vergabe).
-->

```mermaid
flowchart TD
    A[ARC-001 Web-Shell] --> B[ARC-002 Paketmodell]
    A --> C[ARC-003 Ausdruck und Regeln]
    A --> D[ARC-004 Prozess]
    A --> E[ARC-005 Policy und SoD]
    A --> F[ARC-006 JSON und Dateien]
    C --> B
    D --> B
    E --> B
    F --> B
    B --> G[ARC-007 Validierung]
    G --> H[ARC-008 Katalog]
    B --> I[ARC-009 Entwürfe]
    A --> J[ARC-010 Connected]
    H --> J
    J --> K[ARC-011 Bridge]
    K --> L[ARC-012 Open IAM]
    M[ARC-013 Fixtures] --> G
```

| ID | Verantwortung |
|---|---|
| ARC-001 | Web-Shell und Kontext |
| ARC-002 | Paketmodell und AST |
| ARC-003 | Formular- und Ausdruckseditor |
| ARC-004 | Prozessgraph und Formular |
| ARC-005 | Policy- und SoD-Editor |
| ARC-006 | JSON-Editor und Import/Export |
| ARC-007 | Validierungsworker |
| ARC-008 | Katalogadapter |
| ARC-009 | Lokaler Entwurfsspeicher |
| ARC-010 | Connected-Client |
| ARC-011 | Optionale serverseitige Bridge |
| ARC-012 | Open-IAM-Portgrenze |
| ARC-013 | Testfixtures |

Die visuelle Projektion der Komponenten ARC-001 bis ARC-006 beschreibt das [UI-Design](ui-design.md).

## 2. Schichten und Constraints

<!--
Regeln dieser Sektion: Welche ADR eine Layering-Regel verbindlich macht,
deklariert die ADR aufwärts in ihrem `Schärft:`-Feld — kein ADR-Bezug in dieser
Sicht (Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)).

Eine Schicht ist eine *Gruppierung* über Komponenten, keine eigene Sache:
Fällt sie mit einer Komponente zusammen, nennt die Zeile deren `ARC-*` aus §1;
umfasst sie mehrere, bleibt die Spalte leer und die Constraint gilt für alle.
-->

TypeScript, React, Vite, XYFlow, Monaco, Ajv, pnpm, Vitest und Playwright sind vorgeschlagene Technologien. Domain und
Validierung sind unabhängig von React und Netzwerk. UI-Graph ist Projektion des AST, keine zweite Prozesssprache. Worker
prüft Struktur und Typen ohne Ausführung. Bridge ist optional im Standalone-Betrieb, im Connected-Betrieb für nicht
exponierte Ports erforderlich; kein direkter Zugriff auf Kernspeicher.

## 3. Externe Abhängigkeiten

<!--
Regeln dieser Sektion: Auch die Schnittstelle zu einem externen System trägt
eine `ARC-*` — die Kennung benennt den *Berührungspunkt*, nicht das fremde
System (Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer).
-->

| Grenze | Vertrag |
|---|---|
| ARC-012 | SchemaQueryPort, RuleCatalogPort, PolicyQueryPort |
| ARC-011 | Transport und Authentifizierung noch festzulegen |
| ARC-013 | SPEC-464 und Kern-Vertragsfixtures |

## 4. Sequenz-Diagramme

### Import und Bearbeitung

```mermaid
sequenceDiagram
    actor U as Autor
    participant F as JSON-Editor
    participant M as Paketmodell
    participant V as Validierung
    U->>F: Datei importieren
    F->>F: Striktes Parsing
    F->>M: Gültiger AST
    M->>V: AST und Katalog
    V-->>U: Lokale Diagnosen
    U->>F: Export
    F-->>U: Paketdatei
```

### Entgegennahme und Aktivierung

```mermaid
sequenceDiagram
    actor U as Berechtigter Anwender
    participant C as Connected-Client
    participant B as Bridge
    participant K as Open IAM
    U->>C: Paket und externer Nachweis
    C->>B: submit
    B->>K: RuleCatalogPort.submit
    K-->>C: Ergebnis
    U->>C: Explizite Aktivierung
    C->>B: activate
    B->>K: RuleCatalogPort.activate
    K-->>C: Autoritatives Ergebnis
```

Bridge-Aufrufe sind logische Operationen, keine festgelegten HTTP-Routen.

## 5. Fehlermodelle und Resilienz

Lokale Fehler bleiben vom Kern getrennt. Keine automatische Wiederholung von submit oder activate bei unbekanntem
Ausgang; Status autoritativ klären. Offline-Bearbeitung bleibt möglich. Abgebrochene Worker-Prüfung liefert keinen
Erfolg. Kontextwechsel verwirft laufende Antworten.

## 6. Vertrauensgrenzen und Datenflüsse

<!--
Regeln dieser Sektion: Eine Vertrauensgrenze liegt dort, wo Daten oder Steuerung
von außen nach innen kreuzen. Sie sitzt an einer Schnittstelle und trägt deren
`ARC-*` aus §1 oder §3 — **keine neuen Kennungen**; ein Datenfluss ohne eigene
Schnittstelle steht bei den `ARC-*` seiner Endpunkte. **Keine Bedrohungen, kein
Minderungsstand**: Ihr Ausgang steht als `LH-*` mit Prüfung, als ADR oder als
Slice in `open/` (Baseline-Regelwerk `modul-04-adrs.md` §Bedrohung, Grenze,
Ausgang; `modul-03-spec.md` §Ziel-Form: Architektur-Sicht).
-->

Importdateien sind nicht vertrauenswürdig. Keine Ausführung von Paketinhalt; CSP, sichere Textdarstellung und keine
externen CDN-Ressourcen. Keine privaten Schlüssel, keine Klartext-Pseudonymdaten, keine Tokens in persistentem
Browser-Speicher. Lokale Entwürfe nur explizit speichern; getrennt nach Kontext. Kern prüft Berechtigung, Signatur,
Scope und Audit. Bridge muss Aufruferkontext erhalten, kein privilegiertes Sammelkonto.

