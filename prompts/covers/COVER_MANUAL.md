
## **1. Chat – Art Direction**

Anhängen:

- `COVER_PROMPT_GENERATOR.md`
- `VISUAL_CANON.md`
- `COVER_TEMPLATE.md`

Die musikalischen Style-Tags aus `music/retro_synth_wave.md` setzt du in den Input-Bereich des Prompt-Generators ein. Verwende dafür eine Kopie, damit unsere allgemeine Vorlage erhalten bleibt.

Deine Auftragsanweisung:

````text
Bitte entwickle anhand des beigefügten Cover Prompt Generators, des visuellen Kanons und der musikalischen Style-Tags einen eigenständigen englischsprachigen Bildprompt für Retro-Synth-Wave.

Nutze das Cover-Template als flexible Strukturvorlage. Lass ausreichend künstlerischen Spielraum und priorisiere die emotionale Identität der Musik.

Erstelle ausschließlich den Bildprompt als Markdown-Dokument. Generiere noch kein Bild.
````

Das Ergebnis speicherst du unter `prompts/covers/retro_synth_wave.md`.

## **2. Chat – Bildproduktion**

Anhängen:

- Den neu entstandenen Bildprompt.
- `VISUAL_CANON.md`

**Keine historischen Bilder, keine alten Cover-Prompts.**

````text
Bitte generiere ein eigenständiges Albumcover auf Grundlage des beigefügten Bildprompts und des visuellen Kanons.

Die musikalische Stimmung und die künstlerische Wirkung stehen im Vordergrund. Nutze den gestalterischen Freiraum des Prompts.

Bitte rendere jetzt das Bild.
````

Ich würde zunächst **zweimal unabhängig rendern**, möglichst in zwei frischen Chats mit denselben Dokumenten. Wenn eines der Bilder überzeugt, reicht das vollkommen.

Ein drittes Rendering ist kein Pflichtprogramm. § 17 der FAQA-Richtlinien ist zu beachten. 😉

## **3. Wo kommen die Bilder hin?**

Hier würde ich die bereits bestehende Verzeichnisstruktur beibehalten und Prompts und Bilder getrennt speichern.

&#x20;**public-repo/**

&#x20;**prompts/**

&#x20;music/

&#x20;covers/

&#x20;retro_synth_wave.md

&#x20;**styles/**

&#x20;covers/

&#x20;retro_synth_wave.webp

Das endgültig freigegebene Cover

&#x20;**private-repo/**

&#x20;renders_archive/

&#x20;retro_synth_wave/

&#x20;render-01.png

&#x20;render-02.png

So bleiben die unbearbeiteten Masterbilder und die alternativen Renderings in deinem privaten Produktionsarchiv. Öffentlich erscheint nur das ausgewählte Cover.

## **4. Unser Experiment**

Besonders spannend finde ich, dass wir jetzt erstmals unseren **Cover Prompt Generator wirklich erproben**. Wir wissen noch nicht, welche Szene er für Retro-Synth-Wave entwickeln wird.

Vielleicht sitzen wir wieder an einer Küstenstraße. Vielleicht entsteht aber eine völlig andere, ebenso überzeugende Achtzigerjahre-Welt.

Genau diese Überraschung wollen wir zulassen.

**Der CFDO erteilt den Produktionsauftrag, aber führt nicht persönlich jede Pfote.**

MIAU. 🐾