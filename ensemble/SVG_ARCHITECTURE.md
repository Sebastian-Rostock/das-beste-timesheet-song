# CATS — SVG-Architektur

*Modulare musikalische Welten und interaktive Dramaturgie — v7.8*

Status: Arbeitsentwurf; Prototypen bis 04.1 erprobt, Integration ins Repository und weitere Tests ausstehend.

## 1. Zweck

Ein zusammengehöriges, schrittweise erweiterbares Ensemble statt einer Reihe vollständiger Albumcover schaffen. Jedes Kätzchen bringt eine individuelle Musikwelt mit. Aufmerksamkeit lässt diese Welt wachsen.

## 2. Asset-Architektur

Jedes Genre stellt einen eigenen rechteckigen Hintergrund, eine freigestellte Figur und optional eigenständige LET'S GO!- und AGAIN?-Expressionen bereit. Requisiten sind optionale Bühnenelemente; Kostüme dienen in erster Linie der Backstage-Galerie. Ein gemeinsamer Projekttitel verbindet das Ensemble. Genrenamen können als barrierefreie Beschriftung zur Verfügung stehen, ohne die Bildkunst zu dominieren.

Hintergrundmaster sind randfüllend, besitzen seitliche Reserven und enthalten keine fest integrierten Grenzen oder Nachbargenres. Perspektive, Beleuchtung und Bodenebene müssen mit der Figur vereinbar sein. Das anfängliche Hochformat 4:5 ist ein Gestaltungsexperiment, keine feste Anforderung.

## 3. Dynamische Grenzen

Für harte Grenzen SVG-Clip-Pfade, für weiche Grenzen Masken mit Verläufen verwenden. Die Positionen der Grenzen in gemeinsamen Bühnenkoordinaten definieren; benachbarte Welten folgen derselben Grenzgeometrie. Eine anfängliche Neigung von ungefähr 15 Grad zur Vertikalen ist optional und anpassbar. Die äußere Bühne beschneiden. Bildseitenverhältnisse wahren; bei der Expansion mehr Umgebung sichtbar machen, statt Bilder zu verzerren.

Bei weichen Übergängen benachbarte Welten überlappen lassen und komplementäre Deckkraftgewichte oder eine deckende Grundebene verwenden, um unbeabsichtigte dunkle Säume zu vermeiden. Eine gemeinsame Grundfläche kann bewusst atmosphärische Zwischenräume unterstützen. Zwei unabhängig ausgeblendete Ebenen ergeben nicht automatisch eine nahtlose Überblendung.

Optionale Übergangsebenen (Neon, Nebel, Staub) können einzelne Welten unterstützen. Paarweise gestaltete Übergangsassets sind eine Ausnahme, keine Voraussetzung für das Hinzufügen oder Umordnen von Genres.

## 4. Fokus-Choreografie

Im neutralen Zustand teilen alle Welten die Bühne. Bei Maus- oder Tastaturfokus kann die gewählte Welt expandieren, während sich die benachbarten Grenzen gemeinsam bewegen. Die Figur darf an Größe, Kontrast oder Präsenz gewinnen; die übrigen treten zurück, ohne ihre Identität zu verlieren. Die Gesamtabmessungen der Bühne bleiben stabil. Ohren, Schwänze und Requisiten nicht unbeabsichtigt beschneiden.

Figur und Hintergrund erhalten bei der erprobten Kamerabewegung dieselbe Transformation. Der Bildanker der Bodenebene und der Kontaktpunkt der Figur werden auf denselben Bühnenpunkt abgebildet (Ground Lock). Der Zoom verändert die Welt relativ zu diesem Punkt, nicht die Figur unabhängig vom Boden.

LET'S GO! erscheint als triumphierende Expression; AGAIN? kann kurz darauf als humorvolle Erkenntnis der Wiederkehr folgen. Beide werden unabhängig positioniert und animiert. Die Einblendungen beginnen nach Abschluss der Platzschaffung. Timing, Bewegung und Skalierung sind zu erprobende künstlerische Parameter, keine festen Standards. Bei Fokuswechsel ausstehende Animationen abbrechen.

Die gestalterischen Grundlagen sind in den [Corporate Design Guidelines](../docs/CORPORATE_DESIGN_GUIDELINES.md) geregelt.

## 5. Schrittweise Erweiterung

Ein Genre-Manifest oder eine gleichwertige Datenstruktur mit stabilen Kennungen, Asset-Pfaden, barrierefreien Namen, optionalen Expression-Pfaden und Kompositionsparametern verwenden. Bühnenpositionen und Grenzen aus der geordneten Sammlung ableiten, nicht aus fest programmierten Nachbarpaaren. Das Hinzufügen eines Genres darf keine erneute Erzeugung vorhandener Hintergründe erfordern. Bei vielen Genres oder schmalen Bildschirmen eine scrollbare oder seitenweise Darstellung erwägen, statt alle Kätzchen unbegrenzt zu verkleinern.

## 6. Asset-Bereitstellung

Unveränderte Master erhalten und optimierte Publikationsableitungen exportieren. WebP mit Alpha verwenden, wo erforderlich; Abmessungen nach Messung der maximalen Darstellungsgröße einschließlich Fokus und Pixeldichte des Geräts wählen. SVG für funktionale Typografie, Masken, Effekte und Piktogramme einsetzen. Lichtsäume, Kompression und Ladeleistung auf der tatsächlichen Bühne prüfen.

Beispielhafte Verzeichnisstruktur (an das vorhandene Repository anzupassen):

```text
assets/
  characters/
  backgrounds/
  typography/
  props/
  transitions/   # optional
```

## 7. Interaktion und Bereitstellung

Tastaturfokus, Mauszeiger und Touch-Auswahl mit gleichwertigem Zugang zu den musikalischen Welten unterstützen. Eine klare Möglichkeit zum Aufheben der Auswahl vorsehen; Fokusreihenfolge logisch und sichtbar halten. Aussagekräftige barrierefreie Bezeichnungen und Textalternativen für die Expressionen anbieten. `prefers-reduced-motion` berücksichtigen, indem nicht wesentliche Bewegung und Verzögerungen entfallen. Kein automatischer Audiostart.

Ein als Dokument geöffnetes eigenständiges SVG und ein in HTML eingebettetes Inline-SVG besitzen andere Fähigkeiten als ein als Bild eingebundenes SVG. Externe Rasterreferenzen und Skripte können im Bildkontext eingeschränkt sein, auch bei der README-Darstellung von Repositories. Die tatsächliche Publikationsumgebung testen. Für die README eine eigenständige statische Variante bevorzugen und bei Bedarf für das vollständige Erlebnis eine interaktive HTML-/Inline-SVG-Präsentation bereitstellen. Publikationspfade und Paketierung auf die gewählte Hosting-Umgebung abstimmen.

## 8. Integrationsprüfung

Neutrale und fokussierte Zustände, Grenzüberlappung, schmale und breite Layouts, Einfügen und Umordnen von Genres, Alphakanten, maximale Vergrößerung, Tastatur- und Touch-Interaktion, reduzierte Bewegung und statische Ersatzdarstellung prüfen. Tatsächliches Ladeverhalten prüfen. Ausstehende Prüfungen getrennt von der künstlerischen Asset-Auswahl dokumentieren.

Siehe [visueller Kanon](../prompts/VISUAL_CANON.md), [Produktionsrichtlinien](../prompts/PRODUCTION_GUIDELINES.md) und [FAQA](../prompts/FAQA_GUIDELINES.md).

**Different cats. Different worlds. Same mission. MIAU.**

## 9. Der goldene Saum (Golden Seam)

Ein optionales dekoratives Grenzsystem kann die einzelnen musikalischen Welten durch einen gemeinsamen goldenen ornamentalen Rahmen sichtbar verbinden.

- Leicht geneigte, organisch geschwungene Grenzen.
- Warme Champagnergold-Töne mit zurückhaltenden ornamentalen Highlights und Glitzerpunkten.
- Ein gemeinsamer geometrischer Pfad für beide benachbarten Bildmasken und das sichtbare Ornament.
- Synchronisierte Bewegung von Masken und Ornament beim Figurenfokus.
- Dezente, optionale Lichtanimation.
- Genreunabhängige visuelle Identität.
- Keine zusätzlichen Abhängigkeiten zwischen einzelnen Hintergrundassets.

Der Golden Seam wurde in den Ensemble-Prototypen erprobt und ist keine verbindliche Produktionsanforderung. Seine Implementierung erfordert keine Änderung vorhandener Hintergrundmaster.

*Die musikalischen Welten dürfen sich unterscheiden. Jedes Meisterwerk verdient einen goldenen Rahmen.*

## 10. Konfiguration von Musikwelt, Assets und Bewegung

**Status: Entwurf eines Konfigurationsschemas, noch keine verbindliche Schnittstelle.**

Die Prototypen 04 und 04.1 zeigen, dass Figuren, Hintergründe und Schriftzüge individuelle Parameter benötigen. In 04.1 liegen die meisten dieser Werte bereits zentral in `CAST` des SVG-Generators; andere sind noch im CSS oder in der Geometrielogik festgelegt.

Ziel ist eine genreunabhängige Implementierung, in der neue Welten möglichst nur durch Daten und Assets ergänzt werden. Ein separates `stage-config.json` je Musikwelt ist eine mögliche spätere Organisation. Dateipfad, Schema und Defaultwerte sind noch zu erproben.

| Bereich | Kandidaten für Parameter |
|---|---|
| Musikwelt | Genre-ID, Reihenfolge, zugänglicher Name, Asset-Pfade, neutrale und fokussierte Bühnenbreite |
| Kamera | Bodenanker, neutrale, minimale und maximale Skalierung, seitliche Position, Dauer, Bewegungsverlauf |
| Hintergrund | Quellgröße, Bildausschnitt, Grundskalierung, Helligkeit und Unschärfe im Hintergrundzustand |
| Figur | Kontaktpunkt in Bildkoordinaten, Grundskalierung, Bühnenposition, Aura, Kontaktschatten |
| Schriftzug (je Asset) | Position, Breite, Animationsanker, Lichtsaum oder Schatten, Verzögerung, Dauer, Bewegungsverlauf und Gestik |
| Licht- und Schatteneffekt | Farbe, Deckkraft, Weichzeichnung, Saumbreite, gegebenenfalls Versatz |

Ankerpunkte der Quelldateien und Bühnenpositionen sind verschiedene Größen. Normalisierte Quellkoordinaten (0 bis 1) sind ein möglicher Ansatz. Skalierungen sind dimensionslose Faktoren; Zeiten benötigen eine eindeutige Einheit, vorzugsweise Millisekunden. Kamera und Figuren-/Hintergrundanker müssen gemeinsam den Ground Lock gewährleisten.

Fokus-Choreografie und Kontrasteffekte werden individuell pro Stil beziehungsweise Asset konfiguriert; die gemeinsame Zustandslogik bleibt generisch. Die Bewegungsprofile für Deutschpunk und Dreamy sind zunächst Hypothesen und keine freigegebenen Zahlenwerte.

### Technische Umsetzung

- `data-*`-Attribute am SVG stellen geometrische und logische Parameter für JavaScript bereit.
- CSS Custom Properties (`--...`) steuern visuelle Werte und Animationsparameter; SVG-Filter werden pro Asset konfiguriert.
- Der Generator leitet diese Werte aus einer zentralen Konfiguration ab. Sie werden nicht zusätzlich im CSS und JavaScript als genrespezifische Konstanten gepflegt.
- Erweiterte CSS-`attr()`-Funktionalität ist als spätere Option denkbar; die aktuelle Architektur soll von ihr nicht abhängig sein.
- Lichtsäume und Schatten folgen der Alpha-Silhouette und verändern die Originalbilddateien nicht. Filter außerhalb der nativen Bildskalierung unterstützen eine nachvollziehbare Effektgröße.

In Prototyp 04.1 wurden eine goldene Figuren-Aura, ein heller Lichtsaum für Arabian Trap AGAIN? und getrennte Kontrasteffekte pro Schriftzug umgesetzt. Größenverhältnisse, Timing und Ground Lock blieben unverändert. Die statischen Ansichten und Geometrietests wurden geprüft; interaktive Browserwirkung und Performance bleiben zu untersuchen.

Das Konfigurationsschema wird erst stabilisiert, nachdem weitere musikalische Welten die tatsächlichen Anforderungen sichtbar gemacht haben.

### Vorrang deklarativer Inszenierung

Bühnengeometrie, visuelle Zustände und Animationsparameter sollen soweit möglich zur Generierungszeit bestimmt und deklarativ durch SVG und CSS beschrieben werden.

JavaScript dient primär der Zustandsverwaltung und der Verarbeitung von Interaktionen. Laufzeitberechnungen sind auf jene Aufgaben zu beschränken, die eine dynamische Berechnung tatsächlich erfordern.

### Interaktive gestalterische Parametrierbarkeit
Gestaltungsrelevante Parameter sollen im erzeugten SVG möglichst als verständlich benannte und unmittelbar wirksame CSS-Variablen verfügbar sein. Ihre Veränderung während der visuellen Begutachtung soll ohne erneute Generierung möglich sein. Freigegebene Werte werden anschließend in die maßgebliche Konfiguration übernommen.

### Grundsatz der räumlichen Bühnenintegrität

Jede musikalische Welt bildet einen eigenständigen visuellen und räumlichen Gestaltungsbereich. Figuren, Requisiten, Typografie und atmosphärische Effekte unterliegen grundsätzlich dessen gemeinsamer Begrenzung.

Die Erweiterungsrichtung einer Musikwelt ist Bestandteil ihrer individuellen Inszenierung. Die räumliche Orientierung des Betrachters und die Kontinuität der Darstellung sind dabei zu bewahren.

## 11. Ausblick – mehrere Spielebenen, Licht und zeitliche Requisitenregie

Noch nicht implementierte Gestaltungsoptionen aus der Hintergrundauswahl vom 26. Dezember 2026:

- Requisiten-Instanz und Asset-Datei als unterscheidbare Konzepte: derselbe Gegenstand kann an verschiedenen Bühnenpositionen und in verschiedenen Musikwelt-Kontexten erscheinen. Deklarative Zustände können Vorbereitung, Aufführung, Umbau und Überbleibsel beschreiben; eine feste zeitliche Reihenfolge oder Speicherung über Sitzungen hinweg ist nicht festgelegt.
- Vorderbühne und hinteres Podest (Deutschpunk), bei Bedarf weitere Ebenen oder Chor-Empore (Symphonic Epic Pop): Boden-/Kontaktanker, Skalierung, Bodenschatten und Überdeckung pro Ebene prüfen. Eine Balustrade kann bei Bedarf als separate Vordergrundmaske dienen. Gemeinsame Kameratransformation und Ground Lock beibehalten.
- Gerichtete, getrennt parametrierbare Aura und Konturbeleuchtung: zwei unabhängige alpha-basierte Effektgruppen mit gerichteten Masken/Verläufen und bei Bedarf leicht versetzten Silhouetten. Stärke, Richtung, Farbe und gegebenenfalls zeitlicher Verlauf können pro Szene eingestellt werden. Die vorhandenen Lichtsäume der Figur sind Ausgangspunkt, nicht pauschal zu verstärken.
- Vorhandene Architektur und Konfigurationsfelder bleiben unverändert, bis die tatsächlichen Anforderungen in weiteren Kompositionsstudien geprüft sind. Die vorstehenden Punkte sind Designoptionen, keine zugesagten technischen Funktionen.

## 12. Regiepult, gemeinsamer Konfigurationsvertrag und Lichtregie

**Stand 30. Dezember 2026: private Entwicklungsprototypen; gemeinsame Schnittstelle und zusätzliche Regiefunktionen noch offen.**

Ensemble-Prototyp 06 enthält die erste gemeinsame Bühnenprobe aller elf Darsteller mit den ausgewählten Hintergründen und Expressionen. Die Grundbühne bleibt ohne separate Props. Das eigenständige Regiepult 01 bildet dagegen eine Geometriestudie mit JSON-Import und -Export: globale Rahmen-/Figurenhöhen, individueller CENTER-Ausschnitt, Fußlinie, Figurenhöhe, Hintergrunddeckung und Seitenreserve. Die Studie vergleicht CENTER, EVEN und LEFT/RIGHT, zeigt Geometriekonflikte und prüft rechteckige Masken als Näherung. Sie ist nicht die vollständige Engine und prüft noch keine Animationen, tatsächlichen geneigten Masken oder Requisiteneffekte.

### Gemeinsames Datenmodell als nächster Schritt

Das Regiepult soll in Richtung eines Editors für die SVG-Engine weiterentwickelt werden. Ein gemeinsamer deklarativer Konfigurationsvertrag soll kreative Eingabewerte eindeutig beschreiben, sie live in einer Vorschau wirksam werden lassen und als JSON für den Ensemble-Generator oder – bei geeigneter Einbindung – unmittelbar für die SVG-Bühne bereitstellen. Die bisherigen Eingabewerte der Geometriestudie sind ein Ausgangspunkt; ihre Übernahme in die Engine muss erst geprüft werden.

| Regieebene | Mögliche Editor-Funktionen |
|---|---|
| Ensemble | Reihenfolge der Musikwelten ändern; weiche Farbübergänge und kontrastreiche dramaturgische Abfolgen vergleichen |
| Geometrie | Globale und genrespezifische Rahmen, Kamera, Figurenposition, Größe und Bodenanker; Fehler bzw. unzulässige Kombinationen sichtbar machen |
| Requisiten | Vorhandene Assets auswählen; Position, Größe, Ebenen, ggf. Spiegelung und Sichtbarkeit je Regiezustand erproben |
| Licht | Oberfläche, Saum, Aura, Lichtausrichtung und Schatten unabhängig abstimmen |
| Typografie und Bewegung | Vorhandene Expressionen, Positionen, Timing und Gestik im jeweiligen Bühnenzustand prüfen |

Die Oberfläche sollte möglichst dieselbe Kompositionslogik verwenden wie der Export. Abgeleitete Transformationswerte und Effektparameter nicht als zweite, konkurrierende Regiekonfiguration pflegen. Die gemeinsame Konfiguration, Migration der vorhandenen Geometriedaten, Validierung und visuelle Regressionstests sind noch Gegenstand der nächsten Entwicklungsrunde. Keine endgültige Reihenfolge ist festgelegt.

### Licht auf der Oberfläche einer Requisite

Neben der separaten Kontur- und Aura-Regie soll eine 2D-Oberflächenbeleuchtung untersucht werden. Denkbar sind maskierte Farbüberlagerungen oder sanfte gerichtete Verläufe, auf die vorhandene Alphasilhouette begrenzt, sowie Änderungen von Helligkeit und Farbwirkung. Saum, Aura, Eigenlicht, Lichtwurf auf benachbarte Flächen und Kontakt- bzw. Bodenschatten sind davon getrennte Effekte. Die Lichtsäule aus Neon-Synth-Wave ist eine mögliche sichtbare Lichtquelle; neutraler beleuchtete Gitarren und Verstärker aus Deutschpunk bieten Raum für unterschiedlich gefärbtes Bühnenlicht.

Eine SVG-Filterkette kann vorhandene Farben und Helligkeitsverteilungen beeinflussen, aber keine verdeckte 3D-Geometrie rekonstruieren oder eingebrannte Reflexe physikalisch korrekt neu berechnen. Lichtseite, Material, Alpha-Kanten, Farberhalt und Performance müssen an konkreten Assets erprobt werden. Die Masterbilder bleiben unverändert. Kein Asset muss allein aufgrund seiner Auswahl in die SVG-Bühne montiert werden.

[Zur Dokumentation](../docs/README.md) · [Zum Theater](../backstage/README.md)
