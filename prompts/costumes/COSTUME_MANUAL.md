# CATS – Handbuch für Kostüme v7.8

*Phase B — Kostümfundus*

Alle Pfade in Codeformat sind relativ zum Wurzelverzeichnis des öffentlichen Repositorys. In diesem Handbuch steht `retro_synth_wave` beispielhaft für die Genre-ID; für eine andere Musikrichtung wird sie in allen genrespezifischen Pfaden ersetzt. Allgemeine Richtlinien und Render-Queries bleiben unverändert.

Grundlagen: [Visueller Kanon](../VISUAL_CANON.md) · [Produktionsrichtlinien](../PRODUCTION_GUIDELINES.md) · [FAQA-Richtlinien](../FAQA_GUIDELINES.md).

## 1. Text-Chat – Bildprompt entwickeln

Existiert bereits ein geeigneter genrespezifischer Prompt, direkt mit Schritt 2 fortfahren. Andernfalls in einem frischen Text-Chat die folgenden Eingabeparameter bereitstellen:

- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen.
- `styles/covers/retro_synth_wave.webp` — für die Referenznutzung freigegebenes Cover.
- `assets/characters/retro_synth_wave.webp` — freigegebenes Ganzkörper-Asset.
- Optional: `prompts/music/retro_synth_wave.md` — musikalische Style-Tags und gegebenenfalls ergänzende Regievorgaben als Chat-Text.

Den Inhalt von [`prompts/render-queries/costume-generation.txt`](../render-queries/costume-generation.txt) als Chat-Nachricht senden. Optionale Regievorgaben bei Bedarf an den Auftrag anhängen. Keine allgemeine Vorlage überschreiben.

Das vollständige Kostüm, seine Materialien, Accessoires und den katzenohrigen Kleiderbügel beschreiben. Keine Figur erzeugen. Das Charakterbild hat für Details des vollständigen Kostüms Vorrang.

Erwartetes Ergebnis: ausschließlich ein eigenständiger englischsprachiger Bildprompt als Markdown. Diesen unter `prompts/costumes/retro_synth_wave.md` speichern. Noch kein Bild rendern. Die Referenzen gelten nur innerhalb des beschriebenen Geltungsbereichs. Ein bestehender Prompt einer anderen Musikrichtung darf als Strukturvorlage dienen, nicht als Quelle für Kostüm, Umgebung, Farben oder Figur.

### Exploration in zwei unabhängigen Dimensionen

Für die Kostümauswahl hat sich ein 2×2-Verfahren bewährt: zwei unabhängige Bildprompts aus demselben Generator-Auftrag und denselben freigegebenen Referenzen (erste Ziffer), je zwei unabhängige Bildrenderings pro Prompt (zweite Ziffer). Beispiel: `1-2` ist der zweite Render des ersten Prompts. Ergänzende Buchstaben kennzeichnen nachträgliche Bearbeitungen oder Varianten, sofern im jeweiligen Produktionsprotokoll festgelegt.

Eine Exploration ist auch dann sinnvoll abgeschlossen, wenn 1-1 gewinnt. Die Alternativen ermöglichen eine begründete Wahl; sie sind keine Pflicht zur Verbesserung eines bereits überzeugenden Bildes. Bei späterer Automatisierung ist 3×3 eine mögliche Erweiterung, keine Voraussetzung. Die künstlerische Auswahl bleibt beim Menschen. Private Alternativen und ihre Prompts sichern; der kanonische öffentliche Bildprompt dokumentiert die ausgewählte Produktion, ohne die verworfenen Varianten zwingend mitzuveröffentlichen.

### Hauptgarderobe und erweiterter Fundus

Das kanonische Fundusbild zeigt die tatsächlich ausgewählte Kleidung einschließlich Schuhe und Accessoires in nachvollziehbarer Aufhängung. Die Kleidung darf ungetragen andere Falten werfen, ihr Schnitt, Material und ihre wesentlichen Details bleiben jedoch erhalten. Hängende Kleidung folgt der Schwerkraft; die Aufhängung ist funktional. Hosen und Oberteile dürfen nebeneinander hängen, wenn das zu Maßstab, Charakter oder Stimmung besser passt. Handschuhe müssen zur tatsächlichen Pfotenanatomie passen. Asymmetrische Details (Stern, Verschluss, Schmuck) und Chipseite bzw. Format der Smartcard prüfen; eine globale Spiegelung ist dafür kein pauschales Korrekturmittel.

Der Schrank ist Bestandteil des Theaters, kein isolierter Ausstellungskasten. Dezente Einblicke in Schminkplätze, benachbarte Garderoben, Werkstatt oder Requisitenkisten sind willkommen, sofern das Kostüm die Hauptsache bleibt. Stoff darf sich glaubwürdig über den Schrankrand hinaus ausbreiten. Schmucktabletts, Kästchen, Truhen, Regale und Kopfhörerhalter dürfen konstruktiv katzenisiert werden; dezente Ornamentik aus der jeweiligen Musikwelt darf auch am Mobiliar auftauchen. Funktionalität und gemeinsame warme Materialwelt bleiben erhalten. Nicht jeder Gegenstand muss katzenisiert sein, und hierfür werden keine neuen Gegenstände erzwungen.

Schöne, nicht ausgewählte Kostümvarianten können in einer zusätzlichen Fundusszene auf einem Kleiderständer mit dazugehörigen Schuhen erscheinen. Sie können aus vergangenen oder zukünftigen Aufführungen stammen, als Proben- oder Ersatzkostüm dienen oder zu einer anderen Besetzung gehören. Die Auswahl der dafür zugelassenen Referenzen erfolgt ausdrücklich; die Hauptgarderobe wird nicht aus unkontrolliert vermischten Varianten rekonstruiert.

Für optionale Zusatzbilder kann später ein eigener Asset-Name vereinbart werden. Sie ersetzen das kanonische Kostümbild nicht und sind keine Voraussetzung für die SVG-Bühne. Die konkreten Kandidaten stehen auf den Backstage-Seiten. Für Dreamy Electropop erhält die Zweitbesetzung bei Bedarf eine eigene Kostümreferenz.

## 2. Bild-Chat – Kostümfundus

In einem frischen Bild-Chat ausschließlich die für diesen Auftrag benötigten Dateien anhängen:

- `styles/covers/retro_synth_wave.webp` — neu erzeugtes, für die Referenznutzung freigegebenes Cover
- `assets/characters/retro_synth_wave.webp` — freigegebenes Ganzkörper-Asset
- `prompts/costumes/retro_synth_wave.md` — genrespezifischer Bildprompt
- `prompts/VISUAL_CANON.md` — gemeinsame Bildsprache und übergreifende Anforderungen

Den Inhalt von [`prompts/render-queries/costumes.txt`](../render-queries/costumes.txt) als Chat-Nachricht senden. Die TXT-Datei ist der ausführbare Render-Auftrag; der genrespezifische Markdown-Prompt bleibt die Motivbeschreibung.

## Auswahl, Prüfung und Ablage

- Bei Exploration das 2×2-Verfahren aus Schritt 1 anwenden; für eine gezielte Wiederholung genügt ein überzeugender Render.
- Kostümtreue und Zubehör prüfen: Schwerkraft, funktionierende Aufhängung, sichtbare Katzenohren und anatomisch passende Handschuhe, sofern vorhanden. Die Kulisse darf als Fundus sichtbar bleiben.
- Nur geeignete Ergebnisse zur Referenznutzung bzw. Veröffentlichung freigeben; die [FAQA-Richtlinien](../FAQA_GUIDELINES.md) und bei Bedarf das [Asset-Prüfprotokoll](../ASSET_REVIEW_TEMPLATE.md) verwenden.
- Unbearbeitetes Masterbild, alternative Renderings und gegebenenfalls Promptvarianten im privaten Produktionsarchiv sichern. Keine abgelehnten Bilder als neue Referenzen verwenden.
- Die optimierte, freigegebene WebP-Datei unter `assets/costumes/retro_synth_wave.webp` ablegen. Bei erforderlicher Transparenz den Alphakanal nach dem Export prüfen.

Das Bild benötigt normalerweise keinen Alphakanal. Es wird insbesondere in `backstage/retro_synth_wave.md` verwendet. Bei geringfügigen, nicht störenden Abweichungen gilt § 17 FAQA.

[Zur Produktionsübersicht](../README.md)

**MIAU.**
