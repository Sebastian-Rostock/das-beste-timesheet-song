# Technische Bestandsaufnahme

*Archivstand: 25. Dezember 2026, 22:40 Uhr. Die Bestandszahlen beziehen sich auf das eingereichte Archiv vor diesem Dokumentationsnachtrag.*

## Bestand und Integrität

- 258 Dateien, darunter 108 Markdown-Dokumente, 67 WebP-Bilder, 35 MP3-Dateien, 17 SVG-Dateien, 12 JSON-Dateien sowie 14 TXT-Dateien.
- 32 reguläre Musikversionen aus elf Genres (83:56 Minuten) und drei historische Prototypen (2:02 Minuten).
- Alle 67 WebP-Dateien vollständig mit Pillow lesbar; alle 17 SVG-Dateien syntaktisch als XML und alle 12 JSON-Dateien als JSON lesbar.
- Alle elf kanonisch benannten Figuren in `assets/characters/` und ihre Produktionsprompts in `prompts/characters/` vorhanden.
- Die neun neu ausgewählten Figuren liegen als 1122 × 1402 Pixel große RGBA-Dateien vor. Arabian Trap: 1178 × 1335; Retro-Synth-Wave: 1024 × 1536. Alle elf besitzen einen Alphakanal.
- Die lokalen Dateiziele der Markdown-Links und der HTML-Verweise in Markdown-Dokumenten sind vorhanden. Abschnittsanker, externe Links und Browserdarstellung wurden nicht vollständig geprüft.
- Keine Videodatei im geprüften Archiv. Private Rendering-Alternativen sind nicht Bestandteil dieser Prüfung.

## Audiodateien

Alle 35 MP3-Dateien lassen sich mit FFmpeg vollständig decodieren. Sie sind mit 48 kHz Abtastrate und zwei Kanälen gespeichert. Die eingebetteten Felder `prompt` und `workflow` enthalten jeweils lesbares JSON und dokumentieren die ComfyUI-Produktionskonfiguration. Die Metadaten verweisen auf die folgenden Modelldateien:

- `acestep_v1.5_turbo.safetensors`
- `ace_1.5_vae.safetensors`
- `qwen_0.6b_ace15.safetensors`
- `qwen_1.7b_ace15.safetensors`

Die Modelldateien selbst sind nicht enthalten. Die Dateinamen belegen keine konkreten Modell-Hashes oder die individuelle Zuordnung sämtlicher Seeds zu Batch-Ausgaben. Eine erneute Generierung wurde nicht durchgeführt.

### Messwerte

FFmpeg EBU R128: integrierte Lautheit (LUFS), geschätzter True Peak (dBTP), Laufzeit auf Sekunden gerundet. Die Messwerte beschreiben die gespeicherten MP3-Dateien, nicht die ursprünglichen unkomprimierten Renderings.

| Datei | Dauer | LUFS | Peak (dBTP) |
|---|---:|---:|---:|
| [arabian_trap_1.mp3](../audio/arabian_trap_1.mp3) | 2:25 | -11.6 | +0.6 |
| [arabian_trap_2.mp3](../audio/arabian_trap_2.mp3) | 2:21 | -12.0 | +0.3 |
| [cinematic_pop_1.mp3](../audio/cinematic_pop_1.mp3) | 2:09 | -11.7 | -0.6 |
| [cinematic_pop_2.mp3](../audio/cinematic_pop_2.mp3) | 2:24 | -11.6 | -0.1 |
| [cyber_tribal_1.mp3](../audio/cyber_tribal_1.mp3) | 2:06 | -12.0 | +0.2 |
| [cyber_tribal_2.mp3](../audio/cyber_tribal_2.mp3) | 2:09 | -12.2 | -0.4 |
| [desert_dream_pop_1.mp3](../audio/desert_dream_pop_1.mp3) | 2:30 | -11.6 | +0.4 |
| [desert_dream_pop_2.mp3](../audio/desert_dream_pop_2.mp3) | 2:52 | -12.2 | +0.2 |
| [desert_dream_pop_3.mp3](../audio/desert_dream_pop_3.mp3) | 2:50 | -11.8 | +0.6 |
| [desert_dream_pop_4.mp3](../audio/desert_dream_pop_4.mp3) | 2:16 | -11.9 | +0.2 |
| [deutschpop_rock_1.mp3](../audio/deutschpop_rock_1.mp3) | 3:04 | -11.1 | +0.4 |
| [deutschpop_rock_2.mp3](../audio/deutschpop_rock_2.mp3) | 3:28 | -11.4 | +0.9 |
| [deutschpop_rock_3.mp3](../audio/deutschpop_rock_3.mp3) | 2:50 | -11.5 | +0.2 |
| [deutschpunk_1.mp3](../audio/deutschpunk_1.mp3) | 2:12 | -11.3 | +0.8 |
| [deutschpunk_2.mp3](../audio/deutschpunk_2.mp3) | 2:11 | -11.5 | -0.0 |
| [dreamy_electropop_1.mp3](../audio/dreamy_electropop_1.mp3) | 3:29 | -12.4 | +0.3 |
| [dreamy_electropop_2.mp3](../audio/dreamy_electropop_2.mp3) | 3:29 | -12.3 | +0.6 |
| [lazrpop_1.mp3](../audio/lazrpop_1.mp3) | 2:14 | -11.6 | -0.0 |
| [lazrpop_2.mp3](../audio/lazrpop_2.mp3) | 2:04 | -12.1 | -0.2 |
| [lazrpop_3.mp3](../audio/lazrpop_3.mp3) | 2:14 | -11.6 | +0.4 |
| [lazrpop_4.mp3](../audio/lazrpop_4.mp3) | 2:12 | -11.7 | -0.3 |
| [neon_synth_wave_1.mp3](../audio/neon_synth_wave_1.mp3) | 2:10 | -11.9 | +0.5 |
| [neon_synth_wave_2.mp3](../audio/neon_synth_wave_2.mp3) | 2:16 | -12.0 | +0.8 |
| [neon_synth_wave_3.mp3](../audio/neon_synth_wave_3.mp3) | 2:16 | -11.7 | +1.1 |
| [prototyp_1.mp3](../audio/prototyp_1.mp3) | 0:47 | -12.0 | +0.6 |
| [prototyp_2.mp3](../audio/prototyp_2.mp3) | 0:40 | -11.4 | -0.1 |
| [prototyp_3.mp3](../audio/prototyp_3.mp3) | 0:35 | -11.6 | +0.0 |
| [retro_synth_wave_1.mp3](../audio/retro_synth_wave_1.mp3) | 2:14 | -11.8 | +0.5 |
| [retro_synth_wave_2.mp3](../audio/retro_synth_wave_2.mp3) | 2:16 | -11.8 | +0.5 |
| [retro_synth_wave_3.mp3](../audio/retro_synth_wave_3.mp3) | 2:14 | -11.9 | +0.7 |
| [retro_synth_wave_4.mp3](../audio/retro_synth_wave_4.mp3) | 2:20 | -12.1 | -0.8 |
| [symphonic_epic_pop_1.mp3](../audio/symphonic_epic_pop_1.mp3) | 3:42 | -11.5 | +0.1 |
| [symphonic_epic_pop_2.mp3](../audio/symphonic_epic_pop_2.mp3) | 3:49 | -11.9 | +0.2 |
| [symphonic_epic_pop_3.mp3](../audio/symphonic_epic_pop_3.mp3) | 3:27 | -11.7 | -0.6 |
| [symphonic_epic_pop_4.mp3](../audio/symphonic_epic_pop_4.mp3) | 3:42 | -11.4 | +0.3 |

Die integrierte Lautheit liegt zwischen −12,4 und −11,1 LUFS; die Spitzenwerte zwischen −0,8 und +1,1 dBTP. Bei 24 Dateien liegt der gemessene True Peak über 0 dBTP. Das ist bei MP3-Decodierung möglich und kein Nachweis hörbarer Verzerrungen. Vor einem finalen Medienexport kann ausreichender Spitzenpegel-Spielraum geprüft werden. Die Originaldateien bleiben unverändert.

## Prüfgrenzen

Die technische Prüfung ersetzt weder die persönliche Höranalyse noch FAQA-Freigaben, Rechteklärung, visuelle Detailprüfung oder einen Live-Test der interaktiven SVG-Bühne. Style-Tags dokumentieren Produktionsvorgaben; die Hörnotizen auf den [Musikseiten](../styles/README.md) beschreiben die klangliche Realisierung. Die technische Messung bestätigt nicht die wahrgenommenen Stimmen, Übergänge oder einzelnen Instrumente.

[Zur Entwicklungsdokumentation](README.md) · [Zum Hauptprojekt](../README.md)

## Nachtrag – Archivstand 28. Dezember 2026, 02:00 Uhr

Das neue Arbeitsarchiv enthält absichtlich keine Audiodateien. Alle elf Hauptkostüme, Figuren, Hintergründe und je zwei typografische Expressionen sind als WebP vorhanden; die zugehörigen genrespezifischen Bildprompts sind abgelegt. Im Requisitenfundus liegen sieben WebP-Dateien: eine Retro-Synth-Wave-Smartcard und sechs Arabian-Trap-Assets (vier Requisitentypen). Die bisherigen Audio-Messwerte oben bleiben historische Messwerte vom 25. Dezember; es wurde keine erneute Audioprüfung durchgeführt.

## Fortschreibung der Requisitenauswahl – 28. Dezember 2026

Das aktualisierte Arbeitsarchiv vom 28. Dezember 2026, 20:40 Uhr, enthält alle 38 ausgewählten WebP-Requisiten. Die folgenden Zahlen wurden direkt am bereitgestellten Archiv überprüft.

| Musikwelt | Requisitentypen | Ausgewählte Einzelassets |
|---|---:|---:|
| Retro-Synth-Wave | 1 | 1 |
| Arabian Trap | 5 | 8 |
| Cyber-Tribal | 4 | 5 |
| Cinematic Pop | 6 | 9 |
| Desert Dream Pop | 5 | 6 |
| Deutschpop-Rock | 6 | 9 |
| **Summe** | **27** | **38** |

Die Varianten sind auf den [Backstage-Seiten](../backstage/README.md) mit ihren Originalnummern oder den älteren kanonischen Dateinamen dokumentiert. Die neuen PNG-Renderings entstanden als freigestellte Assets; die WebP-Konvertierung und Ablage erfolgten laut Projektinhaber lokal. Alle 38 Requisiten-WebP-Dateien konnten vollständig mit Pillow decodiert werden. Sie besitzen einen Alphakanal mit tatsächlich transparenten Pixeln. Alle 38 Bilddateien sind in den Backstage-Genreseiten verlinkt; auch die zugehörigen ausgewählten Bildprompts und Regievorgaben sind im Archiv vorhanden. Die technische Prüfung ersetzt keine künstlerische Abnahme, Prüfung der Instrumentenmechanik oder Live-Prüfung der GitHub-Pages-Darstellung. Das Archiv enthält keine Audiodateien; die historischen Audiodaten bleiben unverändert.

[Zur Dokumentation](README.md)

## Abschluss der ersten Fundusrunde – Archivstand 30. Dezember 2026, 01:17 Uhr

Das aktuelle öffentliche Arbeitsarchiv enthält alle 70 ausgewählten Requisiten-WebP-Dateien der elf realisierten Musikwelten. Die bisherigen 38 Dateien werden durch 32 weitere Einzelassets ergänzt.

| Musikwelt | Requisitentypen | Ausgewählte Einzelassets |
|---|---:|---:|
| Retro-Synth-Wave | 1 | 1 |
| Arabian Trap | 5 | 8 |
| Cyber-Tribal | 4 | 5 |
| Cinematic Pop | 6 | 9 |
| Desert Dream Pop | 5 | 6 |
| Deutschpop-Rock | 6 | 9 |
| Deutschpunk | 5 | 5 |
| Dreamy Electropop | 6 | 6 |
| Lazrpop | 7 | 7 |
| Neon-Synth-Wave | 6 | 7 |
| Symphonic Epic Pop | 6 | 7 |
| **Summe** | **57** | **70** |

Alle 70 Requisiten-WebP-Dateien wurden mit Pillow vollständig decodiert; alle besitzen einen Alphakanal mit tatsächlich transparenten Pixeln. Die 32 neuen Originalnamen stimmen mit den Auswahlentscheidungen überein. Sämtliche zugehörigen Regievorgaben und ausgewählten Bildpromptfamilien sind vorhanden. In den [Backstage-Galerien](../backstage/README.md) sind die 70 Requisiten samt Produktionsverweisen dokumentiert. Die Zählung bezieht sich auf Typen innerhalb der jeweiligen Musikwelt, nicht auf 57 weltweit einzigartige Designs. Keine erneute Audio-Messung, keine technische Montagefreigabe oder Live-Abnahme in GitHub Pages.

[Zur Dokumentation](README.md)
