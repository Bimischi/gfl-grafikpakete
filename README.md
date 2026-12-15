# GFL Grafikpakete

Grafikpakete für **GFL Teamchef 3D** auf [germanformulaleague.com](https://germanformulaleague.com/teamchef/).
Das Spiel lädt die Dateien einmalig in den Browser-Speicher. Die Website selbst bleibt dadurch klein.

| Ordner | Inhalt |
|---|---|
| `melbourne/v1/` | Strecke Melbourne: Geometrie (`geo/`), Texturen (`tex/m`, `tex/h`), Licht (`licht/m`, `licht/h`), Paketlisten `manifest_m.json` (Mittel) und `manifest_h.json` (Hoch) |
| `monza/v1/` | Strecke Monza, gleicher Aufbau wie Melbourne |
| `spa/v1/` | Strecke Spa-Francorchamps, gleicher Aufbau, zusätzlich Höhenraster `geo/hoehe.bin` (int16 in cm, 4-m-Raster) |
| `zandvoort/v1/` | Strecke Zandvoort, gleicher Aufbau wie Spa (mit Höhenraster) |
| `autos/v1/` | Fahrzeuge im GFLM-Format, umlackierbar |
| `lib/` | three.js r128 (MIT-Lizenz) |

## Quellen und Lizenzen

### Strecke und Umgebung
- Streckenverlauf: [TUM Racetrack Database](https://github.com/TUMFTM/racetrack-database), LGPL-3.0 (Melbourne, Monza)
- Streckenverlauf Spa und Zandvoort: Daten © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), ODbL 1.0
- Umgebung (Gelände, Gebäude, See, Wege): Daten © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), ODbL 1.0
- Gelände Spa und Zandvoort: Copernicus DEM GLO-30, © DLR e.V. 2010–2014 und © Airbus Defence and Space GmbH 2014–2018, bereitgestellt im Rahmen von COPERNICUS durch die Europäische Union und die ESA
- Texturen und Bäume: [Poly Haven](https://polyhaven.com), CC0

### Fahrzeuge (alle CC BY 4.0)
Die Dateien unter `extra/` werden erst geladen, wenn ein Auto im Rennen oder in der Garage gebraucht wird. Alle Modelle wurden verändert: Innenraum und unsichtbare Teile entfernt, Geometrie vereinfacht, Texturen und Logos entfernt, neu eingefärbt und ins GFLM-Format umgewandelt. Die bearbeiteten Fassungen stehen ebenfalls unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

| Datei | Original | Autor |
|---|---|---|
| `f1.bin` | [2022-2025 Formula 1 car](https://sketchfab.com/3d-models/3c052943c5744675bee3a2950a728b17) | Granty231 |
| `gt3_p.bin` | [2024 Porsche 992 GT3 R](https://sketchfab.com/3d-models/b76c9b2ae2d548c3869426eac4ab8a19) | Tyler_Dave |
| `gt3_a.bin` | [2020 Audi R8 LMS Evo](https://sketchfab.com/3d-models/2fc189e4e2594af89d7f8d5e1c290513) | Tyler_Dave |
| `gt3_m.bin` | [2020 Mercedes-AMG GT3 Evo (C190)](https://sketchfab.com/3d-models/146766480dc348dbb95ec03c1bf33d0d) | supercarmodels |
| `gt4_p.bin` | [2020 Porsche 718 Cayman GT4 Rigged](https://sketchfab.com/3d-models/e424cc4c21c7424aaa18b5aa9cdba277) | zrautomotive |
| `gt4_m.bin` | [Mercedes Benz AMG GT](https://sketchfab.com/3d-models/661dcab94455463784651a3ebc63cfb9) | carvalhoyan |
| `extra/sc.bin` | [2021 Aston Martin Vantage F1 Safety Car](https://sketchfab.com/3d-models/7536711b006a425ba1125931c3fde75d) | sohyalebret |
| `extra/sc_sls.bin` | [Mercedes SLS Safety Car](https://sketchfab.com/3d-models/1c7ce092d4e4410dab3d7d02dc87a6a2) | Tyler_Dave (nach MattDoesBlender) |
| `extra/gt3_bmw.bin` | [BMW M4 GT3](https://sketchfab.com/3d-models/cb6ce32d23e549a289dcc264008abcda) | sohyalebret |
| `extra/gt3_f296.bin` | [2025 Ferrari 296 GT3](https://sketchfab.com/3d-models/b2dcbf78f04a4e108321f7cdfc2a5c44) | Tyler_Dave |
| `extra/gt3_hur.bin` | [Lamborghini Huracan GT3 High Quality](https://sketchfab.com/3d-models/d2a1be8146854f7786a59f58bdba0f1a) | takeoverteam |
| `extra/gt3_mus.bin` | [2024 Ford Mustang GT3](https://sketchfab.com/3d-models/d2b7823f48f147e99e857ee825d089cc) | sohyalebret |
| `extra/gt3_vet.bin` | [Corvette C8R GT3-TF Sport](https://sketchfab.com/3d-models/4f351ff764c74a398e15b648c3b7928c) | toddeppe (nach MattDoesBlender) |
| `extra/gt4_bmw.bin` | [2025 BMW M4 GT4 Evo](https://sketchfab.com/3d-models/a2d8c9f47a2f4e2aa462755e2f8c1222) | Bmws_Lost_Proxy |
| `extra/f4.bin` | [2020 Tatuus FT-60](https://sketchfab.com/3d-models/41c932d44ed94b1cb19100580e440aba) | Tyler_Dave |
| `extra/f3.bin` | [Dallara F312](https://sketchfab.com/3d-models/1a02aa15442b4e369d05158d36f88d68) | MattDoesBlender |
| `extra/f2.bin` | [F2 Car New Concept](https://sketchfab.com/3d-models/c6cb75f9d702490d9e3d720d2fb202d9) | abuhossain844 |
| `extra/hy_9x8.bin` | [2024 Peugeot 9X8 EVO](https://sketchfab.com/3d-models/b3efbf3a774c4411983e630d764c8cea) | sohyalebret |
| `extra/hy_r18u.bin` | [2011 Audi R18 Ultra](https://sketchfab.com/3d-models/d217fc83b3ab42d582dd5ddc42eb50fa) | Tyler_Dave |
| `extra/lmp2.bin` | [Oreca 07](https://sketchfab.com/3d-models/ed6f37270587494d9758522f74ad74f8) | MattDoesBlender |
| `extra/lmp3.bin` | [ELMS Ligier LMP3 #17](https://sketchfab.com/3d-models/81648171d88f4eda9b46c5cc5e6bd084) | LMP12 |

Marken- und Modellnamen gehören ihren jeweiligen Inhabern und stehen hier nur zur Quellenangabe. Im Spiel tragen die Autos ihre Modellnamen nur zur Bezeichnung, Logos werden nicht verwendet. Die GFL ist mit keinem der Hersteller verbunden.

### Eigene Inhalte
Streckenmöbel, Bandenwerbung (GFL), Lichtberechnung und das GFLM-Format: German Formula League.
