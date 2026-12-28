# CATS – Handbuch für Bühnenhintergründe v7.8

*Phase B — Modulare musikalische Welten*

Alle Pfade in Codeformat sind relativ zum Wurzelverzeichnis des öffentlichen Repositorys. In diesem Handbuch steht `retro_synth_wave` beispielhaft für die Genre-ID; für eine andere Musikrichtung wird sie in allen genrespezifischen Pfaden ersetzt. Allgemeine Richtlinien und Render-Queries bleiben unverändert.

Grundlagen: [Visueller Kanon](../VISUAL_CANON.md) · [Produktionsrichtlinien](../PRODUCTION_GUIDELINES.md) · [FAQA-Richtlinien](../FAQA_GUIDELINES.md).

## 1. Text-Chat – Bildprompt entwickeln

Existiert bereits ein geeigneter genrespezifischer Prompt, direkt mit Schritt 2 fortfahren. Andernfalls in einem frischen Text-Chat die folgenden Eingabeparameter bereitstellen:

- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen.
- `styles/covers/retro_synth_wave.webp` — für die Referenznutzung freigegebenes Cover.
- `assets/characters/retro_synth_wave.webp` — freigegebenes Ganzkörper-Asset.
- Optional: `prompts/music/retro_synth_wave.md` — musikalische Style-Tags und gegebenenfalls ergänzende Regievorgaben als Chat-Text.

Den Inhalt von [`prompts/render-queries/background-generation.txt`](../render-queries/background-generation.txt) als Chat-Nachricht senden. Optionale Regievorgaben bei Bedarf an den Auftrag anhängen. Keine allgemeine Vorlage überschreiben.

Die musikalische Umgebung unabhängig von anderen Genres beschreiben. Keine Figuren, getrennten Requisiten, Titel oder vorgefertigten Genregrenzen. Das Cover definiert Atmosphäre und musikalische Identität; die Figur dient nur der Perspektive, Beleuchtung und späteren Integration. 4:5 ist ein erprobter Ausgangspunkt, kein allgemeines Zwangsformat.

Erwartetes Ergebnis: ausschließlich ein eigenständiger englischsprachiger Bildprompt als Markdown. Diesen unter `prompts/backgrounds/retro_synth_wave.md` speichern. Noch kein Bild rendern. Die Referenzen gelten nur innerhalb des beschriebenen Geltungsbereichs. Ein bestehender Prompt einer anderen Musikrichtung darf als Strukturvorlage dienen, nicht als Quelle für Kostüm, Umgebung, Farben oder Figur.

## 2. Bild-Chat – Bühnenhintergrund

In einem frischen Bild-Chat ausschließlich die für diesen Auftrag benötigten Dateien anhängen:

- `styles/covers/retro_synth_wave.webp` — neu erzeugtes, für die Referenznutzung freigegebenes Cover
- `assets/characters/retro_synth_wave.webp` — freigegebenes Ganzkörper-Asset
- `prompts/backgrounds/retro_synth_wave.md` — genrespezifischer Bildprompt
- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen

Den Inhalt von [`prompts/render-queries/backgrounds.txt`](../render-queries/backgrounds.txt) als Chat-Nachricht senden. Die TXT-Datei ist der ausführbare Render-Auftrag; der genrespezifische Markdown-Prompt bleibt die Motivbeschreibung.

### Ergänzende Regie bei geometrischen oder optischen Fehlern

Bei Bedarf den [optionalen Korrekturzusatz](BACKGROUND_COHERENCE.md) an den genrespezifischen Prompt anhängen. Die Bildreferenz vermittelt Identität, nicht die Pflicht zur Übernahme ihrer Fehler. Die 2×2-Methode (zwei gezielte Promptvarianten mit je bis zu zwei unabhängigen Renderings) dient sowohl der Fehlerreduktion als auch dem Entdecken überraschender, geeigneter Raumlösungen. Ein überzeugendes Ergebnis darf unabhängig vom theoretischen Optimierungspotenzial ausgewählt werden.

## Auswahl, Prüfung und Ablage

- Zunächst bis zu zwei unabhängige Renderings mit demselben Prompt und denselben freigegebenen Referenzen erzeugen; ein überzeugendes erstes Ergebnis genügt.
- Freie Standfläche, Perspektive, Licht, Horizont und seitliche Reserven für die Expansion prüfen. Zusätzlich Bodenfugen, tragende Architektur, begehbare Zugänge, mögliche Spielebenen und nachvollziehbare Reflexionen betrachten. Keine künstliche Alphakante, kein Rahmen.
- Nur geeignete Ergebnisse zur Referenznutzung bzw. Veröffentlichung freigeben; die [FAQA-Richtlinien](../FAQA_GUIDELINES.md) und bei Bedarf das [Asset-Prüfprotokoll](../ASSET_REVIEW_TEMPLATE.md) verwenden.
- Unbearbeitetes Masterbild, alternative Renderings und gegebenenfalls Promptvarianten im privaten Produktionsarchiv sichern. Keine abgelehnten Bilder als neue Referenzen verwenden.
- Die optimierte, freigegebene WebP-Datei unter `assets/backgrounds/retro_synth_wave.webp` ablegen. Bei erforderlicher Transparenz den Alphakanal nach dem Export prüfen.

Die Weltbegrenzung und gegebenenfalls das Goldornament werden später im SVG erzeugt. Bildformat, Kamera- und Bodenanker sowie Textpositionen werden je Genre erst bei der Komposition in `ensemble/` festgelegt (siehe [SVG-Architektur](../../ensemble/SVG_ARCHITECTURE.md)).

[Zur Produktionsübersicht](../README.md)

**MIAU.**
