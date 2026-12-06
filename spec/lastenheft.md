# Lastenheft — Open IAM Rule Editor

**Version:** 0.1.0

**Status:** Draft

**Datum:** 2026-12-05

<!--
**Version:** 0.1.0 (`Major.Minor.Patch`). Ab `Accepted` ist der Bump der
Fußabdruck des Change Requests; **welche Stelle** steigt, deklariert dein Repo
in `harness/conventions.md` (Baseline-Regelwerk
`grundlagen-source-precedence.md` §Spec-Stratifizierung).
-->

<!--
**Status:** Draft | In Review | Accepted — gilt dem **Dokument**, nicht der
einzelnen Anforderung. Vor `Accepted` frei änderbar, ohne Change Request, ohne
Historie-Zeile; ab `Accepted` ist jede Änderung eine Vertragsänderung
(Baseline-Regelwerk `grundlagen-source-precedence.md`
§Spec-Stratifizierung).
-->

## 1. Zweck und Geltungsbereich

Eigenständige Web-UI für alle deklarativen Regelpaketbestandteile. Standalone und Connected gehören zum fachlichen
Lieferumfang. Open IAM bleibt autoritativ. Grundlage: bereitgestellte spec.zip; lokale IDs sind von Open-IAM-IDs
getrennt.

## 2. Stakeholder

| Stakeholder | Erwartung |
|---|---|
| Regelautor | Typisierte Bearbeitung |
| Freigebender | Nachvollziehbarer Inhalt und Digest |
| IAM-Betreiber | Sichere Anbindung |
| Sicherheitsverantwortliche | Keine Umgehung der Governance |

## 3. Funktionale Anforderungen

<!--
Regeln dieser Sektion: ID-Schema `<PREFIX>-FA-<NN>` — mit Bereichssegment
`<PREFIX>-FA-<BEREICH>-<NNN>`, wenn dein Repo den Zählraum je Sub-Area führt
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Vergabe). Das Präfix ist im ganzen
Repo dasselbe und taucht in Make-Target-Kommentaren, ADRs und Commits wieder auf
(Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer). Jede
Anforderung trägt drei Pfade — Happy · Boundary · Negative — plus Out-of-Scope
(Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Akzeptanzkriterium). Eine
Anforderung, deren Bedarf ersatzlos entfällt, wird **nicht gelöscht**, sondern
trägt den Vermerk *zurückgezogen* im Titel; die Nummer bleibt vergeben
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Spec-Stratifizierung).
-->

### LH-FA-01 — Paketrahmen und Dateiaustausch

**Beschreibung:** JSON-Datei anlegen, importieren und verlustfrei exportieren.

**Quelle:** Open IAM SPEC-463, SPEC-027, SPEC-464.

**Akzeptanzkriterien:**

- **Happy Path:** SPEC-464 importieren und strukturgleich exportieren.
- **Boundary:** 64 Zeichen für packageId und version akzeptieren.
- **Negative:** Doppelschlüssel, BOM, Zahlen, null und unbekannte Felder abweisen.

**Out-of-Scope:** Konvertierung fremder Regelsprachen.

### LH-FA-02 — Typkatalog

**Beschreibung:** Registrierte Typen, Attribute, Relationen und Snapshot-Kontext auswählen.

**Quelle:** Open IAM SPEC-255, SPEC-253.

**Akzeptanzkriterien:**

- **Happy Path:** Typkatalog importieren oder über GET /v1/types lesen.
- **Boundary:** Fehlender Snapshot markiert Prüfung als unvollständig.
- **Negative:** Unbekannte Kennung nicht als gültig bestätigen.

**Out-of-Scope:** Typregistrierung ändern.

### LH-FA-03 — Ausdruckseditor

**Beschreibung:** Alle vier Knotenformen und geschlossene Operatoren typisiert bearbeiten.

**Quelle:** Open IAM SPEC-460, SPEC-186.

**Akzeptanzkriterien:**

- **Happy Path:** concat mit TEXT-Argumenten erstellen.
- **Boundary:** Tiefe 32 einschließlich Relationspfad akzeptieren.
- **Negative:** Tiefe 33 oder unbekannten Operator ablehnen.

**Out-of-Scope:** Skripte und Ausführung.

### LH-FA-04 — Regelwirkungen

**Beschreibung:** Alle vier Wirkungen mit kontextabhängigen Feldern bearbeiten.

**Quelle:** Open IAM SPEC-461.

**Akzeptanzkriterien:**

- **Happy Path:** DECIDE mit Erklärung und boolschem when erstellen.
- **Boundary:** Erklärung mit 2000 Zeichen akzeptieren.
- **Negative:** SET_CALCULATED_ATTRIBUTE mit when ablehnen.

**Out-of-Scope:** Regelausführung.

### LH-FA-05 — Abhängigkeiten

**Beschreibung:** Lese- und Schreibabhängigkeiten und lokale Zyklen darstellen.

**Quelle:** Open IAM SPEC-461, SPEC-027.

**Akzeptanzkriterien:**

- **Happy Path:** Zyklus zweier berechneter Attribute markieren.
- **Boundary:** Externe aktive Stände fehlen: Ergebnis unvollständig.
- **Negative:** Doppeltes berechnetes Ziel im Paket ablehnen.

**Out-of-Scope:** Autoritative Aktivierungsprüfung ersetzen.

### LH-FA-06 — Prozesseditor

**Beschreibung:** Alle sieben Schritttypen grafisch und als Formular bearbeiten.

**Quelle:** Open IAM SPEC-462, SPEC-005.

**Akzeptanzkriterien:**

- **Happy Path:** BRANCH mit zwei späteren Zielen erstellen.
- **Boundary:** Letzter Schritt ohne next endet in END.
- **Negative:** Rücksprung oder unbekanntes Ziel ablehnen.

**Out-of-Scope:** BPMN und Prozessausführung.

### LH-FA-07 — Befehle, Ereignisse und Activities

**Beschreibung:** Typisierte Befehlsfelder, Ereignisse und registrierte Activities auswählen.

**Quelle:** Open IAM SPEC-401, SPEC-465, SPEC-462.

**Akzeptanzkriterien:**

- **Happy Path:** APPLY_COMMAND mit passenden Feldern erstellen.
- **Boundary:** Fehlender Activity-Katalog bleibt unvollständig.
- **Negative:** Nicht deklarierte Activity-Parameter ablehnen.

**Out-of-Scope:** Activities implementieren.

### LH-FA-08 — Fristen und Prozessabbrüche

**Beschreibung:** Retry, Timeout und processAborts deklarativ bearbeiten.

**Quelle:** Open IAM SPEC-462, SPEC-005.

**Akzeptanzkriterien:**

- **Happy Path:** processAborts mit definitionId exportieren.
- **Boundary:** maxAttempts 100 akzeptieren.
- **Negative:** maxAttempts 101 ablehnen.

**Out-of-Scope:** Laufende Instanzen direkt abbrechen.

### LH-FA-09 — Funktionstrennung

**Beschreibung:** SoD-Regeln mit Rollenkennungen und Begründung bearbeiten.

**Quelle:** Open IAM SPEC-311, SPEC-186.

**Akzeptanzkriterien:**

- **Happy Path:** Zwei unterschiedliche Rollen auswählen.
- **Boundary:** Begründung mit 2000 Zeichen akzeptieren.
- **Negative:** Doppelte Rollen oder sodRuleId ablehnen.

**Out-of-Scope:** SoD-Ausnahmen genehmigen.

### LH-FA-10 — Berechtigungsmodell

**Beschreibung:** Policy-Regeln, Pfade, Ziele und geschützte Attribute bearbeiten.

**Quelle:** Open IAM SPEC-384, SPEC-383, SPEC-027.

**Akzeptanzkriterien:**

- **Happy Path:** ALLOWANCE mit gültiger condition erstellen.
- **Boundary:** Installationsmodell getrennt vom Mandantenmodell führen.
- **Negative:** Policy mit rules auf Paketebene ablehnen.

**Out-of-Scope:** Autorisierungsentscheidung lokal treffen.

### LH-FA-11 — Policy-Prüffälle

**Beschreibung:** Synthetische TestState und TestRequest bearbeiten und Kernberichte anzeigen.

**Quelle:** Open IAM SPEC-384, SPEC-387.

**Akzeptanzkriterien:**

- **Happy Path:** Prüffall mit expected DENY exportieren.
- **Boundary:** Ohne Kern bleibt Ausführung nicht verfügbar.
- **Negative:** POSSIBLE nicht als ALLOW darstellen.

**Out-of-Scope:** Eigene Policy-Engine.

### LH-FA-12 — Pseudonymisierung

**Beschreibung:** Attributauswahl und Operatoren nach Pseudonymisierungsregeln begrenzen.

**Quelle:** Open IAM SPEC-235, SPEC-238, SPEC-186.

**Akzeptanzkriterien:**

- **Happy Path:** exists für pseudonymisiertes Attribut anbieten.
- **Boundary:** eq nur mit Wert desselben Attributs zulassen.
- **Negative:** concat mit pseudonymisiertem Attribut ablehnen.

**Out-of-Scope:** Klartext rückführen.

### LH-FA-13 — JSON und grafische Synchronisation

**Beschreibung:** Ein gemeinsames Modell für JSON und visuelle Editoren führen.

**Quelle:** Open IAM SPEC-463, SPEC-460, SPEC-462.

**Akzeptanzkriterien:**

- **Happy Path:** Änderung im Formular erscheint in JSON.
- **Boundary:** Ungültiger Text bleibt als separater Entwurf erhalten.
- **Negative:** Ungültiger Text überschreibt gültiges Modell nicht.

**Out-of-Scope:** Layout in Paketdatei speichern.

### LH-FA-14 — Diagnosen und Validierung

**Beschreibung:** Lokale und autoritative Diagnosen getrennt mit Pfaden anzeigen.

**Quelle:** Open IAM SPEC-463, SPEC-461, SPEC-462, SPEC-027.

**Akzeptanzkriterien:**

- **Happy Path:** Ausdruckspfad fokussiert betroffenen Knoten.
- **Boundary:** Unbekannter Pfad bleibt als Originaldiagnose sichtbar.
- **Negative:** Fehler nicht als erfolgreiche Prüfung darstellen.

**Out-of-Scope:** Kernfehler umdeuten.

### LH-FA-15 — Versionen und Vergleich

**Beschreibung:** Lokale Entwürfe und autoritative Stände vergleichen.

**Quelle:** Open IAM SPEC-027, SPEC-041, SPEC-463.

**Akzeptanzkriterien:**

- **Happy Path:** Neuen Entwurf aus veröffentlichtem Stand ableiten.
- **Boundary:** Schlüsselreihenfolge ändert Digest nicht.
- **Negative:** PUBLISHED nicht überschreiben.

**Out-of-Scope:** RETIRED manuell setzen.

### LH-FA-16 — Integrität und Freigabe

**Beschreibung:** Kanonische Bytes, Digest und getrennte Freigabenachweise unterstützen.

**Quelle:** Open IAM SPEC-041, SPEC-185, SPEC-463.

**Akzeptanzkriterien:**

- **Happy Path:** Paket mit externem Nachweis exportieren.
- **Boundary:** INSTALLATION ohne tenantId im Signaturarray.
- **Negative:** Nachweis mit anderem Digest nicht zur Übergabe anbieten.

**Out-of-Scope:** Private Schlüssel speichern.

### LH-FA-17 — Anbindung und Lebenszyklus

**Beschreibung:** Standalone und Connected mit autoritativem submit und activate unterstützen.

**Quelle:** Open IAM SPEC-041, SPEC-027, SPEC-255, SPEC-387.

**Akzeptanzkriterien:**

- **Happy Path:** Empfangenen Stand als DRAFT anzeigen.
- **Boundary:** Ohne verfügbare Schnittstelle bleibt Export möglich.
- **Negative:** Fehlende Berechtigung oder Signatur nicht umgehen.

**Out-of-Scope:** Neue Kern-REST-Endpunkte behaupten.

### LH-FA-18 — Arbeitsbereich und Wiederherstellung

**Beschreibung:** Entwürfe explizit lokal speichern und Layout separat halten.

**Quelle:** Open IAM SPEC-463.

**Akzeptanzkriterien:**

- **Happy Path:** Entwurf nach Neuladen wieder öffnen.
- **Boundary:** Speicherfehler sichtbar melden.
- **Negative:** Mandantenwechsel übernimmt keine fremden Daten.

**Out-of-Scope:** Mehrbenutzer-Kollaboration.

## 4. Nichtfunktionale Anforderungen und Randbedingungen

### LH-QA-01 — Deklarative Sicherheit

Keine Ausführung von Paketinhalt, eval, dynamischem Code oder beliebigen URLs.

### LH-QA-02 — Isolation und Datenschutz

Keine Tokens, Schlüssel, Paketwerte oder Testdaten in Telemetrie; Kontextwechsel leert Caches.

### LH-QA-03 — Ressourcengrenzen

Tiefe 32 nach Kern; lokale Größenlimits vor Parsing, abbrechbare Prüfung im Worker.

### LH-QA-04 — Vertragskompatibilität

Quellstand per SHA-256 fixieren; Änderungen durch Vertragsfixtures nachweisen.

### LH-QA-05 — Bedienbarkeit

Tastaturbedienbare Formulare als Alternative zu Graphen, verständliche Pfade und Fokusführung.

### LH-QA-06 — Testbarkeit

Unit-, Vertrags-, Browser- und reale Kernintegrationstests; kein Freigabeversprechen ohne Nachweis.

### LH-QA-07 — Reproduzierbarkeit

Fixierte Abhängigkeiten, Docker-Build, keine externen CDN-Ressourcen zur Laufzeit.

### LH-RB-01 — Eigenständiges Repository

MIT als Vorschlag; keine Änderung am Open-IAM-Kern vorausgesetzt.

### LH-RB-02 — Autoritativer Kern

Open IAM entscheidet über Typprüfung, Ausführung, Freigabe und Lebenszyklus.

### LH-RB-03 — Normatives Format

Keine UI-Felder, Layoutdaten oder Signaturen in der Paketdatei.

Die visuelle Konkretisierung der Bedienbarkeit (LH-QA-05) steht im [UI-Design](ui-design.md).

## 5. Globale Out-of-Scope-Punkte

Keine eigene Regel-, Prozess- oder Policy-Engine, keine Schlüsselverwaltung, keine Typmutation, keine direkte
Datenbankanbindung.

## 6. Glossar

- Paket: normative JSON-Datei.
- Entwurf: lokaler Arbeitsstand, nicht automatisch DRAFT.
- Snapshot: registrierter Typstand.
- Connected: Anbindung an autorisierte Kernoperationen.

## 7. Historie

<!--
Regeln dieser Sektion: Ab Status `Accepted` ist **jede** Änderung an diesem
Dokument eine Vertragsänderung — auch das **Hinzufügen** einer neuen
Anforderung. Sie entsteht **nur** aus einem Change Request, nie aus einem
ADR oder Slice. Fußabdruck pro angenommenem CR: Version-Bump oben plus eine
Zeile hier, mit dem CR unter „Verweis" (Baseline-Regelwerk
`grundlagen-source-precedence.md` §Spec-Stratifizierung).

**Einzige Ausnahme: die Tatsachenberichtigung** — eine Stelle, die etwas anderes
behauptete, als vereinbart war. Sie braucht keinen Change Request, wenn sie hier
**als solche ausgewiesen** ist und keine Aussage einer Anforderung berührt;
„Verweis" trägt dann `—`. Wer eine Sinn-Änderung so etikettiert, hat die
Trennung von Entscheidung und Umsetzung verloren.

Sind Auftraggeber und Entwickler **dieselbe Person**, fehlt nur die
Ticket-Form, nicht der Vorgang. Dann trägt der **Commit** die Trennung: Die
Änderung an dieser Datei liegt in einem eigenen Commit, **vor** dem Slice, der
sie umsetzt — und „Verweis" nennt diesen Vorgang statt eines Tickets.

**Auch hier gilt die Decken-Regel:** keine ADR, kein Slice, kein Carveout,
keine Welle, kein Verweis auf `specification.md` oder `architecture.md` — in
keiner Spalte. Kein Spec-Stratum nimmt seine Historie davon aus. Die Spalte
„Verweis" trägt den **externen** CR; der steht außerhalb des Repos und damit
außerhalb der Referenz-Richtung. Wer im Repo bemerkt hat, dass eine Änderung
nötig wird, hält das auf seiner Seite fest — etwa in der Closure-Notiz des
Slice (Baseline-Regelwerk `modul-03-spec.md`
§Ziel-Form: Akzeptanzkriterium).
-->

| Version | Datum | Änderung |
|---|---|---|
| 0.1.0 | 2026-12-05 | Initialer Entwurf |

