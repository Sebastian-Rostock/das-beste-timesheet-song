# CATS – Handbuch für Requisiten v7.8

*Phase B — Requisitenfundus*

Alle Pfade in Codeformat sind relativ zum Wurzelverzeichnis des öffentlichen Repositorys. In diesem Handbuch steht `retro_synth_wave` beispielhaft für die Genre-ID; für eine andere Musikrichtung wird sie in allen genrespezifischen Pfaden ersetzt. Allgemeine Richtlinien und Render-Queries bleiben unverändert.

Grundlagen: [Visueller Kanon](../VISUAL_CANON.md) · [Produktionsrichtlinien](../PRODUCTION_GUIDELINES.md) · [FAQA-Richtlinien](../FAQA_GUIDELINES.md).

## 1. Text-Chat – Bildprompt entwickeln

Existiert bereits ein geeigneter genrespezifischer Prompt, direkt mit Schritt 2 fortfahren. Andernfalls in einem frischen Text-Chat die folgenden Eingabeparameter bereitstellen:

- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen.
- `styles/covers/retro_synth_wave.webp` — für die Referenznutzung freigegebenes Cover.
- `assets/characters/retro_synth_wave.webp` — freigegebenes Ganzkörper-Asset, optional, sofern für das Objekt hilfreich.
- Optional: `prompts/music/retro_synth_wave.md` — musikalische Style-Tags und gegebenenfalls ergänzende Regievorgaben als Chat-Text.
- Bei mehreren Requisiten: gewünschtes Objekt ausdrücklich in der Chat-Nachricht benennen.

Den Inhalt von [`prompts/render-queries/prop-generation.txt`](../render-queries/prop-generation.txt) als Chat-Nachricht senden. Optionale Regievorgaben bei Bedarf an den Auftrag anhängen. Keine allgemeine Vorlage überschreiben.

Für Retro Synth Wave ist die Smartcard die Requisite. Form, Chip, Farben, Materialien und Motive aus den freigegebenen Referenzen ableiten. Keine Pfote, Halterung oder Umgebung mitrendern.

Erwartetes Ergebnis: ausschließlich ein eigenständiger englischsprachiger Bildprompt als Markdown. Diesen unter `prompts/props/retro_synth_wave.md` speichern. Noch kein Bild rendern. Die Referenzen gelten nur innerhalb des beschriebenen Geltungsbereichs. Ein bestehender Prompt einer anderen Musikrichtung darf als Strukturvorlage dienen, nicht als Quelle für Kostüm, Umgebung, Farben oder Figur.

## 2. Bild-Chat – Requisitenproduktion

In einem frischen Bild-Chat ausschließlich die für diesen Auftrag benötigten Dateien anhängen:

- `styles/covers/retro_synth_wave.webp` — neu erzeugtes, für die Referenznutzung freigegebenes Cover
- `assets/characters/retro_synth_wave.webp` — freigegebenes Charakterbild, sofern verfügbar und für die Requisite hilfreich
- `prompts/props/retro_synth_wave.md` — genrespezifischer Bildprompt
- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen

Den Inhalt von [`prompts/render-queries/props.txt`](../render-queries/props.txt) als Chat-Nachricht senden. Die TXT-Datei ist der ausführbare Render-Auftrag; der genrespezifische Markdown-Prompt bleibt die Motivbeschreibung.

## Auswahl, Prüfung und Ablage

- Zunächst bis zu zwei unabhängige Renderings mit demselben Prompt und denselben freigegebenen Referenzen erzeugen; ein überzeugendes erstes Ergebnis genügt.
- Vollständige Silhouette, Form, Material, Chip, Motiv und echte Transparenz prüfen. Eigene Lichtreflexe dürfen erhalten bleiben; keine fremden Marken oder zusätzlichen Schriftzüge.
- Nur geeignete Ergebnisse zur Referenznutzung bzw. Veröffentlichung freigeben; die [FAQA-Richtlinien](../FAQA_GUIDELINES.md) und bei Bedarf das [Asset-Prüfprotokoll](../ASSET_REVIEW_TEMPLATE.md) verwenden.
- Unbearbeitetes Masterbild, alternative Renderings und gegebenenfalls Promptvarianten im privaten Produktionsarchiv sichern. Keine abgelehnten Bilder als neue Referenzen verwenden.
- Die optimierte, freigegebene WebP-Datei unter `assets/props/retro_synth_wave.webp` ablegen. Bei erforderlicher Transparenz den Alphakanal nach dem Export prüfen.

Für neue Genres mit mehreren Requisiten gilt die erprobte Namenskonvention `<genre-id>-<asset-id>.webp` und entsprechend `.md` für den Render-Prompt. Bestehende Ein-Requisiten-Dateien bleiben unverändert.

Große szenische Requisiten (z. B. Taiko-Trommel, Klavier, Standarte oder Terminal) dürfen funktional notwendige Standfüße oder Gestelle beinhalten. Diese sind Teil des Objekts, keine zusätzliche Präsentationshalterung. Boden und Bodenschatten bleiben getrennt. Bei Bedarf diese Vorgabe als konkrete Regie dem Render-Auftrag anhängen; ein textlich eingebettetes Objekt wird nicht zusätzlich als separate Requisite an derselben Position platziert.

**MIAU.**
