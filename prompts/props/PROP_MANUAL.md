# CATS – Handbuch für Requisiten v7.8

*Phase B — Requisitenfundus*

Alle Pfade in Codeformat sind relativ zum Wurzelverzeichnis des öffentlichen Repositorys. In diesem Handbuch steht `retro_synth_wave` beispielhaft für die Genre-ID; für eine andere Musikrichtung wird sie in allen genrespezifischen Pfaden ersetzt. Allgemeine Richtlinien und Render-Queries bleiben unverändert.

Grundlagen: [Visueller Kanon](../VISUAL_CANON.md) · [Produktionsrichtlinien](../PRODUCTION_GUIDELINES.md) · [FAQA-Richtlinien](../FAQA_GUIDELINES.md).

## 0. Requisitenregie – vor der Prompt-Produktion

Pro Genre gemeinsam das freigegebene Cover, die Figur, das Bühnenbild, die Musikseite unter `styles/<genre-id>.md`, die Musikprompts unter `prompts/music/<genre-id>.md` (insbesondere Style-Tags), vorhandene Backstage-Regie und den gemeinsamen Fundus betrachten. Ein Cover ist eine Momentaufnahme, keine abschließende Inventarliste. Style-Tags sind Hinweise auf gewünschte Instrumentierung; tatsächliche klangliche Beobachtungen davon unterscheiden.

Zwei Produktionsfälle:

- **Rekonstruktion:** Ein bereits sichtbarer oder eindeutig spezifizierter Gegenstand wird designgetreu als Einzelobjekt ausgearbeitet.
- **Erweiterung:** Ein neuer, zur Musik, Persönlichkeit oder Szene passender Gegenstand wird bewusst spezifiziert. Cover und Figur dienen hier als Referenz für Bildsprache, nicht als Nachweis, dass dieses Objekt schon existiert. Vor dem Rendern die konkrete Requisitenregie festlegen.

Zu jedem ausgewählten Gegenstand genügen Name/Asset-ID, Funktion, Herkunft der Idee, Material/Farbe, gewünschter Gebrauchszustand und möglicher Einsatz. Die vorhandenen Regievorschläge sind Ausgangspunkte, keine Pflichtliste. Erst prüfen, ob ein vorhandenes Asset wiederverwendet werden kann.

Vorbereitung, Aufführung, Umbau und Überbleibsel sind mögliche Zustände, keine Pflicht zu vier Renderings. Ein vertrauter Gegenstand darf in einer anderen Musikwelt wieder auftauchen. Wo sich die Silhouette tatsächlich ändert (z. B. gerollter gegenüber ausgebreitetem Teppich), kann ein zweites Masterasset sinnvoll sein. Verschiebung, Skalierung, Verdeckung, Bodenschatten und gegebenenfalls Licht werden bei der Montage gesteuert.

### Regievorgabe als eigene Datei

Für eine neue Requisite zunächst die konkrete objektspezifische Regie als Klartext unter `prompts/props/<genre-id>-<asset-id>-direction.txt` vorbereiten. Darin stehen Gegenstand, Rekonstruktion oder Erweiterung, gewünschte Form, Material, Farbe, Maßstab, Gebrauchszustand und gegebenenfalls besondere Perspektive oder Funktion. Nur das beschreiben, was für diesen Gegenstand zusätzlich zur allgemeinen Vorlage nötig ist. Die Datei enthält **keinen fertigen Bildprompt**, sondern den Zusatz zum Generator-Auftrag. Im privaten Workspace kann daran gearbeitet werden; die verwendete Fassung kommt zur Produktionsdokumentation ins öffentliche Repository.

Beispiel: [Arabian-Trap-Bodenkissen – Direction](arabian_trap-floor_cushion-direction.txt).

## 1. Text-Chat – Bildprompt entwickeln

Existiert bereits ein geeigneter genrespezifischer Prompt, direkt mit Schritt 2 fortfahren. Andernfalls in einem frischen Text-Chat die folgenden Eingabeparameter bereitstellen:

- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen.
- `styles/covers/retro_synth_wave.webp` — für die Referenznutzung freigegebenes Cover.
- `assets/characters/retro_synth_wave.webp` — freigegebenes Ganzkörper-Asset, optional, sofern für das Objekt hilfreich.
- Bei der Auswahl neuer Gegenstände: `prompts/music/retro_synth_wave.md` und `styles/retro_synth_wave.md` — Style-Tags, Hörnotizen und ergänzende Regie als Chat-Text; Bühnenbild und bestehende Requisiten nur soweit erforderlich beifügen.
- Bei mehreren Requisiten: gewünschtes Objekt ausdrücklich in der Chat-Nachricht benennen.

Den Inhalt von [`prompts/render-queries/prop-generation.txt`](../render-queries/prop-generation.txt) als Chat-Nachricht senden. Den Inhalt der vorbereiteten `...-direction.txt` **an den Text derselben Chatnachricht anhängen**, unterhalb des allgemeinen Prop-Generation-Auftrags. Die Datei nicht bloß als Anlage beifügen und nicht mit dem fertigen Bildprompt verwechseln. Keine allgemeine Vorlage überschreiben.

Für den bestehenden Retro-Synth-Wave-Pilot ist die Smartcard die bisher ausgearbeitete Requisite. Form, Chip, Farben, Materialien und Motive aus den freigegebenen Referenzen ableiten. Für neu vereinbarte Requisiten gilt stattdessen deren ausdrücklich festgelegte Beschreibung. Keine Pfote, Halterung oder Umgebung mitrendern.

Erwartetes Ergebnis: ausschließlich ein eigenständiger englischsprachiger Bildprompt als Markdown. Für neue Requisiten diesen unter `prompts/props/<genre-id>-<asset-id>.md` speichern (die historische Retro-Synth-Wave-Datei bleibt `prompts/props/retro_synth_wave.md`). Noch kein Bild rendern. Die Referenzen gelten nur innerhalb des beschriebenen Geltungsbereichs. Ein bestehender Prompt einer anderen Musikrichtung darf als Strukturvorlage dienen, nicht als Quelle für Kostüm, Umgebung, Farben oder Figur.

## 2. Bild-Chat – Requisitenproduktion

In einem frischen Bild-Chat ausschließlich die für diesen Auftrag benötigten Dateien anhängen:

- `styles/covers/retro_synth_wave.webp` — neu erzeugtes, für die Referenznutzung freigegebenes Cover
- `assets/characters/retro_synth_wave.webp` — freigegebenes Charakterbild, sofern verfügbar und für die Requisite hilfreich
- `prompts/props/retro_synth_wave.md` — genrespezifischer Bildprompt
- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen

Den Inhalt von [`prompts/render-queries/props.txt`](../render-queries/props.txt) als Chat-Nachricht senden. Die TXT-Datei ist der ausführbare Render-Auftrag; der genrespezifische Markdown-Prompt bleibt die Motivbeschreibung.

## Auswahl, Prüfung und Ablage

- Standard für die explorative Requisitenproduktion: zwei eigenständige Promptvarianten mit je zwei unabhängigen Renderings unter denselben freigegebenen Referenzen (2×2). Die Dimensionen Promptentwurf und Rendering sind getrennt. Auch der zweite Render desselben Prompts zählt; wenn 1-1 nicht gewinnt, hat die Exploration bereits einen sichtbaren Nutzen. Sind überzeugende Varianten früher vorhanden, kann gezielt darauf verzichtet werden (Beispiel Rahmentrommel). Eine größere Exploration, etwa 3×3, ist nur dann sinnvoll, wenn zusätzliche Varianz erwartet wird oder die vorhandenen Resultate nicht überzeugen. Automatisierte Produktion bedeutet nicht automatisierte Auswahl.
- Vollständige Silhouette, Form, Material, gegebenenfalls Chip/Motiv, funktionale Instrumentenbauweise und echte Transparenz prüfen. Kontaktpunkt, Perspektive und Maßstab in der späteren Komposition beurteilen. Eigene Lichtreflexe dürfen erhalten bleiben; keine fremden Marken oder zusätzlichen Schriftzüge.
- Nur geeignete Ergebnisse zur Referenznutzung bzw. Veröffentlichung freigeben; die [FAQA-Richtlinien](../FAQA_GUIDELINES.md) und bei Bedarf das [Asset-Prüfprotokoll](../ASSET_REVIEW_TEMPLATE.md) verwenden.
- Unbearbeitetes Masterbild, alternative Renderings und gegebenenfalls Promptvarianten im privaten Produktionsarchiv sichern. Keine abgelehnten Bilder als neue Referenzen verwenden.
- Die optimierte, freigegebene WebP-Datei unter `assets/props/retro_synth_wave.webp` ablegen. Bei erforderlicher Transparenz den Alphakanal nach dem Export prüfen.

Für neue Genres mit mehreren Requisiten gilt die erprobte Namenskonvention `<genre-id>-<asset-id>.webp` und entsprechend `.md` für den Render-Prompt. Bestehende Ein-Requisiten-Dateien bleiben unverändert.

### Mehrere verwendbare Ergebnisse

Ein Fundus darf mehrere Gegenstände derselben Art enthalten, z. B. Kissen mit unterschiedlichen Borten oder Smartcards in verschiedenen Ausführungen. Wenn mehrere Promptfamilien tatsächlich verwendete Assets liefern, wird jeder zugehörige Bildprompt dokumentiert:

- `prompts/props/arabian_trap-floor_cushion-direction.txt` – gemeinsame Regievorgabe.
- `prompts/props/arabian_trap-floor_cushion-1.md` und `...-2.md` – unterschiedliche fertig erzeugte Bildprompts.
- `assets/props/arabian_trap-floor_cushion-1-1.webp`, `...-2-1.webp` und `...-2-2.webp` – ausgewählte Renderings (Promptnummer–Renderingnummer).

Ein Prompt kann mehrere brauchbare Renderings in unterschiedlichen Ausrichtungen liefern. Bei bereits nummerierten neuen Prompt- und Bilddateien bleiben die ursprünglichen Nummern erhalten, auch wenn nur eine Variante eingesetzt wird. Ältere unnummerierte Pilotdateien dürfen unverändert bleiben. Nicht eingesetzte Alternativen dürfen im privaten Workspace verbleiben. Mehrere Renderings sind nicht automatisch unterschiedliche Designs, und die Nummern sind keine Rangfolge. Bei der Bühnenmontage nur die tatsächlich für die Szene erforderlichen Requisiten einsetzen. Ein für die SVG-Bühne ungeeignetes, im Fundus überzeugendes Asset kann trotzdem ausgewählt werden. Verschiedene Gebrauchszustände, etwa ein Bass auf einem Ständer und derselbe Bass abgelegt, dürfen als getrennte Einzelassets erhalten bleiben. Die Requisitenauswahl ist in den [Backstage-Galerien](../../backstage/README.md) dokumentiert.

Große szenische Requisiten (z. B. Taiko-Trommel, Klavier, Standarte oder Terminal) dürfen funktional notwendige Standfüße oder Gestelle beinhalten. Diese sind Teil des Objekts, keine zusätzliche Präsentationshalterung. Boden und Bodenschatten bleiben getrennt. Bei Bedarf diese Vorgabe als konkrete Regie dem Render-Auftrag anhängen; ein textlich eingebettetes Objekt wird nicht zusätzlich als separate Requisite an derselben Position platziert.

### Einzelasset und gerenderte Erlebniswelt

Ein freigestelltes Einzelasset ist für die modulare SVG-Montage entwickelt, darf aber auch ausschließlich im Fundus verwendet werden. Bei einer späteren zusammenhängend gerenderten Backstage-Szene kann ein ausgewähltes Objekt als Designreferenz dienen. Perspektive, Lage und Beleuchtung dürfen der Szene entsprechend neu erzeugt werden; Wiedererkennbarkeit und plausible Handhabung sind anschließend zu prüfen. Es besteht kein Bedarf, alle Möbel in mehreren Blickrichtungen vorzuproduzieren. Zusätzliche Varianten werden nur dann ausgewählt, wenn sie einen gestalterischen oder funktionalen Mehrwert bieten.

Neutral beleuchtete Objekte schaffen mehr Freiheit bei der späteren Lichtmontage. Eigenlicht und materialtypische Reflexe dürfen sichtbar bleiben. Die Requisitendatei selbst bleibt unangetastet, wenn Licht, Aura oder Kontaktschatten in der Engine erprobt werden. Spiegelungen sind nur dann sinnvoll, wenn Motiv, Bedienelemente, funktionale Asymmetrie und Lichtrichtung glaubwürdig bleiben.

Liefert der Renderer innerhalb eines Auftrags unverlangt zwei brauchbare Alternativen, kann ein Buchstabensuffix die zusätzliche Variante kenntlich machen (z. B. `1-1a`, `1-1b`). Die beiden Dimensionen der Exploration bleiben Promptfamilie und unabhängiges Rendering. Eine größere Matrix (etwa 3×3) ist ein Werkzeug bei erwartbarer zusätzlicher Varianz, kein Qualitätsmaß für die Anzahl der Ergebnisse.

[Zur Produktionsübersicht](../README.md)

**MIAU.**
