# Flight-Simulator

Ein browserbasierter NYC-Flugsimulator von Zhenwei und Felix.

[Live-Demo](https://lzwdev.github.io/Flight-Simulator/) · [Quellcode](https://github.com/lzwdev/Flight-Simulator)

![Vorschau des Flight-Simulators](Preview.png)

## Über das Projekt

Flight-Simulator ist eine interaktive, vollständig im Browser laufende Flug-Simulation. Das Projekt enthält einen Airbus A380 und eine Boeing 777, mehrere Startmöglichkeiten rund um New York sowie eine eigene Übersichtskarte.

Die Anwendung wird über eine einzelne `index.html` bereitgestellt und benötigt keine Installation oder einen Build-Schritt.

## Funktionen

- Auswahl zwischen Airbus A380 und Boeing 777
- Starts von JFK Piste 31L oder LaGuardia Piste 04
- Direkte Starts in der Luft auf zwei unterschiedlichen Höhen
- Flugsteuerung mit Tastatur und Touchsteuerung
- Fahrwerk, Klappen, Bremsen und Luftbremse
- Mehrere Kameraperspektiven
- HUD mit Kurs, Geschwindigkeit, Höhe und Sink-/Steigrate
- Kreisrunde Navigationskarte und Navigationshilfen
- Startmischungs- und Flugmenü
- Responsive Gestaltung für Desktop und mobile Geräte
- Pause- und Tonsteuerung

## Steuerung

| Taste | Aktion |
| --- | --- |
| `W` / `S` | Nase runter / hoch |
| `A` / `D` | Rollen |
| `Q` / `E` | Seitenruder |
| `Shift` / `Strg` | Schub erhöhen / reduzieren |
| `G` | Fahrwerk ein-/ausfahren |
| `Z` / `X` | Klappen |
| `B` | Bremse |
| `Leertaste` | Luftbremse |
| `C` oder `1`–`7` | Kamera wechseln |
| `P` | Pause |
| `M` | Ton ein-/ausschalten |

## Technologien

- HTML5
- CSS
- JavaScript
- [Three.js r128](https://threejs.org/)
- Canvas-Elemente für Karte und Anzeige

## Nutzung

### Variante 1: Direkt im Browser

Die Datei `index.html` herunterladen oder klonen und anschließend in einem modernen Browser öffnen.

```bash
git clone https://github.com/lzwdev/Flight-Simulator.git
cd Flight-Simulator
```

### Variante 2: GitHub Pages

Die veröffentlichte Live-Version ist erreichbar unter:

<https://lzwdev.github.io/Flight-Simulator/>

## Projektstruktur

```text
.
├── index.html    # Anwendung, 3D-Szene und Simulatorlogik
├── Preview.png   # Vorschau-Bild
├── README.md     # Projektdokumentation
└── LICENSE       # MIT-Lizenz
```

## Hinweise

- Die Karte von New York ist eine handgebaute Annäherung und keine navigationsgenaue Karte.
- Das Flugzeugmodell des A380 stammt von Blend Swap #87811 und ist unter CC BY-SA 3.0 als nicht kommerzielle Fan-Art gekennzeichnet.
- Die Boeing-777-Datei wurde vom Nutzer bereitgestellt.

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](LICENSE).
