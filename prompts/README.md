# Bildprompts & Produktionsvorlagen

Die vollständigen Cover-Prompts werden als eigenständige Markdown-Dokumente entwickelt. Sie übersetzen die musikalische Identität in eine eigenständige Bildidee. Banner-Assets, Kostüme und Requisiten werden bei Bedarf separat produziert und für die SVG-Bühne bzw. Backstage-Galerie wiederverwendet. Die freigegebenen Bilddateien liegen unter assets/, Albumcover und Thumbnails weiterhin unter styles/.

Die Richtlinien und Manuals erklären den Ablauf auf Deutsch; die genrebezogenen Bild- und Musikprompts sowie der englische Cover-Prompt-Generator bleiben auf Englisch. Die vorhandenen deutschsprachigen Render-Queries bleiben als Operatoranweisungen erhalten. Ein konkretes englisches Prompt-Feld kann unverändert aus einem Generator übernommen werden.

## Grundlagen

| Dokument | Aufgabe |
|---|---|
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

## Nächste Render-Runde – Ganzkörperfiguren

Für die neun weiteren künstlerisch ausgewählten Cover liegen die englischen Figurenprompts vor. In einem frischen Bild-Chat jeweils den ausgewählten Cover-Master, den verlinkten Figurenprompt und den [visuellen Kanon](VISUAL_CANON.md) anhängen. Dann [Figuren-Render-Auftrag](render-queries/characters.txt) senden. Gemäß [Figurenhandbuch](characters/CHARACTER_MANUAL.md) auswählen und freigeben. Die sichtbaren Merkmale des Masters haben Vorrang; kreative Ergänzungen für Schuhe/untere Kleidung sind ausdrücklich als Vorschlag gekennzeichnet.

| Musikwelt | Cover-Variante | Figur | Regie, Requisiten und weitere Assets |
|---|---|---|---|
| Deutschpop-Rock | 2-1 | [Render-Prompt](characters/deutschpop_rock.md) | [Backstage](../backstage/deutschpop_rock.md) |
| Deutschpunk | 1-1 | [Render-Prompt](characters/deutschpunk.md) | [Backstage](../backstage/deutschpunk.md) |
| Dreamy Electropop | 2-1a | [Render-Prompt](characters/dreamy_electropop.md) | [Backstage](../backstage/dreamy_electropop.md) |
| Lazrpop | 2-1 | [Render-Prompt](characters/lazrpop.md) | [Backstage](../backstage/lazrpop.md) |
| Neon-Synth-Wave | 1-2 | [Render-Prompt](characters/neon_synth_wave.md) | [Backstage](../backstage/neon_synth_wave.md) |
| Desert Dream Pop | 1-2 | [Render-Prompt](characters/desert_dream_pop.md) | [Backstage](../backstage/desert_dream_pop.md) |
| Cyber-Tribal | 1-2 | [Render-Prompt](characters/cyber_tribal.md) | [Backstage](../backstage/cyber_tribal.md) |
| Cinematic Pop | 1-2 | [Render-Prompt](characters/cinematic_pop.md) | [Backstage](../backstage/cinematic_pop.md) |
| Symphonic Epic Pop | 1-1 | [Render-Prompt](characters/symphonic_epic_pop.md) | [Backstage](../backstage/symphonic_epic_pop.md) |

Nach der Figurenauswahl folgen detaillierte Kostüm-, Requisiten-, Hintergrund- und Typografie-Prompts auf Grundlage der freigegebenen Referenzen. Die Backstage-Seiten enthalten dafür bereits die Regie. Große szenische Objekte, Chor und Orchester sind zunächst Optionen, keine neuen verpflichtenden Engine-Typen.

Arabian Trap und Retro-Synth-Wave besitzen bereits ihre modularen Bildwelten. [Historische Cover-Prompts](covers/historical/README.md) sind getrennt von den aktiven Produktionsreferenzen erhalten.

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
