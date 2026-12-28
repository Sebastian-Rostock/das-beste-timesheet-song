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

### Die Figur vor und auf der Bühne

Das Cover zeigt die Katze in ihrer musikalischen Rolle; das modulare Charakter-Asset stellt sie als Künstlerpersönlichkeit dem Publikum vor. Coverpose und -perspektive dürfen daher bewusst weiterentwickelt werden. Ein vollständiger stehender, eigenständig tragfähiger Auftritt ist für die Ensemble-Vorstellung bevorzugt; eine sitzende oder bewegte Pose bleibt für eine begründete Inszenierung möglich. Blick, Mimik und Gestik können Eigenheiten der Persönlichkeit ausdrücken: etwa Vertrauen, Stolz, Einladung oder leise Freude. Blickkontakt ist keine Pflicht; geschlossene Augen können innere Ruhe vermitteln.

Die Kleidung muss zu einer anthropomorphen Katze passen, nicht nur zu einer menschlichen Silhouette: Bewegungsfreiheit für plüschiges Fell, sinnvolle Nähte, Saum- und Ärmelkonstruktion, glaubwürdige Falten, Schwerkraft und Materialgewicht. Durch Risse in Jeans soll passendes Fell statt unbeabsichtigter menschlicher Haut sichtbar sein. Schuhe vervollständigen den Charakter und müssen auch bei ähnlicher Farbgebung zur jeweiligen Musikwelt passen. Der Wind in losen Stoffen und die Richtung fest eingebauter Lichtsäume sind im späteren Bühnenkontext zu berücksichtigen.

### Varianten und gezielte Korrekturen

Die [2×2-Methode](../PRODUCTION_GUIDELINES.md) kann auch bei gleichbleibender Coverreferenz nützlich sein: insbesondere für Körperproportionen, Posen, Schuhwerk und nicht sichtbare Kostümbestandteile. Promptfamilien und Renderings erhalten nachvollziehbare Variantenkennungen; Cover- und Figurennummern sind unabhängige Auswahlentscheidungen.

Für eng begrenzte Änderungen kann ein englischer Abschnitt `## Last Changes` am Ende eines abgeleiteten Prompts hinzugefügt werden. Darin die gewünschte Änderung unmissverständlich benennen und alle übrigen Gestaltungsmerkmale erhalten. Bei Deutschpop-Rock wurden auf diese Weise offene Augen und freundlicher Blickkontakt erprobt. Die Änderung ist eine Regievorgabe, keine Garantie der Umsetzung; beide Renderings werden wieder beurteilt. Den tatsächlich verwendeten Prompt mit seinem Änderungsabschnitt erhalten. Eine spätere redaktionelle Konsolidierung darf diese Produktionshistorie nicht ersetzen.

## 2. Bild-Chat – Charakterproduktion

In einem frischen Bild-Chat ausschließlich die für diesen Auftrag benötigten Dateien anhängen:

- `styles/covers/retro_synth_wave.webp` — neu erzeugtes, für die Referenznutzung freigegebenes Cover
- `prompts/characters/retro_synth_wave.md` — genrespezifischer Bildprompt
- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen

Der Cover-Prompt ist nicht zusätzlich erforderlich; das freigegebene Bild bestimmt die visuelle Identität.

Den Inhalt von [`prompts/render-queries/characters.txt`](../render-queries/characters.txt) als Chat-Nachricht senden. Die TXT-Datei ist der ausführbare Render-Auftrag; der genrespezifische Markdown-Prompt bleibt die Motivbeschreibung.

## Auswahl, Prüfung und Ablage

- Zunächst bis zu zwei unabhängige Renderings mit demselben Prompt und denselben freigegebenen Referenzen erzeugen; ein überzeugendes erstes Ergebnis genügt.
- Identität, sympathische Ausstrahlung, vollständige Ohren, anatomisch plausible Pfoten, Schwanz, Schuhe und Accessoires prüfen. Die Freistellung muss echt sein; kein eingebrannter Bodenschatten. Kleinere Abweichungen können nach FAQA § 17 und § 23 bewusst akzeptiert werden; beispielsweise die zusätzliche sichtbare Zehe bei Neon-Synth-Wave. Die Wirkung in der Zielkomposition und die technische Prüfung bleiben separat.
- Nur geeignete Ergebnisse zur Referenznutzung bzw. Veröffentlichung freigeben; die [FAQA-Richtlinien](../FAQA_GUIDELINES.md) und bei Bedarf das [Asset-Prüfprotokoll](../ASSET_REVIEW_TEMPLATE.md) verwenden.
- Unbearbeitetes Masterbild, alternative Renderings und tatsächlich verwendete Promptvarianten im privaten Produktionsarchiv sichern. Eine Variante kann für die Hauptbesetzung verworfen, für eine andere Figur oder für den Kostümfundus aber interessant sein. Erst nach einer eigenen Referenzentscheidung verwenden; die Hauptreferenz nicht mit Varianten vermischen.
- Die optimierte, freigegebene WebP-Datei unter `assets/characters/retro_synth_wave.webp` ablegen. Bei erforderlicher Transparenz den Alphakanal nach dem Export prüfen.

Der ausgewählte Prompt erhält bei der kanonischen Ablage den genrespezifischen Namen ohne Variantensuffix; die konkrete Auswahlkennung wird in der Backstage-Dokumentation bewahrt.

Der freigegebene Charakter ergänzt das Cover als verbindliche Referenz für das vollständige Kostüm und die Requisiten. Bei späterer Komposition dient er auch als Perspektiv- und Beleuchtungsreferenz.

[Zur Produktionsübersicht](../README.md)

**MIAU.**
