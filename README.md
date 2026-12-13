# GFL Grafikpakete

Grafikpakete für **GFL Teamchef 3D** auf [germanformulaleague.com](https://germanformulaleague.com/teamchef/).
Das Spiel lädt die Dateien einmalig in den Browser-Speicher. Die Website selbst bleibt dadurch klein.

| Ordner | Inhalt |
|---|---|
| `melbourne/v1/` | Strecke Melbourne: Geometrie (`geo/`), Texturen (`tex/m`, `tex/h`), Licht (`licht/m`, `licht/h`), Paketlisten `manifest_m.json` (Mittel) und `manifest_h.json` (Hoch) |
| `autos/v1/` | Fahrzeuge im GFLM-Format, umlackierbar |
| `lib/` | three.js r128 (MIT-Lizenz) |

## Quellen und Lizenzen

### Strecke und Umgebung
- Streckenverlauf: [TUM Racetrack Database](https://github.com/TUMFTM/racetrack-database), LGPL-3.0
- Umgebung (Gelände, Gebäude, See, Wege): Daten © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), ODbL 1.0
- Texturen und Bäume: [Poly Haven](https://polyhaven.com), CC0

### Fahrzeuge (alle CC BY 4.0)
Alle Modelle wurden verändert: Innenraum und unsichtbare Teile entfernt, Geometrie vereinfacht, Texturen und Logos entfernt, neu eingefärbt und ins GFLM-Format umgewandelt. Die bearbeiteten Fassungen stehen ebenfalls unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

| Datei | Original | Autor |
|---|---|---|
| `f1.bin` | [2022-2025 Formula 1 car](https://sketchfab.com/3d-models/3c052943c5744675bee3a2950a728b17) | Granty231 |
| `gt3_p.bin` | [2024 Porsche 992 GT3 R](https://sketchfab.com/3d-models/b76c9b2ae2d548c3869426eac4ab8a19) | Tyler_Dave |
| `gt3_a.bin` | [2020 Audi R8 LMS Evo](https://sketchfab.com/3d-models/2fc189e4e2594af89d7f8d5e1c290513) | Tyler_Dave |
| `gt3_m.bin` | [2020 Mercedes-AMG GT3 Evo (C190)](https://sketchfab.com/3d-models/146766480dc348dbb95ec03c1bf33d0d) | supercarmodels |
| `gt4_p.bin` | [2020 Porsche 718 Cayman GT4 Rigged](https://sketchfab.com/3d-models/e424cc4c21c7424aaa18b5aa9cdba277) | zrautomotive |
| `gt4_a.bin` | [2017 Audi R8 LMS GT4](https://sketchfab.com/3d-models/496b09029e594ae4a4848ab4eb5f0a31) | tangwang920 |
| `gt4_m.bin` | [Mercedes Benz AMG GT](https://sketchfab.com/3d-models/661dcab94455463784651a3ebc63cfb9) | carvalhoyan |

Marken- und Modellnamen gehören ihren jeweiligen Inhabern und stehen hier nur zur Quellenangabe. Im Spiel werden keine Markennamen oder Logos verwendet. Die GFL ist mit keinem der Hersteller verbunden.

### Eigene Inhalte
Streckenmöbel, Bandenwerbung (GFL), Lichtberechnung und das GFLM-Format: German Formula League.
