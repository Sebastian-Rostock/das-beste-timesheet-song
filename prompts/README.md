# Bildprompts & Produktionsvorlagen

Die vollständigen Cover-Prompts werden als eigenständige Markdown-Dokumente entwickelt. Sie übersetzen die musikalische Identität in eine eigenständige Bildidee. Banner-Assets, Kostüme und Requisiten werden bei Bedarf separat produziert und für die SVG-Bühne bzw. Backstage-Galerie wiederverwendet.

## Grundlagen

| Dokument | Aufgabe |
|---|---|
| [Visueller Kanon](VISUAL_CANON.md) | Gemeinsame CATS-Identität, semi-realistisches cinematic CGI und künstlerische Freiheit |
| [Produktionsrichtlinien](PRODUCTION_GUIDELINES.md) | Ablauf, Referenzhygiene, Versionierung und Freigabe |
| [FAQA-Richtlinien](FAQA_GUIDELINES.md) | Künstlerische und technische Qualitätssicherung mit größtmöglicher Ernsthaftigkeit |
| [Cover Prompt Generator](COVER_PROMPT_GENERATOR.md) | Musikalische Style-Tags in einen eigenständigen Bildprompt übersetzen |
| [Cover-Template](COVER_TEMPLATE.md) | Optionale Struktur für den neuen Cover-Prompt |
| [Asset Review Template](ASSET_REVIEW_TEMPLATE.md) | Abnahme und Dokumentation der jeweiligen Produktionsstufe |
| [SVG Architecture](../SVG_ARCHITECTURE.md) | Modulare Bühne, Stilgrenzen, Fokus und Interaktion |

## Der Produktionsprozess

### Phase A – Creative Production

1. Musikalische Style-Tags und gegebenenfalls besondere emotionale oder erzählerische Absichten sammeln.
2. Aus dem Cover Prompt Generator und dem Visual Canon einen neuen, eigenständigen englischen Cover-Prompt entwickeln.
3. In einem frischen privaten Render-Chat ohne historische Bildreferenzen vorzugsweise zwei unabhängige Renderings erstellen.
4. Das emotional überzeugendere Motiv auswählen und gemäß FAQA freigeben.

**Emotional Fidelity over Visual Fidelity.** Die Musik soll spürbar sein, bevor das Bild im Detail betrachtet wird.

### Phase B – Modular Production

Der neu freigegebene Cover-Master ist die verbindliche Designreferenz für die zugehörigen Assets. Erst jetzt werden Charakter, Kostüm und Requisiten im Detail definiert. Kulissen werden als eigenständige musikalische Welten entwickelt; ihre Grenzen entstehen im SVG. Genrespezifische Typografie vermittelt die individuelle Stimme des Kätzchens durch separat animierbare Expressionen. Nur benötigte modulare Assets werden produziert.

Die Render-Queries definieren für jeden Asset-Typ die Auftragsanweisung, Anhänge, Referenz-Geltungsbereiche und das Ausgabeformat. Sie sind von den motivspezifischen Bildprompts getrennt und können im vorgesehenen Unterverzeichnis `render-queries/` geführt werden.

## Retro-Synth-Wave – Referenzimplementierung

Retro-Synth-Wave war die erste veröffentlichte musikalische Version und dient als Pilot für die neue private Produktionslinie und die modulare SVG-Bühne.

| Zweck | Stand / Dokument |
|---|---|
| Historische Cover-Prompts | Entwicklungsdokumentation, keine aktiven Referenzen |
| [Neuer Cover-Prompt](covers/retro_synth_wave.md) | Phase A: Motiv ausgewählt |
| [Character Asset](characters/retro_synth_wave.md) | Variante 1 künstlerisch ausgewählt |
| [Wardrobe Asset](costumes/retro_synth_wave.md) | Variante 1 künstlerisch ausgewählt |
| [Typography](typography/retro_synth_wave.md) | LET'S GO! Variante 2 und AGAIN? Variante 1 künstlerisch ausgewählt |
| [Prop Asset](props/retro_synth_wave.md) | Produktion noch offen |
| [Background Asset](backgrounds/retro_synth_wave.md) | Produktion noch offen |

Die Übersicht dokumentiert die bisherigen künstlerischen Entscheidungen, nicht den Abschluss sämtlicher technischer Prüfungen oder Nutzungsfreigaben. Referenz- und Publikationsfreigaben sind gemäß FAQA separat zu dokumentieren. Historische Dateien bleiben getrennt erhalten, soweit ihre Verwendung geklärt ist.

[Zur Musikrichtung](../styles/retro_synth_wave.md) · [Zum Hauptprojekt](../README.md)

**7,8. LET'S GO!**
