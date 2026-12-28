# CATS – Handbuch für Typografie v7.8

*Phase B — Musikalische Expression*

Alle Pfade in Codeformat sind relativ zum Wurzelverzeichnis des öffentlichen Repositorys. In diesem Handbuch steht `retro_synth_wave` beispielhaft für die Genre-ID; für eine andere Musikrichtung wird sie in allen genrespezifischen Pfaden ersetzt. Allgemeine Richtlinien und Render-Queries bleiben unverändert.

Grundlagen: [Visueller Kanon](../VISUAL_CANON.md) · [Produktionsrichtlinien](../PRODUCTION_GUIDELINES.md) · [FAQA-Richtlinien](../FAQA_GUIDELINES.md).

## 1. Text-Chat – Bildprompt entwickeln

Existiert bereits ein geeigneter genrespezifischer Prompt, direkt mit Schritt 2 fortfahren. Andernfalls in einem frischen Text-Chat die folgenden Eingabeparameter bereitstellen:

- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen.
- `styles/covers/retro_synth_wave.webp` — für die Referenznutzung freigegebenes Cover.
- `assets/characters/retro_synth_wave.webp` — freigegebenes Ganzkörper-Asset.
- Optional: `prompts/music/retro_synth_wave.md` — musikalische Style-Tags und gegebenenfalls ergänzende Regievorgaben als Chat-Text.

Den Inhalt von [`prompts/render-queries/typography-generation.txt`](../render-queries/typography-generation.txt) als Chat-Nachricht senden. Optionale Regievorgaben bei Bedarf an den Auftrag anhängen. Keine allgemeine Vorlage überschreiben.

Im Abschnitt Creative Direction die stilistische und emotionale Identität des Genres beschreiben. Beide Expressionen teilen eine typografische Identität, unterscheiden sich aber bewusst in Gestik, Farbgebung und Intensität. LET'S GO! ist euphorisch, AGAIN? fragt zurückhaltend und spielerisch nach. Beide entstehen als getrennte transparente Bilder.

Erwartetes Ergebnis: ausschließlich ein eigenständiger englischsprachiger Bildprompt als Markdown. Diesen unter `prompts/typography/retro_synth_wave.md` speichern. Noch kein Bild rendern. Die Referenzen gelten nur innerhalb des beschriebenen Geltungsbereichs. Ein bestehender Prompt einer anderen Musikrichtung darf als Strukturvorlage dienen, nicht als Quelle für Kostüm, Umgebung, Farben oder Figur.

## 2. Erster Bild-Chat – LET'S GO!

In einem frischen Bild-Chat ausschließlich die für diesen Auftrag benötigten Dateien anhängen:

- `styles/covers/retro_synth_wave.webp` — neu erzeugtes, für die Referenznutzung freigegebenes Cover
- `assets/characters/retro_synth_wave.webp` — freigegebenes Ganzkörper-Asset
- `prompts/typography/retro_synth_wave.md` — genrespezifischer Bildprompt

Den Inhalt von [`prompts/render-queries/typography-lets_go.txt`](../render-queries/typography-lets_go.txt) als Chat-Nachricht senden. Die TXT-Datei ist der ausführbare Render-Auftrag; der genrespezifische Markdown-Prompt bleibt die Motivbeschreibung.

Ein bis zwei unabhängige Renderings erzeugen, die beste geeignete Variante prüfen und freigeben. Die vollständige, optimierte Expression unter `assets/typography/retro_synth_wave-lets_go.webp` speichern.

Schreibweise, Ausstrahlung, Lesbarkeit und echten Alphakanal prüfen. Das freigegebene LET'S GO! ist nun zusätzliche stilistische Referenz für den zweiten Schriftzug.

## 3. Zweiter Bild-Chat – AGAIN?

In einem frischen Bild-Chat ausschließlich die für diesen Auftrag benötigten Dateien anhängen:

- `styles/covers/retro_synth_wave.webp` — neu erzeugtes, für die Referenznutzung freigegebenes Cover
- `assets/characters/retro_synth_wave.webp` — freigegebenes Ganzkörper-Asset
- `assets/typography/retro_synth_wave-lets_go.webp` — freigegebene primäre Expression; stilistische Referenz, keine Vorgabe identischer Farbe oder Gestik
- `prompts/typography/retro_synth_wave.md` — genrespezifischer Bildprompt

Den Inhalt von [`prompts/render-queries/typography-again.txt`](../render-queries/typography-again.txt) als Chat-Nachricht senden. Die TXT-Datei ist der ausführbare Render-Auftrag; der genrespezifische Markdown-Prompt bleibt die Motivbeschreibung.

## Auswahl, Prüfung und Ablage

- Zunächst bis zu zwei unabhängige Renderings mit demselben Prompt und denselben freigegebenen Referenzen erzeugen; ein überzeugendes erstes Ergebnis genügt.
- Exakte Schreibweise beider Expressionen, Lesbarkeit, abgestimmte Materialien und Typografie, unterschiedliche emotionale Gesten und Farben sowie echte Transparenz prüfen.
- Nur geeignete Ergebnisse zur Referenznutzung bzw. Veröffentlichung freigeben; die [FAQA-Richtlinien](../FAQA_GUIDELINES.md) und bei Bedarf das [Asset-Prüfprotokoll](../ASSET_REVIEW_TEMPLATE.md) verwenden.
- Unbearbeitetes Masterbild, alternative Renderings und gegebenenfalls Promptvarianten im privaten Produktionsarchiv sichern. Keine abgelehnten Bilder als neue Referenzen verwenden.
- Die optimierte, freigegebene WebP-Datei unter `assets/typography/retro_synth_wave-again.webp` ablegen. Bei erforderlicher Transparenz den Alphakanal nach dem Export prüfen.

Für beide Schriftzüge die unbearbeiteten Master getrennt im privaten Archiv bewahren. Visual Canon steuert auch diese Produktion; der erprobte Render-Auftrag benötigt ihn nicht als zusätzlichen Anhang, sofern der genrespezifische Prompt die relevanten Anforderungen bereits enthält.

Das gemeinsame Projektlogo gehört nicht zu diesem Prozess. Es ist als eigenständiges, genreunabhängiges SVG unter `assets/shared/typography/` vorgesehen.

[Zur Produktionsübersicht](../README.md)

**MIAU.**

Die Schriftzüge sollen die Musik fühlbar machen, bevor die Buchstaben im Detail betrachtet werden.
