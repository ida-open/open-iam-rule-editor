# Specification — Open IAM Rule Editor

**Status:** Draft

## 1. Algorithmen und Datenflüsse

<!--
Regeln dieser Sektion: Tatsächlicher Code gehört in `src/`, nicht hierher.
ID-Schema `<PREFIX>-FA-<NN>.<Buchstabe>` für Verfeinerungen einzelner
Lastenheft-IDs (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Was **keine** einzelne Lastenheft-ID verfeinert,
trägt eine `SPEC-<NNN>` — siehe §2 bis §7.
-->

### LH-FA-01.a — Paketrahmen und Dateiaustausch

JSON-Datei anlegen, importieren und verlustfrei exportieren. Prüfungen: SPEC-464 importieren und strukturgleich
exportieren; 64 Zeichen für packageId und version akzeptieren; Doppelschlüssel, BOM, Zahlen, null und unbekannte Felder
abweisen. Normativ: Open IAM SPEC-463, SPEC-027, SPEC-464.

### LH-FA-02.a — Typkatalog

Registrierte Typen, Attribute, Relationen und Snapshot-Kontext auswählen. Prüfungen: Typkatalog importieren oder über
GET /v1/types lesen; Fehlender Snapshot markiert Prüfung als unvollständig; Unbekannte Kennung nicht als gültig
bestätigen. Normativ: Open IAM SPEC-255, SPEC-253.

### LH-FA-03.a — Ausdruckseditor

Alle vier Knotenformen und geschlossene Operatoren typisiert bearbeiten. Prüfungen: concat mit TEXT-Argumenten
erstellen; Tiefe 32 einschließlich Relationspfad akzeptieren; Tiefe 33 oder unbekannten Operator ablehnen. Normativ:
Open IAM SPEC-460, SPEC-186.

### LH-FA-04.a — Regelwirkungen

Alle vier Wirkungen mit kontextabhängigen Feldern bearbeiten. Prüfungen: DECIDE mit Erklärung und boolschem when
erstellen; Erklärung mit 2000 Zeichen akzeptieren; SET_CALCULATED_ATTRIBUTE mit when ablehnen. Normativ: Open IAM
SPEC-461.

### LH-FA-05.a — Abhängigkeiten

Lese- und Schreibabhängigkeiten und lokale Zyklen darstellen. Prüfungen: Zyklus zweier berechneter Attribute markieren;
Externe aktive Stände fehlen: Ergebnis unvollständig; Doppeltes berechnetes Ziel im Paket ablehnen. Normativ: Open IAM
SPEC-461, SPEC-027.

### LH-FA-06.a — Prozesseditor

Alle sieben Schritttypen grafisch und als Formular bearbeiten. Prüfungen: BRANCH mit zwei späteren Zielen erstellen;
Letzter Schritt ohne next endet in END; Rücksprung oder unbekanntes Ziel ablehnen. Normativ: Open IAM SPEC-462,
SPEC-005.

### LH-FA-07.a — Befehle, Ereignisse und Activities

Typisierte Befehlsfelder, Ereignisse und registrierte Activities auswählen. Prüfungen: APPLY_COMMAND mit passenden
Feldern erstellen; Fehlender Activity-Katalog bleibt unvollständig; Nicht deklarierte Activity-Parameter ablehnen.
Normativ: Open IAM SPEC-401, SPEC-465, SPEC-462.

### LH-FA-08.a — Fristen und Prozessabbrüche

Retry, Timeout und processAborts deklarativ bearbeiten. Prüfungen: processAborts mit definitionId exportieren;
maxAttempts 100 akzeptieren; maxAttempts 101 ablehnen. Normativ: Open IAM SPEC-462, SPEC-005.

### LH-FA-09.a — Funktionstrennung

SoD-Regeln mit Rollenkennungen und Begründung bearbeiten. Prüfungen: Zwei unterschiedliche Rollen auswählen; Begründung
mit 2000 Zeichen akzeptieren; Doppelte Rollen oder sodRuleId ablehnen. Normativ: Open IAM SPEC-311, SPEC-186.

### LH-FA-10.a — Berechtigungsmodell

Policy-Regeln, Pfade, Ziele und geschützte Attribute bearbeiten. Prüfungen: ALLOWANCE mit gültiger condition erstellen;
Installationsmodell getrennt vom Mandantenmodell führen; Policy mit rules auf Paketebene ablehnen. Normativ: Open IAM
SPEC-384, SPEC-383, SPEC-027.

### LH-FA-11.a — Policy-Prüffälle

Synthetische TestState und TestRequest bearbeiten und Kernberichte anzeigen. Prüfungen: Prüffall mit expected DENY
exportieren; Ohne Kern bleibt Ausführung nicht verfügbar; POSSIBLE nicht als ALLOW darstellen. Normativ: Open IAM
SPEC-384, SPEC-387.

### LH-FA-12.a — Pseudonymisierung

Attributauswahl und Operatoren nach Pseudonymisierungsregeln begrenzen. Prüfungen: exists für pseudonymisiertes Attribut
anbieten; eq nur mit Wert desselben Attributs zulassen; concat mit pseudonymisiertem Attribut ablehnen. Normativ: Open
IAM SPEC-235, SPEC-238, SPEC-186.

### LH-FA-13.a — JSON und grafische Synchronisation

Ein gemeinsames Modell für JSON und visuelle Editoren führen. Prüfungen: Änderung im Formular erscheint in JSON;
Ungültiger Text bleibt als separater Entwurf erhalten; Ungültiger Text überschreibt gültiges Modell nicht. Normativ:
Open IAM SPEC-463, SPEC-460, SPEC-462.

### LH-FA-14.a — Diagnosen und Validierung

Lokale und autoritative Diagnosen getrennt mit Pfaden anzeigen. Prüfungen: Ausdruckspfad fokussiert betroffenen Knoten;
Unbekannter Pfad bleibt als Originaldiagnose sichtbar; Fehler nicht als erfolgreiche Prüfung darstellen. Normativ: Open
IAM SPEC-463, SPEC-461, SPEC-462, SPEC-027.

### LH-FA-15.a — Versionen und Vergleich

Lokale Entwürfe und autoritative Stände vergleichen. Prüfungen: Neuen Entwurf aus veröffentlichtem Stand ableiten;
Schlüsselreihenfolge ändert Digest nicht; PUBLISHED nicht überschreiben. Normativ: Open IAM SPEC-027, SPEC-041,
SPEC-463.

### LH-FA-16.a — Integrität und Freigabe

Kanonische Bytes, Digest und getrennte Freigabenachweise unterstützen. Prüfungen: Paket mit externem Nachweis
exportieren; INSTALLATION ohne tenantId im Signaturarray; Nachweis mit anderem Digest nicht zur Übergabe anbieten.
Normativ: Open IAM SPEC-041, SPEC-185, SPEC-463.

### LH-FA-17.a — Anbindung und Lebenszyklus

Standalone und Connected mit autoritativem submit und activate unterstützen. Prüfungen: Empfangenen Stand als DRAFT
anzeigen; Ohne verfügbare Schnittstelle bleibt Export möglich; Fehlende Berechtigung oder Signatur nicht umgehen.
Normativ: Open IAM SPEC-041, SPEC-027, SPEC-255, SPEC-387.

### LH-FA-18.a — Arbeitsbereich und Wiederherstellung

Entwürfe explizit lokal speichern und Layout separat halten. Prüfungen: Entwurf nach Neuladen wieder öffnen;
Speicherfehler sichtbar melden; Mandantenwechsel übernimmt keine fremden Daten. Normativ: Open IAM SPEC-463.

## 2. Datenstrukturen und Schemas

<!--
Regeln dieser Sektion: Jede Struktur trägt eine `SPEC-<NNN>` — eine Adresse,
keine Anforderung (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Gezählt wird fortlaufend je Datei, nicht je Sektion
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Vergabe).
-->

### SPEC-001 — UI-Vertrag: Paketdatei, Digest und Unterschriften

Normative Referenz: Open IAM SPEC-463. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

> Technische Ausführung von
> [LH-FA-14](lastenheft.md#lh-fa-14--integrität-und-freigabe-deklarativer-regelpakete); ergänzt SPEC-027, SPEC-041 und
> SPEC-185.
>
> 1. **Datei:** Ein Paket ist ein JSON-Objekt in UTF-8 ohne Byte-Order-Mark:
>
>    ```text
>    { formatVersion: "1", packageId, version, metadata?, schemaRefs?, rules?, processes?, processAborts?,
>      segregationRules?, policyModel? }
>    ```
>
>    - a) `packageId` und `version` entsprechen `[A-Za-z0-9._-]{1,64}`.
>    - b) `schemaRefs` ist die Liste der `typeId`, die `rules` und `processes` an `typeId`, `trigger` und `fields`
>      nennen; eine fehlende weist die Übergabe ab.
>    - c) `rules` folgt SPEC-461, `processes` SPEC-462, `processAborts` ist `[{ definitionId }]` (SPEC-005 Nr. 4),
>      `segregationRules` SPEC-311 Nr. 1, `policyModel` führt die Felder nach SPEC-384; eine Konstante wie `TENANT` oder
>      `ANY` steht dort als Zeichenkette, `condition` als Ausdruck (SPEC-460).
>    - d) `metadata` ist ein Objekt aus Zeichenketten; es ist mit unterschrieben und wird nie ausgewertet.
>    - e) Mandant, Installation, `digest`, `dependencyGraph`, Status und Unterschriften stehen nicht in der Datei.
> 2. **Einschränkungen:** Die Datei führt keine JSON-Zahl und kein `null` (Zahlen stehen als Text), Schlüssel allein aus
>    `[A-Za-z0-9_]`, keinen doppelten Schlüssel, in Zeichenketten weder U+007F noch ein einzelnes Surrogat und kein
>    unbekanntes Feld. Ein Verstoß ist `RULE_PACKAGE_REJECTED` mit Feldpfad, innerhalb einer Prozessdefinition ein
>    unbekanntes oder fehlendes Feld `PROCESS_DEFINITION_INVALID`; nichts wird gespeichert.
> 3. **Kanonische Form:** die Form nach RFC 8785 (JSON Canonicalization Scheme). Unter Nr. 2 heißt das: ohne Leerraum,
>    Schlüssel je Objekt aufsteigend nach Bytes, Arrays in ihrer Reihenfolge, in Zeichenketten allein `"`, `\` und die
>    Zeichen unter U+0020 maskiert. `jq -cjS .` (jq 1.7) erzeugt für eine zulässige Datei dieselben Bytes.
> 4. **Digest:** `sha256:` und die 64 Hexziffern in Kleinschreibung von SHA-256 über die kanonische Form der ganzen
>    Datei. Das Framework bildet ihn selbst; Leerraum und Reihenfolge der Schlüssel der übergebenen Datei ändern ihn
>    nicht. Es speichert die kanonische Form mit dem Stand.
> 5. **Bezug auf die Typen:** Die Datei nennt keine Snapshot-Version. Entgegennahme, Aktivierung und Laden prüfen die
>    Typen gegen die registrierten Snapshots (SPEC-255 Nr. 4). Ist ein aktiver Stand gegen sie nicht mehr typprüfbar,
>    scheitern seine Auswertungen und jede Mutation, die eine seiner Regeln braucht, mit `RULE_SNAPSHOT_UNAVAILABLE`,
>    bis ein späterer Stand aktiviert ist.
> 6. **Unterschriebene Bytes:** die kanonische Form eines JSON-Arrays aus Zeichenketten in dieser Reihenfolge:
>
>    ```text
>    ["rule-package", role, installationId, scope.kind, scope.tenantId, packageId, version, digest,
>     approvalPolicyVersion, signedAt]
>    ```
>
>    - a) Bei `kind = INSTALLATION` entfällt `scope.tenantId` als Element.
>    - b) `signedAt` hat die Form nach SPEC-268; `approvalPolicyVersion` entspricht `[A-Za-z0-9._-]{1,64}` und wird
>      festgehalten, nicht gedeutet.
>    - c) Verfahren je Schlüssel (`algorithm` der Allowlist, SPEC-185): `ED25519` unterschreibt die Bytes (RFC 8032,
>      64 Byte), `ECDSA_P256` mit SHA-256 in DER (`ECDSA-Sig-Value`). `signature` ist Base64 mit Auffüllzeichen
>      (RFC 4648 Abschnitt 4), ebenso `publicKey` der Allowlist als DER `SubjectPublicKeyInfo`. Beide sind kanonisch
>      kodiert: Der Wert gleicht dem erneut kodierten dekodierten Wert. Eine `signature` in anderer Form ist eine
>      ungültige Unterschrift; für `publicKey` gilt SPEC-336 Nr. 1.
> 7. **Übergabe:** `submit(context, package, approval)` nimmt die Bytes der Datei und den `PackageApproval` (SPEC-041)
>    mit `author?` und `approver?`. Weichen `packageId`, `version` oder `digest` des Nachweises von der Datei ab, ist
> das
>    `RULE_PACKAGE_INTEGRITY_FAILED`; `installationId` und `scope` prüft SPEC-041 d).
>

### SPEC-002 — UI-Vertrag: Regelpaket

Normative Referenz: Open IAM SPEC-027. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

> `RulePackage { tenantId, packageId, version, schemaRefs, rules, processes?, processAborts?, segregationRules?,
> policyModel?, dependencyGraph, digest }`;
> `policyModel` ist das Berechtigungsmodell, ein Paket damit führt weder `rules` noch `processes` noch
> `segregationRules`
> (SPEC-384); `processes` sind die Prozessdefinitionen und `processAborts` die Abbrüche früherer Instanzen (SPEC-005),
> beide vom `digest` erfasst; `segregationRules` sind die Funktionstrennungsregeln (SPEC-186 Nr. 6, SPEC-311);
> `dependencyGraph` nennt je Regel die Attribute, die sie liest und schreibt, mit dem Pfad aus Relationen, über den sie
> gelesen werden (SPEC-186 Nr. 3), und ist die Grundlage der Zyklusprüfung und der Auslösung der Neuberechnung
> ([LH-FA-03.a](#lh-fa-03a--recalculation)); das Framework leitet ihn aus den Regeln ab (SPEC-461). Datei, Digest und
> Unterschriften führt SPEC-463. Der Lifecycle-Status ist ein getrennter, nur vorwärts fortgeschriebener
> Eintrag `RulePackageLifecycle { packageId, version, digest, status, causes? }` mit
> `status = DRAFT | PUBLISHED | RETIRED` (SPEC-008): `DRAFT` ist ein entgegengenommener, nie aktivierter Stand,
> `PUBLISHED` der aktive Stand und entsteht allein mit `activate`, `RETIRED` entsteht allein durch die Aktivierung eines
> späteren Stands desselben Pakets in derselben Transaktion (SPEC-041 f)); eine Operation, die einen Stand zurückzieht
> oder beendet, gibt es nicht. Ab `PUBLISHED` ist der Inhalt unveränderlich; der `digest` bezieht sich ausschließlich
> auf
> den Inhalt, nicht auf den Status. Auswertung pinnt genau eine veröffentlichte Version; bei fehlendem Snapshot wird vor
> fachlicher Mutation mit `RULE_SNAPSHOT_UNAVAILABLE` abgebrochen. Ein Regelpaket und seine Versionen gehören zu einem
> Mandanten; `packageId` ist je Mandant eindeutig (SPEC-300 Nr. 7). Das Berechtigungsmodell der Installation
> ([LH-FA-50](lastenheft.md#lh-fa-50--berechtigungsmodell) j)) gehört keinem Mandanten; seine Pakete tragen keine
> `tenantId`, ihre Installation nennt der Freigabenachweis (SPEC-041), und `packageId` ist je Installation eindeutig.
>

### SPEC-003 — UI-Vertrag: Ausdrücke: Form, Werte und Typen

Normative Referenz: Open IAM SPEC-460. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

> Technische Ausführung von [LH-FA-03](lastenheft.md#lh-fa-03--berechnete-attribute-und-dauerhafte-neuberechnung),
> [LH-QA-01](lastenheft.md#lh-qa-01--sicherheit-ausschließlich-deklarative-kundenlogik) und
> [LH-QA-14](lastenheft.md#lh-qa-14--ressourcengrenzen-und-sichere-fehler).
>
> 1. **Eine Form:** Regeln (SPEC-461), Felder und Parameter einer Prozessdefinition (SPEC-462) und `condition` eines
>    Berechtigungsmodells (SPEC-384 Nr. 2 d) und f)) verwenden denselben Ausdruck. Die Datentypen von Ausdruck, Regel
>    und Prozessdefinition liegen in `blf-model`.
> 2. **Knoten:** Ein Ausdruck ist genau eine dieser Formen; ein unbekanntes `op` oder Feld und eine falsche Zahl von
>    `args` weisen die Übergabe ab.
>
>    ```text
>    { "op": "literal", "type": Typ, "value": Wert }
>    { "op": "attr",    "source": Quelle, "name": Name, "path"?: [relationId, …] }
>    { "op": "result",  "stepId": stepId }
>    { "op": Operator oder Funktion (SPEC-186 Nr. 2 und Nr. 3), "args": [Ausdruck, …] }
>    ```
>
>    `result` steht allein in einer Prozessdefinition (SPEC-462 Nr. 3).
> 3. **Quellen von `attr`:**
>    - a) In einer Regel und in einer Prozessdefinition ist `source` allein `resource`: das ausgewertete bzw. das
>      auslösende Objekt (SPEC-462 Nr. 2). `name` ist eine `attributeId` seines Typs oder `$id`, die Objektkennung
>      (`UUID`).
>    - b) In einer Bedingung eines Berechtigungsmodells sind `source` und `name` die Quellen nach SPEC-384 Nr. 2 d) und
>      f), ohne `path` und ohne `$id`. `principal.issuer`, `principal.principalId` und `principal.principalType` sind
>      `TEXT`, `principal.systemRoles` und `call.permissions` `LIST<TEXT>`, `call.time` ist `DATETIME`.
>    - c) `path` ist eine nicht leere Folge von Relationen, jede am bis dahin erreichten Typ deklariert und vorwärts
>      gelesen (SPEC-186 Nr. 3); `name` gilt am erreichten Typ. Hat jede Relation `max` 1, ist das Ergebnis ein Wert
>      oder fehlt, sonst eine Sammlung mit einem Element je erreichtem Weg. Die Elemente stehen aufsteigend nach ihrem
>      Wert, gleiche Werte nebeneinander: `INTEGER` und `DECIMAL` numerisch, jeder andere Typ nach der Bytefolge der
>      kanonischen Textform (Nr. 4, SPEC-443 Nr. 3). Die Ordnung hängt so von keiner Kennung ab, die nicht selbst der
> Wert
>      ist. Ein erreichtes Objekt ohne den Wert trägt kein
>      Element bei. Nachweis: REG-E2E-016 (SPEC-466).
> 4. **Typen und Textform:** `value` eines Literals steht in der Textform seines Typs; dieselbe Textform gilt für
>    Attributwerte in Prüffällen (SPEC-384 Nr. 4). Die Tabelle nennt die zulässige Eingabe; geschrieben wird ein Wert in
>    der kanonischen Form nach SPEC-443 Nr. 3, dieselbe, die in den Inhalts-Digest eines `commandId` eingeht.
>
> | Typ | Textform von `value` | Größe (SPEC-043) |
> |---|---|---|
> | `TEXT` | Zeichenkette | UTF-8-Bytes |
> | `INTEGER` | `-?(0\|[1-9][0-9]*)` im Bereich von 64 Bit mit Vorzeichen | 8 |
> | `DECIMAL` | `-?(0\|[1-9][0-9]*)(\.[0-9]+)?` | 8 |
> | `BOOLEAN` | JSON `true` oder `false` | 1 |
> | `DATE` | `JJJJ-MM-TT`, Jahre 0001 bis 9999 | 8 |
> | `DATETIME` | `JJJJ-MM-TTThh:mm:ssZ`, wahlweise mit 1 bis 6 Nachkommastellen der Sekunde | 8 |
> | `UUID` | 8-4-4-4-12 Hexziffern in Kleinschreibung | 16 |
> | `ENUM` | Name der Konstante | UTF-8-Bytes |
> | `LIST<T>` | JSON-Array aus Textformen von `T` | Summe der Elemente |
>
> 5. **Typprüfung:** Jeder Ausdruck hat bei der Übergabe genau einen Typ aus Literalen, Snapshot (SPEC-254) und
>    Feldtypen. Die einzige selbsttätige Umwandlung ist `INTEGER` nach `DECIMAL`. Ein `ENUM` wird allein mit demselben
>    Attribut oder mit einer Konstante seiner Werteliste verglichen. Ein Verstoß ist `RULE_PACKAGE_REJECTED` bzw.
>    `PROCESS_DEFINITION_INVALID` mit dem Ausdruckspfad.
> 6. **Signaturen** („Zahl“ ist `INTEGER` oder `DECIMAL`):
>
> | `op` | Argumente | Ergebnis |
> |---|---|---|
> | `and`, `or` | mindestens zwei `BOOLEAN` | `BOOLEAN` |
> | `not` | ein `BOOLEAN` | `BOOLEAN` |
> | `eq`, `ne` | zwei Werte desselben Typs, keine Sammlung | `BOOLEAN` |
> | `lt`, `le`, `gt`, `ge` | zwei Zahlen, `TEXT`, `DATE` oder `DATETIME` | `BOOLEAN` |
> | `in` | Wert `T`, `LIST<T>` | `BOOLEAN` |
> | `containsItem` | `LIST<T>`, Wert `T` | `BOOLEAN` |
> | `add`, `sub`, `mul` | zwei Zahlen | `INTEGER`, wenn beide `INTEGER`, sonst `DECIMAL` |
> | `div` | zwei Zahlen | `DECIMAL` |
> | `if` | `BOOLEAN`, `T`, `T` | `T` |
> | `exists` | ein `attr`-Knoten | `BOOLEAN` |
> | `isNull` | ein Ausdruck | `BOOLEAN` |
> | `coalesce` | mindestens zwei `T` | `T` |
> | `abs` | Zahl | Typ des Arguments |
> [Lange Tabellenzeile: siehe normative Originalquelle.]
> [Lange Tabellenzeile: siehe normative Originalquelle.]
> | `floor`, `ceil` | Zahl | `INTEGER` |
> | `concat` | mindestens zwei `TEXT` | `TEXT` |
> | `lower`, `upper`, `trim` | `TEXT` | `TEXT` |
> | `length` | `TEXT` | `INTEGER` |
> | `substring` | `TEXT`, `INTEGER` Beginn, wahlweise `INTEGER` Ende | `TEXT` |
> | `contains`, `startsWith`, `endsWith` | `TEXT`, `TEXT` | `BOOLEAN` |
> | `replaceLiteral` | `TEXT`, gesuchter `TEXT`, Ersatz `TEXT` | `TEXT` |
> | `size`, `isEmpty` | Sammlung | `INTEGER` bzw. `BOOLEAN` |
> | `distinct` | `LIST<T>` | `LIST<T>`, je Wert das erste Vorkommen |
> | `dateAdd` | `DATE` oder `DATETIME`, `INTEGER` Anzahl, Literal `TEXT` Einheit | Typ des ersten Arguments |
> | `dateDiff` | zwei `DATE` oder zwei `DATETIME`, Literal `TEXT` Einheit | `INTEGER` |
> | `toText` | ein Wert, keine Sammlung | `TEXT` in der kanonischen Form nach Nr. 4 |
> | `toNumber` | `TEXT` der Form `-?[0-9]+(\.[0-9]+)?` | `DECIMAL` |
>
> 7. **Zahlen:** Gerechnet wird exakt und dezimal; verglichen wird der Zahlenwert (`1.0` gleicht `1`).
>    - a) Ein `INTEGER`-Ergebnis außerhalb von 64 Bit und ein `DECIMAL`-Ergebnis mit mehr als 38 Stellen (Vor- und
>      Nachkommastellen zusammen, ohne führende und abschließende Nullen) sind `EVALUATION_ERROR`; ebenso eine Division
>      durch null und ein Text, den `toNumber` nicht lesen kann.
>    - b) `div` rundet auf 18 Nachkommastellen, `round` auf die verlangten, beide bei genau der Hälfte von null weg.
>      `floor` rundet nach minus, `ceil` nach plus unendlich.
>    - c) Passt ein berechneter Wert nicht in `precision` und `scale` seines Attributs, ist das `EVALUATION_ERROR`;
>      gerundet wird allein mit `round`.
> 8. **Text:** Ein Zeichen ist ein Unicode-Codepunkt, auch für `@Size` (SPEC-253 Nr. 3). Es wird nicht normalisiert.
>    `eq` und die Ordnung vergleichen Codepunkte. `lower` und `upper` bilden ohne Gebietsschema ab, `trim` entfernt
>    Zeichen mit der Unicode-Eigenschaft `White_Space` an beiden Enden. `substring` zählt ab 0, das Ende ist
>    ausschließend, Werte hinter dem Text werden auf seine Länge begrenzt; ein negativer Beginn und ein Ende vor dem
>    Beginn sind `EVALUATION_ERROR`, ebenso ein leerer Suchtext von `replaceLiteral`, das alle Vorkommen von links
>    ersetzt.
> 9. **Datum:** Eine aktuelle Zeit gibt es nicht (SPEC-186 Nr. 2). Einheiten sind `DAYS`, `WEEKS`, `MONTHS`, `YEARS`,
>    bei `DATETIME` auch `HOURS`, `MINUTES`, `SECONDS`; gerechnet wird in UTC. `dateAdd` mit Monaten oder Jahren endet
>    spätestens am letzten Tag des Zielmonats; ein Ergebnis außerhalb der Jahre 0001 bis 9999 ist `EVALUATION_ERROR`.
>    `dateDiff(a, b, Einheit)` zählt die vollen Einheiten von `a` nach `b`, zur Null gerundet und negativ, wenn `b` vor
>    `a` liegt; ein Monat ist voll, wenn Tag des Monats und Uhrzeit wieder erreicht sind.
> 10. **Fehlende Werte:** Ein nicht gesetztes Attribut, ein Pfad aus Relationen mit `max` 1 ohne Ziel, `min` und `max`
>     einer leeren Sammlung und `result` eines nicht ausgeführten Schritts **fehlen**. Eine leere Sammlung ist ein Wert.
>     - a) Fehlt ein Argument, fehlt das Ergebnis, außer bei `exists`, `isNull` und `coalesce`.
>     - b) Ausgewertet wird jedes Argument, ohne Kurzschluss, auch der nicht gewählte Zweig von `if`; ein Fehler in
>       ihm zählt. Eine Division durch null verhindert man im Teiler, nicht um die Division herum.
>     - c) `exists` ist wahr, wenn der `attr`-Knoten einen Wert bzw. mindestens ein Element liefert; `isNull` ist wahr,
>       wenn das Argument fehlt; `coalesce` liefert das erste nicht fehlende Argument.
>     - d) Ein unbestimmter Wert ist kein fehlender; für ihn gilt SPEC-340 Nr. 7.
>     - e) Ein fehlendes Ergebnis einer Bedingung eines Berechtigungsmodells ist „unbekannt“ (SPEC-385 Nr. 4), das
>       einer Regel wirkt nach SPEC-461.
> 11. **Grenzen:** Ausgewertet wird in der Tiefe zuerst und von links, sodass der erste Fehler feststeht. Eine
>     Auswertung (SPEC-043) ist eine Regel an einem Objekt (`when` und `value`) bzw. ein Schritt eines Prozesses mit
>     seinen Ausdrücken; für Entscheidungen der Policy gilt SPEC-385 Nr. 6. Die Tiefe eines Knotens ist 1 plus die
>     seines tiefsten Arguments, bei `attr` 1 plus die Länge von `path`; eine Tiefe über `MAX_EXPRESSION_DEPTH`
>     (SPEC-006) weist schon die Übergabe ab.
>

### SPEC-004 — UI-Vertrag: Geschlossene Mengen der Regelsprache und der Prozessdefinition

Normative Referenz: Open IAM SPEC-186. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

> Die Mengen sind geschlossen (SPEC-121 Nr. 1): Was hier nicht steht, wird beim Veröffentlichen abgewiesen
> (`RULE_PACKAGE_REJECTED` bzw. `PROCESS_DEFINITION_INVALID`, SPEC-120). Eine Erweiterung ist eine Änderung dieser
> Spezifikation und braucht einen Security-Impact-Record (SPEC-040). Form, Typen und Werte der Ausdrücke führt SPEC-460,
> die Regel SPEC-461, die Felder eines Schritts SPEC-462.
> 1. **Step-Typen** einer Prozessdefinition (SPEC-005): `EVALUATE_RULE` (eine Regel desselben Regelpaket-Stands
>    auswerten), `BRANCH` (nach dem Ergebnis einer Regelauswertung verzweigen), `APPLY_COMMAND` (einen Befehl der Menge
>    nach SPEC-401 ausführen), `EMIT_EVENT` (ein Domain Event über die Outbox erzeugen, SPEC-026), `WAIT_FOR_EVENT`
>    (auf ein Domain Event mit passender Korrelations-ID warten, mit Timeout nach SPEC-005), `WAIT_FOR_TIMER` (eine
> feste
>    Dauer warten) und `INVOKE_ACTIVITY` (eine idempotente Activity aus der registrierten Menge mit stabiler Command-ID
>    aufrufen; eine Activity enthält keine kundenspezifische Entscheidungslogik, `ARCH-NEG-07`, und ändert Daten des
>    Frameworks allein über `ProcessCommands`, SPEC-401 Nr. 3).
> 2. **Ausdrucksfunktionen:** reine, deterministische Funktionen ohne I/O, ohne aktuelle Uhrzeit und ohne Zufall. Jede
>    Funktion unterliegt `maxValueBytes` für den Wert, den sie erzeugt (SPEC-043). Text: `concat`, `lower`, `upper`,
>    `trim`, `substring`, `length`, `contains`, `startsWith`, `endsWith`, `replaceLiteral` (Ersetzen einer Zeichenfolge,
>    kein regulärer Ausdruck). Zahl: `abs`, `min`, `max`, `round`, `floor`, `ceil`. Sammlung: `size`, `isEmpty`,
>    `containsItem`, `distinct`. Datum: `dateAdd`, `dateDiff` auf übergebenen Werten. Typ und Null: `coalesce`,
> `isNull`,
>    `toText`, `toNumber`.
> 3. **Regeloperatoren:** logisch `and`, `or`, `not`; Vergleich `eq`, `ne`, `lt`, `le`, `gt`, `ge`; Zugehörigkeit `in`;
>    arithmetisch `add`, `sub`, `mul`, `div` (eine Division durch null ist ein Auswertungsfehler `EVALUATION_ERROR` ohne
>    Mutation); Bedingung `if`; Attributzugriff `attr` und Existenz `exists`. `attr` liest ein Attribut des
>    ausgewerteten Objekts oder, über einen Pfad aus Relationen des Snapshots (`relationDefinitions`, SPEC-002, SPEC-253
>    Nr. 2), ein Attribut eines verbundenen Objekts; ein Schritt über eine Relation mit `max` größer 1 liefert eine
>    Sammlung (Nr. 2). Der Pfad hat im Ausdruck eine feste Länge: Jeder Relationsschritt zählt als eine Ebene gegen
>    `maxDepth`, jedes gelesene Objekt gegen `maxInputBytes` und jeder gelesene Wert als ein Schritt gegen `maxSteps`
>    (SPEC-043); ein Pfad über eine nicht deklarierte Relation wird beim Veröffentlichen abgewiesen. Der Pfad liest nur;
>    eine Operation auf ein verbundenes Objekt gibt es nicht (Nr. 4), und er verläuft nur über Objekte des Mandanten
>    der Auswertung (SPEC-300 Nr. 4 b)).
> 4. **Operationen eines Regelpakets** (Wirkungen einer Regel, `DecisionTrace.effects`, SPEC-029):
>    `SET_CALCULATED_ATTRIBUTE` (Wert eines berechneten Attributs, zurückgeschrieben als versionierter Command,
> SPEC-004),
>    `REJECT` (eine Validierung mit einem Fehlercode ablehnen), `DECIDE` (eine Entscheidung mit Erklärung liefern) und
>    `REQUEST_ACTION` (eine Folgeaktion benennen, die ein Prozess-Step ausführt; die Regel führt sie nicht aus).
> Schreiben
>    fremder Objekte, Löschen, Netzwerk, Dateien, Reflection und Kundencode sind keine Operationen (SPEC-119 Nr. 4).
> 5. **Pseudonymisierte Attribute:** Ein Attribut mit `pseudonymization` ungleich `NONE` ist in Ausdrücken nur als
>    `exists`, `isNull` und als `eq` bzw. `ne` mit einem Wert desselben Attributs zulässig (SPEC-238 Nr. 1); die
>    Positivlisten der Nr. 2 und Nr. 3 werden dadurch nicht erweitert, sondern für diese Attribute eingeschränkt.
> 6. **Funktionstrennungsregeln:** `segregationRules` eines Regelpakets (SPEC-311 Nr. 1) sind Deklarationen, keine
>    Ausdrücke und keine Operationen: Rollenkennungen und Begründung. Geprüft werden sie beim Veröffentlichen wie jedes
>    Element; eine Wirkung außer der Prüfung der Zuweisungsschranke (SPEC-309 Nr. 3 g)) haben sie nicht.
> 7. **Bedingungen eines Berechtigungsmodells** nutzen die Operatoren und Funktionen der Nr. 2 und Nr. 3 über die
> Quellen
>    nach SPEC-384 Nr. 2 d), ohne Pfade in `attr`; `call.time` ist ein übergebener Wert, keine Funktion.
>

### SPEC-005 — UI-Vertrag: Regeln und Wirkungen

Normative Referenz: Open IAM SPEC-461. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

> Technische Ausführung von [LH-FA-03](lastenheft.md#lh-fa-03--berechnete-attribute-und-dauerhafte-neuberechnung) und
> [LH-FA-12](lastenheft.md#lh-fa-12--zentrale-verwaltung-und-nachvollziehbarkeit-der-geschäftslogik).
>
> ```text
> Rule   { ruleId, typeId, when?, effect }
> effect { kind: SET_CALCULATED_ATTRIBUTE, attributeId, value }
>      | { kind: REJECT, code }
>      | { kind: DECIDE, decision, explanation }
>      | { kind: REQUEST_ACTION, action }
> ```
>
> 1. **Form:** `ruleId` entspricht `[a-z][a-z0-9_]{0,63}` und ist je Paket eindeutig; `resource` ist ein Objekt vom Typ
>    `typeId`; `when` ist ein Ausdruck vom Typ `BOOLEAN` (SPEC-460), ohne Angabe wahr. `code`, `decision` und `action`
>    entsprechen `[A-Za-z][A-Za-z0-9_]{0,63}`, `explanation` hat 1 bis 2000 Zeichen; sie sind Konstanten, keine
>    Ausdrücke. Eine Regel hat genau eine Wirkung.
> 2. **Berechnetes Attribut:** `attributeId` ist ein `@Calculated`-Attribut von `typeId`; die Regel führt kein `when`;
>    der Typ von `value` ist der des Attributs (`INTEGER` auch für `DECIMAL`). Fehlt `value`, ist das Attribut nicht
>    gesetzt.
>    - a) Je `(typeId, attributeId)` führt höchstens eine Regel in allen aktiven Ständen eines Mandanten das Attribut,
>      und der `dependencyGraph` aller aktiven Stände ist zusammen zyklenfrei. Die Aktivierung prüft beides in ihrer
>      Transaktion, je Mandant serialisiert: `RULE_PACKAGE_REJECTED` bzw. `RULE_CYCLE_DETECTED` mit `packageId` und
>      `ruleId`.
>    - b) Der `dependencyGraph` folgt allein aus den `attr`-Knoten und ihren Pfaden.
> 3. **Validierung (`REJECT`):** `typeId` ist kein verwalteter Typ (SPEC-253 Nr. 10 d)).
>    - a) Außer nach d) und e) wird sie bei jedem Anlegen und Ändern eines Objekts des Typs am neuen Stand ausgewertet,
>      gleich wer schreibt, und beim Anlegen oder Entfernen einer nicht verwalteten Relation, deren Quelle das Objekt
> ist,
>      nicht jedoch beim Entfernen durch das Löschen eines Objekts.
>    - b) Sie weist ab, wenn `when` wahr ist **oder fehlt**. Alle Validierungen werden ausgewertet. Weist eine ab, ist
>      das Ergebnis `VALIDATION_RULE_REJECTED` mit `rejections[] { packageId, rulePackageVersion, ruleId, code }`,
>      aufsteigend nach
>      `packageId` und `ruleId`; gespeichert wird nichts. Sie folgen auf die Prüfung der Eindeutigkeit (SPEC-235 Nr. 4).
>    - c) Die Änderung eines weiter entfernten Objekts oder einer Relation, die nicht beim Objekt beginnt, prüft ein
>      Objekt nicht erneut.
>    - d) **Entzug ohne Validierung**
>      ([LH-FA-12](lastenheft.md#lh-fa-12--zentrale-verwaltung-und-nachvollziehbarkeit-der-geschäftslogik)): Beim
>      Entfernen einer nicht verwalteten Relation auf den folgenden Wegen wertet das Framework keine Validierung aus. Es
>      entsteht weder `VALIDATION_RULE_REJECTED` noch `EVALUATION_BASIS_DORMANT` noch ein Fehler der Auswertung, und
>      `evaluations` nennt dafür keine Auswertung einer Validierung. Der Aufrufer setzt dazu `validations = NONE`
>      (SPEC-440 Nr. 6 b)).
>      - (1) Austritt: jeder Übergang nach `DISABLED` mit `LEFT` samt dem Entfernen nach SPEC-424 Nr. 6 a),
>      - (2) Fristende eines Zugriffs (SPEC-424 Nr. 4, SPEC-315 Nr. 5 c)),
>      - (3) Widerruf: `AccessGrantPort.revoke` (SPEC-424 Nr. 4 a)) und die Ausführung einer Anfrage der Art `REVOKE`
> auf
>        einen Zugriff (SPEC-425 Nr. 4),
>      - (4) Entzug aus einer Rezertifizierung, durch Entscheidung und durch `autoRevoke` (SPEC-312 Nr. 3 b) und Nr. 4).
>
>      Ein Übergang nach `DISABLED`, auch mit `SECURITY_HOLD` oder `TEMPORARY_ABSENCE`, schreibt weder ein Objekt noch
>      eine nicht verwaltete Relation außer nach (1); Zuweisungen von Rollen sind verwaltete Relationen. Jedes andere
>      Entfernen, namentlich `deleteRelation`, `removeRelations` und `DELETE_RELATION` bzw. `REPLACE_RELATION` eines
>      Prozesses, bleibt geprüft. Eine Validierung kann danach am Objekt verletzt sein; die nächste geprüfte Änderung
> wird
>      dann abgewiesen.
>    - e) **Zurückschreiben ohne Validierung**
>      ([LH-FA-03](lastenheft.md#lh-fa-03--berechnete-attribute-und-dauerhafte-neuberechnung),
>      [LH-FA-12](lastenheft.md#lh-fa-12--zentrale-verwaltung-und-nachvollziehbarkeit-der-geschäftslogik)): Beim
>      Zurückschreiben berechneter Werte durch die Neuberechnung (SPEC-004), auch eines `UndeterminedValue` (SPEC-340
> Nr.
>      7, SPEC-386 Nr. 9 a)), und beim Schreiben eines bestätigten Werts (SPEC-403 Nr. 4) wertet das Framework keine
>      Validierung aus (`validations = NONE`). Es entsteht weder `VALIDATION_RULE_REJECTED` noch
>      `EVALUATION_BASIS_DORMANT` noch ein Fehler der Auswertung einer Validierung, und `evaluations` nennt keine
>      Auswertung einer Validierung. Eine am Objekt verletzte Validierung hält das Zurückschreiben nicht auf.
>    - f) **Keine berechneten Attribute**
>      ([LH-FA-12](lastenheft.md#lh-fa-12--zentrale-verwaltung-und-nachvollziehbarkeit-der-geschäftslogik)):
>      Kein Knoten im Ausdrucksbaum einer Validierung nennt ein `@Calculated`-Attribut, gleich an welchem Objekt und
> über
>      welchen Pfad er es erreicht. Ein solches Paket wird bei der Übergabe mit `RULE_PACKAGE_REJECTED` mit `ruleId` und
>      Ausdruckspfad abgewiesen; die Prüfung gehört zur Typprüfung des Pakets. Ein zurückgeschriebener Wert trifft damit
>      keine Validierung und sperrt keine spätere Änderung am Objekt.
> 4. **`DECIDE` und `REQUEST_ACTION`:** Sie werden allein auf Anforderung ausgewertet (`evaluate`, SPEC-025, und
>    `EVALUATE_RULE`, SPEC-462). Die Regel **trifft zu**, wenn `when` wahr ist; fehlt es, trifft sie nicht zu. Sie
>    schreibt nichts, und `REQUEST_ACTION` führt nichts aus.
> 5. **Wirkungen im Ergebnis:** `DecisionTrace.matchedRuleIds` (SPEC-029, SPEC-456) nennt die zutreffenden Regeln,
>    `effects` je eine `Effect { packageId, ruleId, kind, attributeId?, code?, decision?, explanation?, action? }`, ohne
>    berechnete Werte.
>

### SPEC-006 — UI-Vertrag: Prozessdefinition: Auslöser, Schritte, Fristen und Activities

Normative Referenz: Open IAM SPEC-462. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

> Technische Ausführung von [LH-FA-04](lastenheft.md#lh-fa-04--ereignisse-und-deklarative-prozesse); ergänzt SPEC-005
> und SPEC-186 Nr. 1.
>
> ```text
> ProcessDefinition { id, trigger, steps[], retryPolicy?, timeoutPolicy? }
> trigger           { eventType, typeId?, relationTypeId?, change? }
> step              { stepId, type, next?, … Felder des Typs }
> retryPolicy       { maxAttempts }
> timeoutPolicy     { stepTimeoutSeconds }
> ```
>
> `id` und `stepId` entsprechen `[a-z][a-z0-9_]{0,63}`; `stepId` ist in der Definition eindeutig.
>
> | `type` | Felder | Wirkung |
> |---|---|---|
> | `EVALUATE_RULE` | `ruleId` | Regel am auslösenden Objekt auswerten (Nr. 3) |
> | `BRANCH` | `on`, `then`, `otherwise`; kein `next` | nach dem Ergebnis eines früheren Schritts verzweigen (Nr. 3) |
> | `APPLY_COMMAND` | `commandType`, `fields` | Befehl nach SPEC-401 ausführen (Nr. 4) |
> | `EMIT_EVENT` | `eventType` | Ereignis eines deklarierten Typs erzeugen (SPEC-465) |
> | `WAIT_FOR_EVENT` | `eventType`, `change?`, `timeoutSeconds` | auf ein Ereignis warten (Nr. 6) |
> | `WAIT_FOR_TIMER` | `durationSeconds` | eine feste Dauer ab Beginn des Schritts warten (Port `Clock`) |
> | `INVOKE_ACTIVITY` | `activityId`, `parameters?` | registrierte Activity ausführen (Nr. 5) |
>
> 1. **Ablauf:** Die Instanz beginnt beim ersten Schritt. Ohne `next` folgt der nächste der Liste, nach dem letzten
>    `END`. `next`, `then` und `otherwise` nennen einen **späteren** Schritt oder `END`, sodass jede Instanz endet.
>    `END` führt nach `COMPLETED`.
> 2. **Auslöser und auslösendes Objekt:** Welches Objekt ein Ereignis auslöst, nennt SPEC-465.
>    - a) `typeId` filtert bei `ObjectChanged.v2` und bei deklarierten Ereignissen nach `payload.typeId`; bei einem
>      Ereignis mit festem Typ des Objekts ist es entbehrlich und sonst gleich. `relationTypeId` steht allein bei
>      `RelationChanged.v2`, `change` allein bei `ObjectChanged.v2` und `RelationChanged.v2`.
>    - b) Liest eine Definition `resource` oder führt sie `EVALUATE_RULE`, steht der Typ des Objekts fest: durch
>      `typeId`, bei `RelationChanged.v2` durch `relationTypeId` (Typ der Quelle) oder durch den festen Typ. Bei einem
>      Ereignis ohne Objekt ist beides `PROCESS_DEFINITION_INVALID`.
>    - c) Besteht das Objekt bei einem Schritt nicht, der es liest, scheitert der Schritt mit `EVALUATION_ERROR`.
>      Gelesen wird der Stand beim Schritt, nicht der beim Ereignis.
> 3. **Entscheiden und Verzweigen:** `EVALUATE_RULE` nennt eine Regel `DECIDE` oder `REQUEST_ACTION` desselben Stands
>    (SPEC-005 Nr. 2) mit dem Typ des auslösenden Objekts. Die Instanz hält allein, ob sie zutrifft, und die
>    `decisionId`; Werte hält sie nicht. `BRANCH.on` und `{ "op": "result" }` nennen einen früher in der Liste stehenden
>    `EVALUATE_RULE`; `result` ist `BOOLEAN`. `BRANCH` geht nach `then`, wenn er zutraf, sonst, auch wenn er nicht
>    ausgeführt wurde, nach `otherwise`.
> 4. **Befehle:** `fields` führt genau die Felder des Befehls nach SPEC-401. `typeId` und `relationTypeId` sind Literale
>    vom Typ `TEXT`; `properties` ist ein Objekt von `attributeId` zu Ausdruck; jedes andere Feld ist ein Ausdruck:
>    `identityId`, `roleId`, `objectId`, `sourceId`, `targetId` und `previousTargetId` vom Typ `UUID`, `validFrom` und
>    `validTo` `DATETIME`, `justification` `TEXT`. Fehlt der Wert eines genannten Felds oder Attributs, scheitert der
>    Schritt mit `EVALUATION_ERROR` ohne Wirkung; ein nicht gewolltes Feld wird weggelassen. Die `decisionId` der
>    Herkunft ist die des zuletzt ausgeführten `EVALUATE_RULE`, ohne einen die `commandId` (SPEC-309).
> 5. **Activities:** `ProcessActivity` ist ein Vertrag in `blf-api`; die Komposition registriert jede vor
>    `initialize`:
>
>    ```text
>    ProcessActivity { activityId, parameters[] { name, type, required },
>                      execute(context: ActivityContext, parameters: Map<name, TypedValue>, commands: ProcessCommands) }
>    ActivityContext { tenantId, instanceId, stepId, commandId, correlationId }
>    ```
>
>    - a) `activityId` und `name` entsprechen `[a-z][a-zA-Z0-9_]{0,63}`; eine doppelte `activityId` und eine ungültige
>      Deklaration sind `ACTIVITY_CONFIGURATION_INVALID`.
>    - b) `parameters` des Schritts ist ein Objekt von Name zu Ausdruck: nur deklarierte Namen, jeder verlangte, mit
>      passendem Typ (SPEC-460), sonst `PROCESS_DEFINITION_INVALID`. Fehlt der Wert eines genannten Parameters,
>      scheitert der Schritt mit `EVALUATION_ERROR`, ohne die Activity zu rufen.
>    - c) `commandId` folgt allein aus `instanceId` und `stepId` und ist bei jeder Wiederholung gleich. Eine
>      Wiederholung wertet die Parameter neu aus; gespeichert werden sie nicht.
>    - d) Die Rückkehr ist der Erfolg, eine Ausnahme und das Überschreiten der Frist des Schritts ein gescheiterter
>      Versuch; ausgenommen ist `CommandRejected`: auch nach einer Rückkehr gilt der Versuch als gescheitert (SPEC-401
>      Nr. 3 e) (1)). Ein Ergebnis liefert eine Activity nicht; `commands` gilt nach SPEC-401 Nr. 3.
> 6. **Warten auf ein Ereignis:** Passend ist ein Ereignis des Typs (und `change`) mit der `correlationId` der Instanz;
>    die ist die des auslösenden Ereignisses, und die Ereignisse der Instanz tragen sie weiter. Es zählt allein, wenn
>    sein `occurredAt` nicht vor `triggerOccurredAt` liegt (SPEC-124); das auslösende Ereignis zählt nicht.
>    - a) Die Verarbeitung merkt jedes zählende Ereignis an jeder laufenden Instanz vor, deren Definition am oder nach
>      dem aktuellen Schritt auf den Typ wartet, auch bevor sie den Schritt erreicht, je `eventId` einmal, mit seinen
>      `causes`.
>    - b) Der Schritt verbraucht das früheste vorgemerkte (`occurredAt`, bei Gleichstand `eventId`); jedes erfüllt
>      höchstens einen Schritt. Ist `timeoutSeconds` seit Beginn des Schritts abgelaufen, ohne dass eines vorgemerkt
>      ist, geht die Instanz nach `FAILED`.
>    - c) **Vor der Instanz:** Verarbeitet das Framework ein Ereignis für die Prozesse (Rolle `process`, SPEC-429 Nr. 5
>      d), bzw. `EVENT_PROCESSING`, SPEC-492), hält es dieses zusätzlich fest, je `eventId` einmal und gleich, ob eine
>      Definition oder Instanz darauf wartet; eine erneute Verarbeitung ändert den Eintrag nicht:
>
>      ```text
>      ExpectedEvent { tenantId, correlationId, eventId, type, change?, occurredAt, causes, expiresAt }
>      ```
>
>      `occurredAt` ist wie `triggerOccurredAt` der Wert der Zeile der Outbox, nie eine Angabe der Nachricht.
>      `expiresAt` ist der Zeitpunkt der Verarbeitung plus `EVENT_CAUSES_RETENTION` (SPEC-418). Die Anlage einer
>      Instanz merkt in ihrer Transaktion aus den nicht abgelaufenen Einträgen ihrer `correlationId` jedes zählende vor,
>      auf dessen Typ (und `change`) ihre Definition wartet. Liegt die Verarbeitung des auslösenden Ereignisses später
>      als `expiresAt`, ist die Vormerkung nicht zugesagt. Weichen die Uhren der Instanzen ab, ist die richtige
>      Einordnung eines Ereignisses nahe dem auslösenden nicht zugesagt. Ein Eintrag trifft allein eine Instanz
> desselben
>      Mandanten.
>    - d) **Sperren:** Die Verarbeitung nach c) und die Anlage einer Instanz sperren in ihrer Transaktion die
>      `correlationId` des Mandanten (SPEC-446 Nr. 3 d) auf `blf_process_correlation`, auch ohne Datensatz), sodass die
>      Anlage den Eintrag liest oder die Verarbeitung die Instanz vorfindet. Der Platz der Sperre steht in der
>      Reihenfolge nach SPEC-386 Nr. 6: nach den Objektzeilen und vor jeder Prozessinstanz. Eine Transaktion eines
>      Schritts, die eine Instanz anlegt, sperrt die `correlationId`, bevor sie ihre eigene Instanz sperrt.
>    - e) **Entfernen:** Ein Worker (`blf-process`, `adapter.driving`) entfernt abgelaufene Einträge über
>      `PROCESS_CLEANUP` (SPEC-486), nach der Initialisierung und im Abstand `EVENT_CAUSES_CLEANUP_INTERVAL` (SPEC-419),
>      je Mandant in Gruppen von höchstens `EVENT_CAUSES_CLEANUP_BATCH_SIZE` (SPEC-420) je Transaktion, idempotent, auch
>      in gesperrten und zur Löschung vorgemerkten Mandanten (Ausnahme zu SPEC-301 Nr. 6 a)).
>    - f) Ein Eintrag trägt keinen Inhalt über die Felder hinaus. Das gilt mit und ohne Messaging- und
>      Prozess-Adapter. Nachweis: SEC-91 und SEC-92 (SPEC-057).
> 7. **Fristen:** `timeoutSeconds` und `durationSeconds` liegen zwischen 1 und 315360000, `maxAttempts` zwischen 1 und
>    100, `stepTimeoutSeconds` zwischen 1 und 86400; in der Paketdatei stehen sie als Text (SPEC-463 Nr. 2).
>    `retryPolicy` und `timeoutPolicy` gelten je Schritt für `EVALUATE_RULE`, `APPLY_COMMAND`, `EMIT_EVENT` und
>    `INVOKE_ACTIVITY`, mit dem Backoff nach SPEC-166; ohne sie gilt SPEC-214.
> 8. **Prüfung:** Ein fehlendes oder unbekanntes Feld, ein Ziel eines Sprungs, das nicht später steht, eine Frist
>    außerhalb der Grenzen und jeder Verstoß gegen Nr. 2 bis Nr. 5 sind `PROCESS_DEFINITION_INVALID` mit Fehlerpfad
>    (SPEC-005 Nr. 2).
>

### SPEC-007 — UI-Vertrag: Prozessdefinition

Normative Referenz: Open IAM SPEC-005. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

processAborts verweist auf definitionId; keine direkte Laufzeitmutation.

### SPEC-008 — UI-Vertrag: Befehle eines Prozesses

Normative Referenz: Open IAM SPEC-401. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

Befehlsregister ausschließlich aus dem normativen Befehlsvertrag; Felder und Typen exakt übernehmen.

### SPEC-009 — UI-Vertrag: Domain Events: Umschlag und Inhalt

Normative Referenz: Open IAM SPEC-465. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

Ereigniskatalog unterscheidet feste und deklarierte Ereignisse und deren Objektkontext.

### SPEC-010 — UI-Vertrag: Funktionstrennung und Ausnahmen

Normative Referenz: Open IAM SPEC-311. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

SegregationRule { sodRuleId, roleIds, rationale }; mindestens zwei verschiedene Rollen, rationale 1 bis 2000 Zeichen.

### SPEC-011 — UI-Vertrag: Berechtigungsmodell: Struktur, Prüffälle und Aktivierung

Normative Referenz: Open IAM SPEC-384. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

PolicyModel { rules[], protectedAttributes[], testCases[] }; ALLOWANCE/PROHIBITION, TENANT oder typisierte Ressource;
TestState und TestRequest nach Quelle.

### SPEC-012 — UI-Vertrag: Snapshot-Ableitung, Version und Vergleich

Normative Referenz: Open IAM SPEC-255. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

GET /v1/types und GET /v1/types/{typeId}; schema.read; keine Typmutation.

### SPEC-013 — UI-Vertrag: Pseudonymisierung: Eigenschaft, Wirkungsbereich und Reihenfolge

Normative Referenz: Open IAM SPEC-235. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

Pseudonymisierungsreihenfolge nicht lokal nachbilden; Snapshot-Metadaten und SPEC-186 Nr. 5 beachten.

### SPEC-014 — UI-Vertrag: Beispiel eines Regelpakets

Normative Referenz: Open IAM SPEC-464. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

> Ein Paket mit berechnetem Attribut, Validierung, Entscheidung und Prozess; die Attribute `x_…` sind Erweiterungen des
> Typs `identity` (SPEC-253 Nr. 8). Datei `onboarding.json`:
>
> ```json
> {
>   "formatVersion": "1",
>   "packageId": "onboarding",
>   "version": "1.0.0",
>   "schemaRefs": ["identity"],
>   "rules": [
>     {
>       "ruleId": "display_name", "typeId": "identity",
>       "effect": {
>         "kind": "SET_CALCULATED_ATTRIBUTE", "attributeId": "x_display_name",
>         "value": {"op": "concat", "args": [
>           {"op": "attr", "source": "resource", "name": "x_given_name"},
>           {"op": "literal", "type": "TEXT", "value": " "},
>           {"op": "attr", "source": "resource", "name": "x_family_name"}
>         ]}
>       }
>     },
>     {
>       "ruleId": "family_name_blank", "typeId": "identity",
>       "when": {"op": "eq", "args": [
>         {"op": "trim", "args": [{"op": "coalesce", "args": [
>           {"op": "attr", "source": "resource", "name": "x_family_name"},
>           {"op": "literal", "type": "TEXT", "value": ""}
>         ]}]},
>         {"op": "literal", "type": "TEXT", "value": ""}
>       ]},
>       "effect": {"kind": "REJECT", "code": "FAMILY_NAME_BLANK"}
>     },
>     {
>       "ruleId": "joins_finance", "typeId": "identity",
>       "when": {"op": "eq", "args": [
>         {"op": "attr", "source": "resource", "name": "x_department"},
>         {"op": "literal", "type": "TEXT", "value": "finance"}
>       ]},
>       "effect": {"kind": "DECIDE", "decision": "FINANCE", "explanation": "Abteilung ist finance"}
>     }
>   ],
>   "processes": [
>     {
>       "id": "finance_onboarding",
>       "trigger": {"eventType": "ObjectChanged.v2", "typeId": "identity", "change": "CREATED"},
>       "steps": [
>         {"stepId": "check", "type": "EVALUATE_RULE", "ruleId": "joins_finance"},
>         {"stepId": "route", "type": "BRANCH", "on": "check", "then": "assign", "otherwise": "END"},
>         {"stepId": "assign", "type": "APPLY_COMMAND", "commandType": "ASSIGN_ROLE", "fields": {
>           "identityId": {"op": "attr", "source": "resource", "name": "$id"},
>           "roleId": {"op": "literal", "type": "UUID", "value": "6f1c2a9e-3b57-4d0a-9c1e-8a4f2b7d5e10"}
>         }}
>       ]
>     }
>   ]
> }
> ```
>
> Digest und unterschriebene Bytes des Erstellers (Installation `iam-prod`, Mandant `acme`):
>
> ```bash
> digest="sha256:$(jq -cjS . onboarding.json | sha256sum | cut -d' ' -f1)"
> jq -cjn --arg d "$digest" '["rule-package","AUTHOR","iam-prod","TENANT","acme",
>   "onboarding","1.0.0",$d,"2026-1","2026-11-28T10:00:00.000Z"]' > author.tuple
> openssl pkeyutl -sign -rawin -inkey author-ed25519.pem -in author.tuple | base64 -w0   # ED25519
> openssl dgst -sha256 -sign author-p256.pem author.tuple | base64 -w0                   # ECDSA_P256
> ```
>
> `digest` ist `sha256:5b1b911e6c3abffc0ff223dcf5dd37634e86c04f75924121188101f07c48f4b3`; `author.tuple` hat 183 Byte
> und den SHA-256 `a3cf92a2532cbde9bdb4687e30584163574732d224bc38bde15a2f0de173cfa8`. Der Freigebende unterschreibt
> dasselbe Array mit `APPROVER` und seinem `signedAt`.
>

### SPEC-015 — UI-Vertrag: Regelpaket-Freigabenachweis

Normative Referenz: Open IAM SPEC-041. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

>
> ```text
> PackageApproval {
>   installationId, scope { kind: TENANT | INSTALLATION, tenantId? }, packageId, version, digest,
>   approvalPolicyVersion,
>   author   { keyId, signedAt, signature },
>   approver { keyId, signedAt, signature }
> }
> ```
>
> Technische Ausführung von
> [LH-FA-14](lastenheft.md#lh-fa-14--integrität-und-freigabe-deklarativer-regelpakete). `installationId` nennt die
> Installation durch die vom Betreiber festgelegte Kennung (`INSTALLATION_ID`, SPEC-354), `scope` bei einem Paket eines
> Mandanten diesen Mandanten (`kind = TENANT`), sonst, dass es ein Paket der Installation ist (`kind = INSTALLATION`).
> Ein Nachweis trägt keine Angabe eines Principals, und eine Angabe zu Ersteller oder Freigebendem an anderer Stelle des
> Pakets wird nicht ausgewertet.
>
> - a) **Unterschrifteninhalt:** `author.signature` und `approver.signature` decken je das kanonische Tupel
>   `(role, installationId, scope.kind, scope.tenantId, packageId, version, digest, approvalPolicyVersion, signedAt)`
> mit
>   `role = AUTHOR` bzw. `APPROVER`; bei `kind = INSTALLATION` entfällt `scope.tenantId`. Die unterschriebenen Bytes und
>   die Verfahren führt SPEC-463 Nr. 6. Eine Unterschrift gilt so nur
>   für ihre Rolle, nur in der genannten Installation und bei einem Mandantenpaket nur im genannten Mandanten, auch wenn
>   derselbe Schlüssel anderswo zugelassen ist. Zwei Installationen mit derselben Kennung unterscheidet das Framework
>   nicht.
> - b) **Privilegierte Änderung:** Jede Änderung eines Regelpakets, auch seiner Prozessdefinitionen, eines
>   Berechtigungsmodells und der `segregationRules`, ist eine privilegierte Regeländerung; jede Version braucht beide
>   Unterschriften.
> - c) **Ersteller und Freigebender** sind die Principals, die die Allowlist des `scope` dem `keyId` der jeweiligen
>   Unterschrift zuordnet (SPEC-185). Beide Schlüssel tragen einen Principal, ihre öffentlichen Schlüssel sind
>   verschieden, und beide Principals sind verschieden. Bei `kind = TENANT` sind sie außerdem, soweit ihnen Identitäten
>   zugeordnet sind (SPEC-346), verschiedene Identitäten und nicht dieselbe Person (SPEC-348 Nr. 5). Verglichen werden
>   alle Stände, die die Entgegennahme je Rolle und `keyId` festgehalten hat (g)), und der Stand der Aktivierung. Die
>   Installation kennt keine Identitäten; dort gilt allein die Verschiedenheit der Principals und Schlüssel.
> - d) **Prüfung:** Bei der Entgegennahme, vor der Aktivierung und beim Laden prüft das Framework den `digest`, dass
>   `installationId` die eigene `INSTALLATION_ID` ist und `scope` der Mandant bzw. die Installation, in der übergeben,
>   aktiviert oder geladen wird, und die Unterschriften; vor der Aktivierung außerdem beide Unterschriften gegen die
>   übernommene Allowlist dieses `scope` (SPEC-185, SPEC-336 Nr. 4) und die Bedingungen nach c).
> - e) **Fehlercodes:** Eine andere `installationId` oder ein anderer `scope` ist `RULE_PACKAGE_SCOPE_MISMATCH`. Ein
>   falscher `digest`, eine ungültige Unterschrift und ein Schlüssel, der nicht zur Allowlist gehört, abgelaufen oder
>   widerrufen ist, sind `RULE_PACKAGE_INTEGRITY_FAILED` (SPEC-044), ebenso `activate` mit `packageId` und `version`, zu
>   denen kein Stand entgegengenommen ist. Bei der Aktivierung ist ein Schlüssel abgelaufen,
>   wenn der Zeitpunkt der Aktivierung (Port `Clock`) nicht in `validFrom` bis `validUntil` liegt, auch wenn das
>   `signedAt` der Unterschrift darin liegt (SPEC-185). Ein Schlüssel ist bei der Aktivierung widerrufen, wenn sein
>   `revokedAt` nicht nach dem Zeitpunkt der Aktivierung liegt, auch bei Gleichheit. Eine fehlende
>   Unterschrift, ein Schlüssel ohne Principal, derselbe Schlüssel oder derselbe Principal für beide Rollen und
>   dieselbe Person sind `RULE_PACKAGE_NOT_APPROVED` (SPEC-045). Ein früherer Stand (f)) ist
>   `RULE_PACKAGE_SUPERSEDED`. Jede Abweisung lässt den aktiven Stand unverändert und wird als Ereignis mit
>   `REJECTED` erfasst (h)).
> - f) **Aktivierung und Reihenfolge:** Aktiviert wird nur ein Stand, dessen `sequence` größer ist als die jedes je
>   aktivierten Stands desselben `packageId`, beim Berechtigungsmodell als die jedes je aktivierten Stands des Modells
>   des Mandanten bzw. der Installation, gleich welches `packageId`
>   ([LH-FA-50](lastenheft.md#lh-fa-50--berechtigungsmodell) e)). Sonst ist das Ergebnis `RULE_PACKAGE_SUPERSEDED`, auch
>   mit neu geleisteten Unterschriften; eine neue Unterschrift ändert den Stand und seine `sequence` nicht. Die
>   Aktivierung des schon aktiven Stands hat keine Wirkung.
>   - (1) Wer zu einem früheren Inhalt zurückkehrt, übergibt ihn unter einer neuen `version` mit neuen Unterschriften;
>     das ist ein neuer Stand mit eigener `sequence`, und die früheren Unterschriften decken die neue `version` nicht.
>   - (2) Der Katalog führt den aktiven Stand und die höchste je aktivierte `sequence` und setzt beide in der
> Transaktion
>     der Aktivierung per Compare-and-Set; dieselbe Transaktion setzt den bisher aktiven Stand auf `RETIRED`. Ein
> aktiver
>     Stand endet allein so, beim Berechtigungsmodell auch durch einen späteren Stand mit anderem `packageId`. Ein
>      Replikat übernimmt für neue Auswertungen nur den im Katalog aktiven Stand; für laufende Instanzen gilt SPEC-119
>      Nr. 2.
>   - (3) Restore: Entgegennahmen, Zähler und aktivierter Stand werden mit der Datenhaltung gesichert. Nach einem
> Restore
>     ist der damals aktive Stand wieder aktiv; ein Stand, dessen Entgegennahme der Restore verloren hat, gilt bei
>     erneuter Übergabe als neu, und ein Stand, dessen Ablösung der Restore verloren hat, ist wieder aktivierbar,
> solange
>     kein später entgegengenommener aktiviert ist.
> - g) **Entgegennahme:** Der Driving Port `RuleCatalogPort` (`blf-api`, Umsetzung `blf-catalog`) führt
>   `submit(context, package, approval)` (SPEC-463 Nr. 7) und `activate(context, packageId, version, digest)`.
>   - (1) Ein Stand ist `(scope, packageId, version, digest)`. Das Framework nimmt ihn erstmals nur mit einer gültigen
>     Unterschrift des Erstellers entgegen (zugelassener Schlüssel mit Principal, d)); sonst wird die Übergabe
>     abgewiesen, nichts gespeichert und keine `sequence` vergeben. Dabei vergibt es in derselben Transaktion
>     `sequence`, je Mandant bzw. Installation fortlaufend ab 1. Erneutes Übergeben ändert `sequence` nicht; eine Angabe
>     im Paket zur Reihenfolge zählt nicht.
>   - (2) Es führt `PackageReceipt { scope, packageId, version, digest, sequence, receivedAt, signatures[] { role,
> keyId,
>     approvalPolicyVersion, signedAt, signature, actor, receivedAt } }`; jede noch nicht geführte Unterschrift, auch
> eine
>     spätere derselben Rolle mit anderem Schlüssel, kommt mit dem `ActorRecord` (SPEC-348 Nr. 4) ihres Principals zu
>     diesem Zeitpunkt hinzu, keine wird ersetzt. `activate` verwendet je Rolle die zuletzt entgegengenommene
>     Unterschrift.
>   - (3) Wurde ein Stand derselben `(packageId, version)` je aktiviert, wird ein anderer `digest` dazu mit
>     `RULE_PACKAGE_INTEGRITY_FAILED` abgewiesen (SPEC-027).
>   - (4) **Berechtigung:** `submit` verlangt `rulepackage.submit`, `activate` `rulepackage.activate` aus der Policy des
>     Mandanten (Deny-by-default, SPEC-126), geprüft vor den Inhalten. Für das Berechtigungsmodell gilt stattdessen
>     SPEC-384 Nr. 6; Pakete der Installation sind allein ihr Modell und werden im Verwaltungskontext (SPEC-301 Nr. 3)
>     übergeben. Bei einem Modell gelten zusätzlich Inhaltsprüfung und Prüffälle (SPEC-384 Nr. 3 bis Nr. 5).
>   - (5) Entgegennahmen und Zähler stehen im Grundschema von `blf-catalog` (`blf_rule_package_receipt` je Mandant,
>     `blf_installation_package_receipt` der Installation, SPEC-446 Nr. 5).
> - h) **Audit:** `submit` und `activate` erzeugen `RULE_PACKAGE_CHANGE` (SPEC-123, bei der Installation SPEC-352) mit
>   `objectRef { kind = RULE_PACKAGE, id = packageId, version = sequence }` (ohne `version`, wenn keine vergeben ist)
> und
>   `ruleApproval { transition: RECEIVED | ACTIVATED, version, digest, author?, approver? }`, wobei `author` und
>   `approver` je `{ issuer, principalId, keyId }` nennen; eine Abweisung trägt `outcome = REJECTED` und `reasonCode`.
> - i) **Audit beim Laden:** Scheitert die Prüfung eines gespeicherten Stands beim Laden (d)), gleich ob für eine
>   Auswertung, eine Validierung, eine Mutation, die Neuberechnung, einen Prozessschritt, `analyzeDependencies` oder
> eine
>   Entscheidung der Policy, entsteht je abgewiesenem Vorgang `RULE_PACKAGE_CHANGE` mit `outcome = REJECTED`,
>   `reasonCode`, `ruleApproval { transition: LOADED, version, digest }` ohne `author` und `approver`,
>   `actor { issuer = "system", principalId = "catalog" }` und der Korrelationskennung des Vorgangs, beim Modell der
>   Installation in deren Kette (SPEC-352). Das Ereignis entsteht auf dem Weg nach SPEC-442; das gilt auch für lesende
>   Aufrufe (Nr. 4 dort). Beim Berechtigungsmodell trägt die Entscheidung der ausgelieferten Policy dafür
>   `rejectedStand` (SPEC-382 Nr. 1).
>

### SPEC-016 — UI-Vertrag: Berechtigungsabfragen

Normative Referenz: Open IAM SPEC-387. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

checkModel und simulate nutzen packageRef; kein erfundener Upload-Validierungsendpunkt.

### SPEC-017 — UI-Vertrag: Aktionen

Normative Referenz: Open IAM SPEC-383. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

Aktionen nur aus dem normativen Aktionsregister; Ressourcenkompatibilität prüfen.

### SPEC-018 — UI-Vertrag: Regeln und Abfragen auf pseudonymisierten Attributen

Normative Referenz: Open IAM SPEC-238. Die folgenden Auszüge sind Quelltext, keine lokalen SPEC-IDs.

Pseudonymisierte Werte nicht als Klartext anfordern oder lokal auswerten.

### SPEC-019 — Arbeitsmodell und Validierung

Ein AST ist einzige Quelle für gültige Paketdaten. JSON-Textentwurf und Layout sind getrennt. Parser prüft doppelte
Schlüssel vor Objektbildung; unbekannte Felder werden nicht still entfernt. Zahlen bleiben Text, BOOLEAN bleibt JSON-
Boolean. Keine JavaScript-Number-Konvertierung für INTEGER oder DECIMAL. Arrays behalten Reihenfolge. Diagnosen tragen
origin LOCAL oder CORE, code, path und optional ruleId/stepId. Fehlender Katalog ergibt UNVERIFIED, niemals VALID.

### SPEC-020 — Katalog und Integration

Kataloge sind an Installation, Scope und Quellstand gebunden. Importierte Kataloge sind als nicht autoritativ markiert.
GET /v1/types und GET /v1/types/{typeId} sind in Open IAM SPEC-019 spezifiziert. RuleCatalogPort (SPEC-041) bietet
submit(context, package, approval) und activate(context, packageId, version, digest). PolicyQueryPort (SPEC-387)
bietet checkModel und simulate mit packageRef. Ein HTTP-Transport für diese Ports ist nicht nachgewiesen; ein
separater serverseitiger Bridge-Vertrag ist Freigabeblocker, keine bestehende REST-API. Keine direkte DB-Anbindung.

### SPEC-021 — Freigabe und Signaturen

RFC 8785, SHA-256 über die ganze kanonische Datei. Externe Signaturartefakte bleiben getrennt. Keine privaten Schlüssel
im Browser. Änderung des Inhalts invalidiert die Zuordnung zum Nachweis. Erst gültige Autorunterschrift erlaubt
Entgegennahme; Aktivierung benötigt beide gültigen Unterschriften und Kernberechtigungen. Keine lokale Statusmutation.

## 3. Defaults und Konstanten

<!--
Regeln dieser Sektion: Die ADR, die einen Wert festlegt, deklariert das
aufwärts in ihrem `Schärft:`-Feld — kein ADR-Rückzeiger hier
(Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)).
Die `SPEC-<NNN>` ist das, was ihr `Schärft:`-Feld **benennt**; ohne sie kann
eine ADR nur den ganzen Abschnitt nennen. Der Link zeigt weiter auf die
Sektion — Kennungen in Tabellenzellen haben keinen eigenen Anker, und kein
Sensor bemerkt, wenn eine umbenannt wird.
-->

| ID       | Wert                                          | Herkunft                          |
| -------- | --------------------------------------------- | --------------------------------- |
| SPEC-022 | MAX_EXPRESSION_DEPTH = 32                     | Open IAM SPEC-006                 |
| SPEC-023 | Importlimit 8 MiB                             | Lokaler Vorschlag, kein Kernlimit |
| SPEC-024 | maxAttempts 1–100; stepTimeoutSeconds 1–86400 | SPEC-462                          |
| SPEC-025 | durationSeconds/timeoutSeconds 1–315360000    | SPEC-462                          |

## 4. Fehler-Codes und Logging-Felder

<!--
Regeln dieser Sektion: Der Fehler-Code ist ein Laufzeit-Symbol, die
`SPEC-<NNN>` benennt die *Festlegung* darüber — beide stehen nebeneinander,
sonst hätte eine ADR, die die Fehlerbehandlung schärft, kein Ziel
(Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer).
-->

SPEC-026: RULE_PACKAGE_REJECTED, PROCESS_DEFINITION_INVALID, RULE_CYCLE_DETECTED, RULE_PACKAGE_INTEGRITY_FAILED,
RULE_SNAPSHOT_UNAVAILABLE, RULE_PACKAGE_SCOPE_MISMATCH und POLICY_RELATION_TARGET_MISSING unverändert anzeigen.
Unbekannte Codes erhalten. Keine Paketwerte oder Tokens loggen.

## 5. Metriken und Tracing-Felder

<!--
Regeln dieser Sektion: verbindliche OTel-Felder pro Span
(Baseline-Regelwerk `modul-15-observability.md`).
-->

SPEC-027: Optional ausschließlich Dauer, Anzahl Diagnosen und technische Fehlerklasse; keine Inhalte, keine IDs als
Metriklabels.

## 6. Externe Verträge

| Lokaler Bezug | System            | Version  | Vertrag                                      |
| ------------- | ----------------- | -------- | -------------------------------------------- |
| SPEC-020      | Open IAM          | spec.zip | Typkatalog, RuleCatalogPort, PolicyQueryPort |
| SPEC-021      | Open IAM          | spec.zip | Paketintegrität und Freigabenachweis         |
| SPEC-028      | Open IAM / Bridge | Offen    | Connected-Transport und autorisierte Sitzung |

Normative Quellen: [Open IAM spec](https://github.com/ida-open/open-iam/tree/main/spec).

**[specification.md](https://github.com/ida-open/open-iam/blob/main/spec/specification.md):**

- [SPEC-027][spec-027] — Regelpaket
- [SPEC-041][spec-041] — Regelpaket-Freigabenachweis
- [SPEC-463][spec-463] — Paketdatei, Digest und Unterschriften
- [SPEC-464][spec-464] — Beispiel eines Regelpakets
- [SPEC-460][spec-460] — Ausdrücke: Form, Werte und Typen
- [SPEC-186][spec-186] — Geschlossene Mengen der Regelsprache und der Prozessdefinition
- [SPEC-461][spec-461] — Regeln und Wirkungen
- [SPEC-005][spec-005] — Prozessdefinition
- [SPEC-462][spec-462] — Prozessdefinition: Auslöser, Schritte, Fristen und Activities
- [SPEC-401][spec-401] — Befehle eines Prozesses
- [SPEC-465][spec-465] — Domain Events: Umschlag und Inhalt
- [SPEC-311][spec-311] — Funktionstrennung und Ausnahmen
- [SPEC-383][spec-383] — Aktionen
- [SPEC-384][spec-384] — Berechtigungsmodell: Struktur, Prüffälle und Aktivierung
- [SPEC-387][spec-387] — Berechtigungsabfragen
- [SPEC-253][spec-253] — Typdeklaration und Registrierung
- [SPEC-255][spec-255] — Snapshot-Ableitung, Version und Vergleich
- [SPEC-235][spec-235] — Pseudonymisierung: Eigenschaft, Wirkungsbereich und Reihenfolge
- [SPEC-238][spec-238] — Regeln und Abfragen auf pseudonymisierten Attributen

[spec-027]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-027--regelpaket
[spec-041]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-041--regelpaket-freigabenachweis
[spec-463]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-463--paketdatei-digest-und-unterschriften
[spec-464]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-464--beispiel-eines-regelpakets
[spec-460]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-460--ausdrücke-form-werte-und-typen
[spec-186]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md
[spec-461]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-461--regeln-und-wirkungen
[spec-005]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-005--prozessdefinition
[spec-462]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md
[spec-401]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-401--befehle-eines-prozesses
[spec-465]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-465--domain-events-umschlag-und-inhalt
[spec-311]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-311--funktionstrennung-und-ausnahmen
[spec-383]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-383--aktionen
[spec-384]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md
[spec-387]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-387--berechtigungsabfragen
[spec-253]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-253--typdeklaration-und-registrierung
[spec-255]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md#spec-255--snapshot-ableitung-version-und-vergleich
[spec-235]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md
[spec-238]:
  https://github.com/ida-open/open-iam/blob/main/spec/specification.md

**[lastenheft.md](https://github.com/ida-open/open-iam/blob/main/spec/lastenheft.md):**

- [LH-FA-03][lh-fa-03] — Berechnete Attribute und dauerhafte Neuberechnung
- [LH-FA-04][lh-fa-04] — Ereignisse und deklarative Prozesse
- [LH-FA-12][lh-fa-12] — Zentrale Verwaltung und Nachvollziehbarkeit der Geschäftslogik
- [LH-FA-14][lh-fa-14] — Integrität und Freigabe deklarativer Regelpakete
- [LH-QA-01][lh-qa-01] — Sicherheit: ausschließlich deklarative Kundenlogik
- [LH-QA-14][lh-qa-14] — Ressourcengrenzen und sichere Fehler

[lh-fa-03]:
  https://github.com/ida-open/open-iam/blob/main/spec/lastenheft.md
[lh-fa-04]:
  https://github.com/ida-open/open-iam/blob/main/spec/lastenheft.md#lh-fa-04--ereignisse-und-deklarative-prozesse
[lh-fa-12]:
  https://github.com/ida-open/open-iam/blob/main/spec/lastenheft.md
[lh-fa-14]:
  https://github.com/ida-open/open-iam/blob/main/spec/lastenheft.md
[lh-qa-01]:
  https://github.com/ida-open/open-iam/blob/main/spec/lastenheft.md
[lh-qa-14]:
  https://github.com/ida-open/open-iam/blob/main/spec/lastenheft.md#lh-qa-14--ressourcengrenzen-und-sichere-fehler

Lange Abschnittsadressen verweisen auf die Quelldatei; die ID bezeichnet den Abschnitt.
Die Links auf main sind veränderlich. Vor Freigabe ist eine unveränderliche Commit-Referenz festzulegen.
SPEC-028: Siehe SPEC-020. Browser nutzt HTTPS und autorisierte Sitzung; Bridge darf keine Policy umgehen.
Offline-Export bleibt verfügbar. Authentifizierung und Transport der nicht als REST nachgewiesenen Ports sind offen.

Die Darstellung und Bedienung der UI-Verträge konkretisiert das [UI-Design](ui-design.md).

## 7. Festlegungen der Harness-Werkzeuge

<!--
Regeln dieser Sektion: was ein Gate, ein Prüfer, ein Hook prüft und wie er an
seinen Randformen entscheidet. Setzt das Werkzeug genau eine Anforderung durch,
steht die Festlegung als deren Verfeinerung in §1, nicht hier. Eine Randform, die nach `Accepted` der Gate-ADR
auftaucht, wird dort fortgeschrieben, wo die Festlegung des Werkzeugs steht; womit das Werkzeug selbst gedeckt ist,
steht nicht hier, sondern bei ihm (Baseline-Regelwerk
`grundlagen-referenz-richtung.md` §Spec-Straten).
-->

SPEC-029: Unit-Tests für Parser, Typregeln und Pfade; SPEC-464 als Originalfixture mit passendem Typkatalog;
Digest-Golden-Tests gegen Kern.

SPEC-030: Playwright für Import, Bearbeitung, Export, Fehlerfokus, Kontextwechsel und Tastatur. Reale Kernintegration
für submit, activate, Policy-Prüffälle und Fehlercodes. Keine erfundenen Make-Targets.

## 8. Historie

<!--
Regeln dieser Sektion: **kein ADR- und kein Slice-Verweis.** Die Decken-Regel
gilt für alle drei Spec-Straten, auch hier — welche ADR eine Festlegung
schärft, deklariert die ADR aufwärts in ihrem `Schärft:`-Feld
(Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Spezifikation).
-->

| Datum      | Änderung          |
| ---------- | ----------------- |
| 2026-12-05 | Initialer Entwurf |

