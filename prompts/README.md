# Bildprompts & Produktionsvorlagen

Die vollständigen Cover-Prompts werden als eigenständige Markdown-Dokumente entwickelt. Sie übersetzen die musikalische Identität in eine eigenständige Bildidee. Banner-Assets, Kostüme und Requisiten werden bei Bedarf separat produziert und für die SVG-Bühne bzw. Backstage-Galerie wiederverwendet. Die freigegebenen Bilddateien liegen unter assets/, Albumcover und Thumbnails weiterhin unter styles/.

Die Richtlinien und Manuals erklären den Ablauf auf Deutsch; die genrebezogenen Bild- und Musikprompts sowie der englische Cover-Prompt-Generator bleiben auf Englisch. Die vorhandenen deutschsprachigen Render-Queries bleiben als Operatoranweisungen erhalten. Ein konkretes englisches Prompt-Feld kann unverändert aus einem Generator übernommen werden.

## Grundlagen

| Dokument | Aufgabe |
|---|---|
| [Musikprompts](music/README.md) | Style-Tags der musikalischen Varianten und historische Experimente |
| [Visueller Kanon](VISUAL_CANON.md) | Gemeinsame CATS-Identität, semi-realistisches cinematic CGI und künstlerische Freiheit |
| [Produktionsrichtlinien](PRODUCTION_GUIDELINES.md) | Ablauf, Referenzhygiene, Versionierung und Freigabe |
| [FAQA-Richtlinien](FAQA_GUIDELINES.md) | Künstlerische und technische Qualitätssicherung mit größtmöglicher Ernsthaftigkeit |
| [Cover Prompt Generator](COVER_PROMPT_GENERATOR.md) | Musikalische Style-Tags in einen eigenständigen Bildprompt übersetzen |
| [Cover-Template](COVER_TEMPLATE.md) | Optionale Struktur für den neuen Cover-Prompt |
| [Asset-Prüfprotokoll](ASSET_REVIEW_TEMPLATE.md) | Abnahme und Dokumentation der jeweiligen Produktionsstufe |
| [SVG-Architektur](../ensemble/SVG_ARCHITECTURE.md) | Modulare Bühne, Stilgrenzen, Fokus und Interaktion |

## Der Produktionsprozess

### Phase A – Creative Production

1. Musikalische Style-Tags und gegebenenfalls besondere emotionale oder erzählerische Absichten sammeln.
2. Aus dem Cover Prompt Generator und dem Visual Canon einen neuen, eigenständigen englischen Cover-Prompt entwickeln.
3. In einem frischen privaten Render-Chat ohne historische Bildreferenzen vorzugsweise zwei unabhängige Renderings erstellen.
4. Das emotional überzeugendere Motiv auswählen und gemäß FAQA freigeben.

**Emotional Fidelity over Visual Fidelity.** Die Musik soll spürbar sein, bevor das Bild im Detail betrachtet wird.

### Phase B – Modular Production

Der neu freigegebene Cover-Master ist die verbindliche Designreferenz für die zugehörigen Assets. Erst jetzt werden Charakter, Kostüm und Requisiten im Detail definiert. Kulissen werden als eigenständige musikalische Welten entwickelt; ihre Grenzen entstehen im SVG. Genrespezifische Typografie vermittelt die individuelle Stimme des Kätzchens durch separat animierbare Expressionen. Nur benötigte modulare Assets werden produziert.

## Manuals und Operatoren

Die Manuals beschreiben den Ablauf, die Eingabeparameter und die Ablageorte. Für jeden Asset-Typ gibt es einen Art-Direction-Auftrag zur Erstellung der Bildspezifikation und einen separaten Render-Auftrag. Die TXT-Dateien liegen unter render-queries/; die daraus entstandenen genrespezifischen Bildprompts bleiben eigenständige Markdown-Dokumente.

| Asset-Typ | Manual | Art Direction | Bildproduktion |
|---|---|---|---|
| Cover | [Manual](covers/COVER_MANUAL.md) | [Generator-Auftrag](render-queries/cover-generation.txt) | [Render-Auftrag](render-queries/covers.txt) |
| Charakter | [Manual](characters/CHARACTER_MANUAL.md) | [Generator-Auftrag](render-queries/character-generation.txt) | [Render-Auftrag](render-queries/characters.txt) |
| Kostüm | [Manual](costumes/COSTUME_MANUAL.md) | [Generator-Auftrag](render-queries/costume-generation.txt) | [Render-Auftrag](render-queries/costumes.txt) |
| Requisite | [Manual](props/PROP_MANUAL.md) | [Generator-Auftrag](render-queries/prop-generation.txt) | [Render-Auftrag](render-queries/props.txt) |
| Hintergrund | [Manual](backgrounds/BACKGROUND_MANUAL.md) | [Generator-Auftrag](render-queries/background-generation.txt) | [Render-Auftrag](render-queries/backgrounds.txt) |
| Typografie | [Manual](typography/TYPOGRAPHY_MANUAL.md) | [Generator-Auftrag](render-queries/typography-generation.txt) | [LET'S GO!](render-queries/typography-lets_go.txt) · [AGAIN?](render-queries/typography-again.txt) |

## Figurenproduktion – künstlerische Auswahl abgeschlossen

Die neun neuen Ganzkörperfiguren und ihre Produktionsprompts sind unter den kanonischen Dateinamen abgelegt. Die [Ensemble-Galerie](../backstage/README.md) dokumentiert die getrennten Cover- und Figurenentscheidungen. Die jeweilige Backstage-Seite hält Kostümdetails, Varianten und Requisitenregie fest.

## Produktionsrunde – Kostümfundus, Requisiten und Typografie

Alle elf Bühnenbilder sind laut Projektinhaber künstlerisch ausgewählt; die [Auswahlnotizen](../docs/STAGE_SELECTION_20261226.md) dokumentieren die abschließende Runde. Alle elf Hauptkostüme und beide typografischen Expressionen je Genre liegen ebenfalls vor. Die individuellen Hörnotizen stehen auf den Musikseiten. Die erste Requisitenrunde ist inzwischen für alle elf Genres abgeschlossen: 70 ausgewählte Einzelassets samt Regievorgaben und verwendeten Bildprompts. Weitere Requisitenregie erfolgt bei Bedarf anhand von Cover, Figur, Bühne, Musikseite, Style-Tags, Hörnotizen und vorhandenem Fundus.

1. Vorhandene Requisiten und Regievorschläge prüfen; Wiederverwendung oder gezielte Neuproduktion entscheiden.
2. Pro ausgewähltem Gegenstand die Regievorgabe als `...-direction.txt` vorbereiten, ihren Inhalt an die Generator-Chatnachricht anhängen und den erzeugten englischsprachigen Bildprompt als `<genre-id>-<asset-id>.md` nach [Prop Manual](props/PROP_MANUAL.md) ablegen. Die Backstage-Seite entsprechend fortschreiben.
3. Requisiten in der Regel mit zwei Promptfamilien und zwei unabhängigen Renderings pro Prompt erkunden. Die nummerierten Originale und Auswahlbegründungen bleiben nachvollziehbar; der [Requisitenfundus](../backstage/README.md) zeigt die ausgewählten Varianten. Die abgelegten typografischen Expressionen und Kostüme bei Bedarf in der Montage prüfen. Die 2×2-Kostümexploration ist im [Costume Manual](costumes/COSTUME_MANUAL.md) beschrieben.
4. Künstlerische Auswahl, Referenzfreigabe, technische Prüfung und Publikation weiterhin getrennt behandeln.

Alternative Garderoben, Zweitbesetzungen und große Bühnenobjekte bleiben Möglichkeiten, keine Renderquote. Die vorhandene technische SVG-Architektur bleibt unverändert. [Historische Cover-Prompts](covers/historical/README.md) bleiben getrennt von den aktiven Produktionsreferenzen erhalten.

## Retro-Synth-Wave – Referenzimplementierung

Retro-Synth-Wave war die erste veröffentlichte musikalische Version und dient als Pilot für die neue private Produktionslinie und die modulare SVG-Bühne.

| Zweck | Stand / Dokument |
|---|---|
| Historische Cover-Prompts | Entwicklungsdokumentation, keine aktiven Referenzen |
| [Neuer Cover-Prompt](covers/retro_synth_wave.md) | Neues Cover künstlerisch ausgewählt |
| [Character Asset](characters/retro_synth_wave.md) | Künstlerisch ausgewählt |
| [Wardrobe Asset](costumes/retro_synth_wave.md) | Künstlerisch ausgewählt |
| [Typography](typography/retro_synth_wave.md) | Beide Expressionen künstlerisch ausgewählt; AGAIN? mit neuer cyanfarbener Gestaltung |
| [Prop Asset](props/retro_synth_wave.md) | Künstlerisch ausgewählt |
| [Background Asset](backgrounds/retro_synth_wave.md) | Künstlerisch ausgewählt |

Die Übersicht dokumentiert die bisherigen künstlerischen Entscheidungen, nicht den Abschluss sämtlicher technischer Prüfungen oder Nutzungsfreigaben. Referenz- und Publikationsfreigaben sind gemäß FAQA separat zu dokumentieren. Historische Dateien bleiben getrennt erhalten, soweit ihre Verwendung geklärt ist.

[Zur Musikrichtung](../styles/retro_synth_wave.md) · [Zum Backstage-Making-of](../backstage/retro_synth_wave.md) · [Zum Hauptprojekt](../README.md)

**7,8. LET'S GO!**
