# CATS – Handbuch für Cover v7.8

*Phase A — Kreative Cover-Produktion*

Alle Pfade in Codeformat sind relativ zum Wurzelverzeichnis des öffentlichen Repositorys. In diesem Handbuch steht `retro_synth_wave` beispielhaft für die Genre-ID; für eine andere Musikrichtung wird sie in allen genrespezifischen Pfaden ersetzt. Allgemeine Richtlinien und Render-Queries bleiben unverändert.

Grundlagen: [Visueller Kanon](../VISUAL_CANON.md) · [Produktionsrichtlinien](../PRODUCTION_GUIDELINES.md) · [FAQA-Richtlinien](../FAQA_GUIDELINES.md).

## 1. Text-Chat – Art Direction

Aus `prompts/music/retro_synth_wave.md` die musikalischen Style-Tags entnehmen. Sofern die Tags noch in der zugehörigen Stilseite stehen, zunächst in den Musikprompt übernehmen; keine Tags erfinden.

Eine Arbeitskopie von `prompts/COVER_PROMPT_GENERATOR.md` erstellen. Im Input-Bereich Genre und musikalische Style-Tags einsetzen. Optionale künstlerische Vorgaben nur bei tatsächlichem Bedarf ergänzen; sonst die freie Interpretation zulassen. Die allgemeine Vorlage unverändert lassen.

In einem frischen Text-Chat anhängen:

- `Arbeitskopie von prompts/COVER_PROMPT_GENERATOR.md` — ausgefüllter Generator (private Arbeitsdatei)
- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen
- `prompts/COVER_TEMPLATE.md` — flexible, nicht verpflichtende Strukturvorlage

Den Inhalt von [`prompts/render-queries/cover-generation.txt`](../render-queries/cover-generation.txt) als Chat-Nachricht senden. Die TXT-Datei enthält hier den Art-Direction-Auftrag, nicht den Render-Auftrag.

Erwartetes Ergebnis: ausschließlich ein eigenständiger englischer Bildprompt als Markdown. Noch kein Bild. Die gewählte Fassung unter `prompts/covers/retro_synth_wave.md` speichern; alternative Promptentwürfe und die ausgefüllte Generatorkopie im privaten Archiv aufbewahren.

## 2. Bild-Chat – Coverproduktion

In einem frischen Bild-Chat ausschließlich die für diesen Auftrag benötigten Dateien anhängen:

- `prompts/covers/retro_synth_wave.md` — genrespezifischer Bildprompt
- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen

**Keine historischen Cover, keine alten Prompts und keine Bilder aus anderen Musikrichtungen anhängen.**

Den Inhalt von [`prompts/render-queries/covers.txt`](../render-queries/covers.txt) als Chat-Nachricht senden. Die TXT-Datei ist der ausführbare Render-Auftrag; der genrespezifische Markdown-Prompt bleibt die Motivbeschreibung.

Bei mehreren künstlerischen Promptvarianten (z. B. A und B) jeweils unabhängig rendern. Eine Variante genügt als Ausgangspunkt; mehrere Prompts sind ein freiwilliges Experiment.

## Auswahl, Prüfung und Ablage

- Zunächst bis zu zwei unabhängige Renderings mit demselben Prompt und denselben freigegebenen Referenzen erzeugen; ein überzeugendes erstes Ergebnis genügt.
- Auf emotionale Identität, Komposition, vollständige Pflichttexte und quadratisches Format achten. Nicht jedes Detail muss perfekt sein.
- Nur geeignete Ergebnisse zur Referenznutzung bzw. Veröffentlichung freigeben; die [FAQA-Richtlinien](../FAQA_GUIDELINES.md) und bei Bedarf das [Asset-Prüfprotokoll](../ASSET_REVIEW_TEMPLATE.md) verwenden.
- Unbearbeitetes Masterbild, alternative Renderings und gegebenenfalls Promptvarianten im privaten Produktionsarchiv sichern. Keine abgelehnten Bilder als neue Referenzen verwenden.
- Die optimierte, freigegebene WebP-Datei unter `styles/covers/retro_synth_wave.webp` ablegen. Bei erforderlicher Transparenz den Alphakanal nach dem Export prüfen.

Das passende Thumbnail aus dem freigegebenen Master ableiten und unter `styles/thumbs/retro_synth_wave.webp` aktualisieren. Erst nach Freigabe zur Referenznutzung darf dieses Cover Grundlage der Phase B werden. Bei einem neuen Cover prüfen, ob bereits veröffentlichte modulare Assets weiterhin passen.

[Zur Produktionsübersicht](../README.md)

**MIAU.**

Der CFDO erteilt den Produktionsauftrag, aber führt nicht persönlich jede Pfote.
