# Open IAM Rule Editor

<!--
**Rolle:** Rang 6 der Source Precedence — verweist auf die kanonischen
Quellen, dupliziert sie nicht. Regeln: Baseline-Regelwerk
`modul-02-harness-bootstrap.md` §Ziel-Form: Projekt-README.
-->


## Was ist Open IAM Rule Editor?

Eine eigenständige Webanwendung für [Open IAM](https://github.com/ida-open/open-iam) zur deklarativen Erstellung,
Bearbeitung, Visualisierung und Validierung von Regelpaketen, Regeln, Prozessen, SoD und Policies.
Standalone und Connected gehören zum fachlichen Lieferumfang.

## Was kann ich heute tun?

<!--
Regeln dieser Sektion: ehrlicher Ist-Stand — was **jetzt** läuft, nicht was
geplant ist. Keine Erfolgsmeldung ohne lauffähigen Beleg.
-->

- Den fachlichen Entwurf im [Lastenheft](spec/lastenheft.md) nachvollziehen und prüfen.
- Das [UI-Design](spec/ui-design.md) und die verlinkten SVG-Mockups prüfen.
- Die [Spezifikation](spec/specification.md) und die [Architektur](spec/architecture.md) diskutieren.
- Die Verträge mit der [Open-IAM-Spezifikation](https://github.com/ida-open/open-iam/tree/main/spec) abgleichen.

Eine lauffähige Anwendung, Build-Kommandos und Harness-Gates sind noch nicht nachgewiesen.

## Warum Open IAM Rule Editor?

Ein visueller, typisierter Editor soll die Erstellung deklarativer Regelpakete ohne manuelle JSON-Bearbeitung
ermöglichen. Das eigenständige Projekt ermöglicht eine vom Kern getrennte Entwicklung und Veröffentlichung.

## Kerngedanke

Alle Editoren arbeiten auf einem gemeinsamen Paketmodell. Layout und Freigabenachweise bleiben getrennt.
Open IAM bleibt für Ausführung, Freigabe und Lebenszyklus autoritativ.

```mermaid
flowchart LR
    User[Anwender] --> UI[Rule Editor]
    UI -->|Import / Export| JSON[Regelpaket]
    UI -->|Connected / Bridge| IAM[Open IAM]
```

Die technischen Details stehen in der [Spezifikation](spec/specification.md) und der
[Architektur](spec/architecture.md). TypeScript, React, Vite, pnpm, XYFlow, Monaco, Ajv, Vitest, Playwright,
Docker und GitHub Actions sind Technologievorschläge.

## Was macht es vertrauenswürdig?


- **Prozess:** AGENTS.md und harness/README.md sind vorgesehene Harness-Quellen; Existenz nicht geprüft.
- **Verträge:** [Lastenheft](spec/lastenheft.md) (`LH-*`-IDs mit Akzeptanzkriterien) und Open-IAM-Verträge.
- **Gates:** Für dieses Repository sind noch keine ausführbaren Gates nachgewiesen.
- **Auditierbarkeit:** ADRs und Planungsdokumente sind vorgesehen.
- **Testbarkeit:** Vertragsfixtures, Kernintegration, Sicherheits- und Browserprüfungen sind vorgesehen.
- **Lizenz:** MIT ist vorgesehen.

