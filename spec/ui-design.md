# UI-Design — Open IAM Rule Editor

**Status:** Draft · 0.1.0

## 1. Geltungsbereich

Dieses Dokument konkretisiert Darstellung und Bedienung der bestehenden Anforderungen. Es ändert weder die
Paketsemantik noch die externen Verträge. Maßgeblich bleiben [Lastenheft](lastenheft.md),
[Specification](specification.md) und [Architecture](architecture.md). Die Mockups sind statische, illustrative
Entwürfe; sie belegen keine Implementierung. Beispiele ohne vollständigen Katalog sind keine gültigen Testpakete.

## 2. Designsystem

Desktop-first, technisch und informationsdicht. Light und Dark Mode verwenden semantische Tokens; keine
Statusinformation allein durch Farbe. System-Sans für UI, Monospace für JSON, IDs und Ausdrücke.
Abstände 4/8/12/16/24/32 px; Standardtext 14–16 px, Zeilenhöhe mindestens 1,4. Fokus sichtbar, Zielgröße
mindestens 24 × 24 CSS-px, bevorzugt 44 × 44. Kontrast mindestens 4,5:1 für normalen Text und 3:1 für
relevante nichttextliche Elemente. WCAG 2.2 AA ist das Ziel, nicht bereits nachgewiesen.

| Token | Dark | Light |
|---|---|---|
| Hintergrund | #101722 | #F5F7FA |
| Oberfläche | #172230 | #FFFFFF |
| Text | #E6EDF5 | #172230 |
| Sekundärtext | #A9BDD3 | #42566D |
| Akzent | #82B8EE | #185A9D |
| Fehler | #FFB4AB | #A51D20 |
| Warnung | #FFD18A | #795000 |
| Erfolg | #A0E4B0 | #176A37 |

Lucide und shadcn/ui sind Kandidaten, keine verbindlich ausgewählten Abhängigkeiten. Deutsch und Englisch;
JSON-Feldnamen, IDs und Fehlercodes bleiben unverändert. Kein Übersetzen von Paketwerten.

## 3. Shell und Navigation

Kopfzeile mit Paketkennung, Version, Validierung und Export; links Paketbaum, mittig Editor-Tabs, rechts
Eigenschaften, unten Diagnosen und Status. Seitenleisten einklappbar und per Tastatur verstellbar.
Ab 1280 px alle Bereiche sichtbar; 768–1279 px Eigenschaften als Drawer; darunter gestapelte Formulare
und lesbare Graphliste. Kein ausschließlich per Drag-and-drop erreichbarer Vorgang. Graphen dürfen intern
scrollen; der übrige Inhalt muss bei 320 CSS-px ohne horizontales Scrollen nutzbar bleiben.

## 4. Ansichten und visuelle Referenzen

| Ansicht | Bezug | Mockup |
|---|---|---|
| Regelpakete | LH-FA-01, 15, 17 | [SVG](mockups/dashboard.svg) |
| Paketrahmen | LH-FA-01, 02 | [SVG](mockups/package-editor.svg) |
| Regel: display_name | LH-FA-04, 05 | [SVG](mockups/rule-editor.svg) |
| Ausdruck: display_name | LH-FA-03, 12 | [SVG](mockups/expression-editor.svg) |
| Prozess: finance_onboarding | LH-FA-06, 07, 08 | [SVG](mockups/process-editor.svg) |
| Funktionstrennung | LH-FA-09 | [SVG](mockups/segregation-editor.svg) |
| Policy-Modell | LH-FA-10, 11 | [SVG](mockups/policy-editor.svg) |
| Validierung | LH-FA-14 | [SVG](mockups/validation.svg) |
| Integrität und Freigabe | LH-FA-16, 17 | [SVG](mockups/approval.svg) |
| JSON-Ansicht | LH-FA-13 | [SVG](mockups/json-editor.svg) |
| Typkatalog | LH-FA-02, 12 | [SVG](mockups/catalog.svg) |
| Versionsvergleich | LH-FA-15 | [SVG](mockups/version-diff.svg) |
| Arbeitsbereich | LH-FA-18 | [SVG](mockups/workspace.svg) |

## 5. Interaktionsverträge

- Paketrahmen: Formatversion anzeigen, packageId/version validieren, schemaRefs aus Katalog ableiten bzw. prüfen.
  Geschäftsregel- und Policy-Pakete getrennt halten; keine implizite Löschung bei Wechsel des Pakettyps.
- Regeln: alle vier Wirkungen als typabhängige Formulare. Wechsel der Wirkung mit Vorschau auf verworfene Felder.
  Regel-ID und berechnetes Ziel prüfen; Abhängigkeiten und Zyklen als navigierbare Liste darstellen.
- Ausdrücke: vier Knotenformen, Operatoren ausschließlich nach SPEC-186 des Kerns. Argumente typisiert bearbeiten,
  Reihenfolge per Tastatur ändern, Relationspfad schrittweise wählen. Fehlende Katalogdaten als unbekannt markieren.
  Tiefe 32 beachten; unzulässige Operationen nicht als gültig darstellen. Pseudonymisierung nach Kernvertrag prüfen.
- Prozesse: Graph ist Projektion des Paketmodells. Knoten und Kanten über Formulare oder Graph bearbeiten;
  alle Schritttypen nach Specification, Trigger, retryPolicy, timeoutPolicy und processAborts erreichbar machen.
  Keine zusätzlichen Start-/End-Knoten serialisieren. END ist nur dort ein Ziel, wo der Kernvertrag es erlaubt.
- SoD: Rollen-IDs und rationale bearbeiten; doppelte Rollen und fehlende Referenzen anzeigen.
- Policy: Regeln, protectedAttributes und testCases mit typisierten Formularen; Kernsimulation separat anzeigen.
  Kein lokales Simulationsergebnis als autoritative Entscheidung ausgeben.
- JSON: ungültigen Text in separatem Puffer behalten; grafische Bearbeitung bei Konflikt sperren, Rückkehr zum
  letzten gültigen Modell anbieten. Unbekannte Felder nicht stillschweigend entfernen. Keine Layoutfelder exportieren.
- Katalog: Quelle, Aktualität und fehlende Snapshots anzeigen; nur lesend. Bei Wechsel erneute Typprüfung.
- Versionen: JSON- und semantischer Diff; Arrays nicht zur Anzeige umsortieren, wenn Reihenfolge semantisch ist.
- Freigabe: Digest, Scope, Installation, Nachweise und Status getrennt vom Paket. Nach Paketänderung alte Nachweise
  als nicht passend markieren. Keine privaten Schlüssel speichern; keine lokale Aktivierung.
- Arbeitsbereich: Undo/Redo für Modelländerungen, getrennte Layoutpersistenz, Wiederherstellung mit Bestätigung.
  Keine implizite Übertragung lokaler Entwürfe. Verlassen mit ungespeicherten Änderungen bestätigen.

## 6. Zustände, Diagnosen und Tastatur

Jede Ansicht unterstützt leer, laden, bereit, ungültig, nicht verfügbar und Fehler; Connected zusätzlich offline,
veraltet und Zugriff verweigert. Bei laufender Übergabe Doppelauslösung verhindern; unklaren Ausgang nicht als
Erfolg anzeigen. Lokale und autoritative Diagnosen getrennt kennzeichnen. Originalcode und Pfad erhalten;
bei unbekanntem Pfad Paketdiagnose anzeigen. Keine erfundenen Kernantworten. Statusänderungen über Live-Region
ankündigen; Fokus bei Fehlernavigation gezielt setzen. Dialoge mit Fokus-Rückgabe und Escape, sofern abbrechbar.
Tab/Shift-Tab, Enter, Escape, Pfeiltasten im Baum, Ctrl/Cmd+Z und Ctrl/Cmd+Shift+Z; keine Browser-Shortcuts
unbegründet überschreiben. Graph besitzt eine gleichwertige Listenansicht mit Übergangseditor.

## 7. Abnahme und Nachweise

| Prüffall | Erwartung |
|---|---|
| UI-01 | SPEC-464 importieren, alle Regeln und Prozessschritte anzeigen, verlustfrei exportieren |
| UI-02 | Ungültiger Ausdruck zeigt Typfehler und Pfad; keine stillschweigende Korrektur |
| UI-03 | Prozess vollständig ohne Maus bearbeiten; Graph und JSON bleiben konsistent |
| UI-04 | Policy-Paket lässt keine gewöhnlichen Regeln hinzufügen |
| UI-05 | Kernfehler bleibt mit Originalcode und Pfad sichtbar |
| UI-06 | Paketänderung entwertet nicht passende Freigabenachweise |
| UI-07 | Offline/fehlende Bridge verhindert autoritative Statusbehauptung |
| UI-08 | Tastatur, Zoom, Kontrast, Screenreader und beide Themes manuell und automatisiert prüfen |
| UI-09 | Entwurf wiederherstellen; Layout bleibt außerhalb der Paketdatei |

Die UI-Prüffälle ergänzen bestehende Vertragsprüfungen, ersetzen sie nicht. SVGs zeigen exemplarisch den Dark
Mode bei 1440 × 900; Light Mode, responsive Zustände und Interaktionen sind textuell spezifiziert.
