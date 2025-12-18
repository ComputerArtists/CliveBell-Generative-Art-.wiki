Welcome to the CliveBell-Generative-Art- wiki!
# Generative Art – Flowing Blobs

Ein elegantes und organisches Generative-Art-Projekt in **Processing**, das fließende, lebendige Formen erzeugt, die sich durch Perlin-Noise sanft verändern. Inspiriert von natürlichen Bewegungen wie Wasser, Rauch oder Zellstrukturen.

## Features
- Organische, fließende Formen basierend auf Perlin-Noise
- Sanfte Farbverläufe mit lebendigen Pastelltönen
- Interaktive Steuerung (Maus oder Tastatur)
- Automatische Farb- und Geschwindigkeitsänderungen über Zeit
- Export als hochauflösendes Video oder Bildreihe möglich
- Vollständig anpassbar (Parameter für Noise, Geschwindigkeit, Farben etc.)

## Demo
Du kannst die Skizze direkt in der Processing IDE ausführen oder online über den p5.js Editor testen (Portierung verfügbar).

## Installation
1. **Processing installieren**  
   Lade die neueste Version von https://processing.org/download herunter.

2. **Skizze öffnen**  
   - Kopiere den gesamten Ordner in deinen Processing-Sketch-Ordner  
   - Oder lade das Repository herunter und öffne `flowing_blobs.pde`

3. **Starten**  
   Drücke den Play-Button in der Processing IDE – und genieße die Show!

## Steuerung
| Taste/Maus          | Funktion                              |
|---------------------|---------------------------------------|
| `Space`             | Farbschema zufällig ändern            |
| `R`                 | Zurücksetzen auf Startzustand         |
| `S`                 | Aktuellen Frame als PNG speichern     |
| `V`                 | Videoaufzeichnung starten/stoppen     |
| `Mausklick`         | Neue „Blobs“ an der Klickposition     |
| `Mausrad`           | Zoom (optional)                       |

## Anpassung
Alle wichtigen Parameter sind oben in der Datei definiert:

```java
float noiseScale = 0.005;      // Größe der Noise-Details
float timeSpeed = 0.001;       // Geschwindigkeit der Veränderung
int blobCount = 12;            // Anzahl der Blobs
float maxRadius = 300;         // Maximaler Radius

Generative Kunst:

[Generative Kunst - Wikipedia](https://de.wikipedia.org/wiki/Generative_Kunst)

[Was ist Generative Kunst? | art meets science](https://art-meets-science.io/was-ist-generative-kunst/)

[Generative Kunst und ihre Vorfahren - ReVue](https://www.re-vue.org/beitrag/theorie-bernd-stiegler-generative-kunst-und-ihre-vorfahren)

Generative Strukturen:

[KI-generierte Bilder – Ist das Kunst oder kann das weg? - ULB : Dok](https://ulb-dok.uibk.ac.at/ulbtirolhs/download/pdf/11231563)

[Anna Havemann Tom Srocke, Niklas Dün](https://tom-srocke.de/wp/wp-content/uploads/2012/06/080603_theorie_referat_generatives_design.pdf)

[Generative KI-Modelle - BSI](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/KI/Generative_KI-Modelle.pdf?__blob=publicationFile&v=7)

Perlin-Noise:

[Perlin Noise - Robert Bruce](https://www.robertjamesbruce.com/lectures/cs116b/cs116b_lecture_week_13-perlin_noise.pdf)

[CMSC 425: Lecture 14 Procedural Generation: Perlin Noise](https://www.cs.umd.edu/class/fall2019/cmsc425/handouts/lect14-perlin.pdf)

[Simplex noise demystified - CGVR](https://cgvr.cs.uni-bremen.de/teaching/cg_literatur/simplexnoise.pdf)

Processing:

[PROCESSING](https://www.medien.ifi.lmu.de/lehre/ws1920/eipnf/materials/sitzung_5.pdf)

[Inhalt - TU Wien Informatics eduLAB](https://edulab.ifs.tuwien.ac.at/wp-content/uploads/2022/03/Skript_Processing.pdf)

[Processing](https://home.cs.colorado.edu/~kena/classes/5448/s11/presentations/csci5448_presentation.pdf)

Examples in Processing:

[Art for Computer Scientists: Processing as an open-source ... - e-space](https://e-space.mmu.ac.uk/628911/7/177_Woolley_EVA21.pdf)

[Processing: Creative Coding and Computational Art](http://www.hrenatoh.net/curso/processing/processing_creative_coding.pdf)

[Generative Art: A Practical Guide Using Processing - UCSB MAT](https://www.mat.ucsb.edu/~g.legrady/academic/courses/20f594/txt/generativeArt2.pdf)