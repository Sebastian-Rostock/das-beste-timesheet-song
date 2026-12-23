# CATS – Handbuch für Figuren v7.8

*Phase B — Modulare Produktion*

Alle Pfade in Codeformat sind relativ zum Wurzelverzeichnis des öffentlichen Repositorys. In diesem Handbuch steht `retro_synth_wave` beispielhaft für die Genre-ID; für eine andere Musikrichtung wird sie in allen genrespezifischen Pfaden ersetzt. Allgemeine Richtlinien und Render-Queries bleiben unverändert.

Grundlagen: [Visueller Kanon](../VISUAL_CANON.md) · [Produktionsrichtlinien](../PRODUCTION_GUIDELINES.md) · [FAQA-Richtlinien](../FAQA_GUIDELINES.md).

## 1. Text-Chat – Bildprompt entwickeln

Existiert bereits ein geeigneter genrespezifischer Prompt, direkt mit Schritt 2 fortfahren. Andernfalls in einem frischen Text-Chat die folgenden Eingabeparameter bereitstellen:

- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen.
- `styles/covers/retro_synth_wave.webp` — für die Referenznutzung freigegebenes Cover.
- Optional: `prompts/music/retro_synth_wave.md` — musikalische Style-Tags und gegebenenfalls ergänzende Regievorgaben als Chat-Text.

Den Inhalt von [`prompts/render-queries/character-generation.txt`](../render-queries/character-generation.txt) als Chat-Nachricht senden. Optionale Regievorgaben bei Bedarf an den Auftrag anhängen. Keine allgemeine Vorlage überschreiben.

Die individuelle Figur einschließlich Fell, Augenfarbe, Kostüm, Accessoires und sichtbaren Requisiten beschreiben. Fehlende Details wie Schuhe sinnvoll ergänzen, nicht die Cover-Perspektive als verbindlich übernehmen. Für das Ensemble wird eine vollständige, eigenständig komponierbare Figur benötigt.

Erwartetes Ergebnis: ausschließlich ein eigenständiger englischsprachiger Bildprompt als Markdown. Diesen unter `prompts/characters/retro_synth_wave.md` speichern. Noch kein Bild rendern. Die Referenzen gelten nur innerhalb des beschriebenen Geltungsbereichs. Ein bestehender Prompt einer anderen Musikrichtung darf als Strukturvorlage dienen, nicht als Quelle für Kostüm, Umgebung, Farben oder Figur.

## 2. Bild-Chat – Charakterproduktion

In einem frischen Bild-Chat ausschließlich die für diesen Auftrag benötigten Dateien anhängen:

- `styles/covers/retro_synth_wave.webp` — neu erzeugtes, für die Referenznutzung freigegebenes Cover
- `prompts/characters/retro_synth_wave.md` — genrespezifischer Bildprompt
- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen

Der Cover-Prompt ist nicht zusätzlich erforderlich; das freigegebene Bild bestimmt die visuelle Identität.

Den Inhalt von [`prompts/render-queries/characters.txt`](../render-queries/characters.txt) als Chat-Nachricht senden. Die TXT-Datei ist der ausführbare Render-Auftrag; der genrespezifische Markdown-Prompt bleibt die Motivbeschreibung.

## Auswahl, Prüfung und Ablage

- Zunächst bis zu zwei unabhängige Renderings mit demselben Prompt und denselben freigegebenen Referenzen erzeugen; ein überzeugendes erstes Ergebnis genügt.
- Identität, sympathische Ausstrahlung, vollständige Ohren, Pfoten, Schwanz, Schuhe und Accessoires prüfen. Die Freistellung muss echt sein; kein eingebrannter Bodenschatten.
- Nur geeignete Ergebnisse zur Referenznutzung bzw. Veröffentlichung freigeben; die [FAQA-Richtlinien](../FAQA_GUIDELINES.md) und bei Bedarf das [Asset-Prüfprotokoll](../ASSET_REVIEW_TEMPLATE.md) verwenden.
- Unbearbeitetes Masterbild, alternative Renderings und gegebenenfalls Promptvarianten im privaten Produktionsarchiv sichern. Keine abgelehnten Bilder als neue Referenzen verwenden.
- Die optimierte, freigegebene WebP-Datei unter `assets/characters/retro_synth_wave.webp` ablegen. Bei erforderlicher Transparenz den Alphakanal nach dem Export prüfen.

Der freigegebene Charakter ergänzt das Cover als verbindliche Referenz für das vollständige Kostüm und die Requisiten. Bei späterer Komposition dient er auch als Perspektiv- und Beleuchtungsreferenz.

**MIAU.**
