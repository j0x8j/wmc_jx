# CSS-Flexbox

Flexbox ordnet die direkten Kindelemente eines Containers in einer
**Reihe oder Spalte** an. Der Container verteilt dabei Größe und Platz;
einzelne Elemente können mit Eigenschaften wie `margin`, `align-self` oder
`flex` zusätzlich beeinflusst werden.

## Container und Items

```css
.leiste {
    display: flex;
}
```

`display: flex` gehört an den Container, nicht an die einzelnen Elemente.
Nur die **direkten Kinder** werden zu Flex-Items.

Der Browser unterscheidet zwischen:

- **Hauptachse:** Richtung der Anordnung
- **Querachse:** dazu senkrecht

Bei `flex-direction: row` ist die Hauptachse waagrecht und die Querachse
senkrecht. Bei `column` sind beide Achsen vertauscht.

## Wichtige Container-Eigenschaften


| Eigenschaft              | Wirkung                                           |
| ------------------------ | ------------------------------------------------- |
| `flex-direction: row`    | Elemente nebeneinander (Standard)                 |
| `flex-direction: column` | Elemente untereinander                            |
| `flex-wrap: wrap`        | Elemente umbrechen in neue Zeilen                 |
| `justify-content`        | Platz entlang der Hauptachse verteilen            |
| `align-items`            | Elemente entlang der Querachse ausrichten         |
| `align-content`          | mehrere Zeilen innerhalb des Containers verteilen |
| `gap: 1rem`              | Abstand zwischen Items, aber nicht zum Rand       |

`justify-content: space-between` verteilt den Platz zwischen den Elementen,
ohne Platz am Rand. `gap` ist für gleichmäßige Abstände zwischen den Items
geeignet.

`align-items: stretch` ist der Standard. Dadurch werden Flex-Items auf einer
Zeile gleich hoch, auch wenn ihre Inhalte unterschiedlich lang sind. Dazu ist
keine feste `height` nötig.

```css
.leiste {
    display: flex;
    align-items: center;
    gap: 1rem;
}
```

## Richtung und Umbruch

```css
.streifen {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
}
```

Mit `flex-direction: column` wird `flex-basis` zur **Höhe**. Bei `row` meint
`flex-basis` die **Breite**.

Die Kurzschreibweise für Richtung und Umbruch lautet:

```css
flex-flow: row wrap;
```

## Wachstum, Schrumpfung und Wunschgröße

Jedes Item kann drei Werte kombinieren:

```css
flex: grow shrink basis;
```

Häufige Formen:

```css
flex: 1;          /* 1 1 0%: gleichmäßig wachsen */
flex: none;       /* 0 0 auto: nicht wachsen oder schrumpfen */
flex: 1 1 14rem;  /* Wunschbreite 14rem, danach wachsen/schrumpfen */
```

`flex-grow` bestimmt das Wachstum bei überschüssigem Platz,
`flex-shrink` das Schrumpfen bei knappem Platz und `flex-basis` die
Ausgangsgröße.

Wenn ein Item wegen seines Inhalts nicht schrumpfen soll, kann
`min-width: 0` helfen.

## Einzelne Items beeinflussen

Ein einzelnes Element lässt sich mit `align-self` anders ausrichten:

```css
.karte:nth-child(2) {
    align-self: flex-start;
}
```

Mit einem Automatik-Rand kann freier Platz gezielt verbraucht werden:

```css
.links {
    margin-left: auto;
}
```

Dadurch rutscht die Navigation im Raum nach rechts. `margin: auto` auf beiden
Seiten kann ein Item in einem Container waagrecht und senkrecht zentrieren.

`order` ändert nur die visuelle Reihenfolge. Die Reihenfolge im HTML und beim
Durchtabben bleibt unverändert. Darum soll die inhaltliche Reihenfolge direkt
im HTML korrekt sein.

## Produktkarten als Spalten

Eine Karte kann selbst ein Flex-Container sein:

```css
.karte {
    flex: 1 1 14rem;
    display: flex;
    flex-direction: column;
}

.preis {
    margin-top: auto;
}
```

Die Karte erhält eine Wunschbreite von 14rem und wächst gleichmäßig. Der Preis
wird mithilfe von `margin-top: auto` unabhängig von der Länge der Beschreibung
am unteren Kartenrand gehalten.

## Responsive Layout

Mit einer Media Query lässt sich das Layout bei schmalen Bildschirmen ändern:

```css
@media (max-width: 700px) {
    .leiste {
        flex-wrap: wrap;
    }

    .hero {
        flex-direction: column;
    }
}
```

Produktstreifen können zusätzlich mit `flex-wrap: wrap` umbrechen.

## Häufige Fehler

- `justify-content` wirkt auf der Hauptachse, nicht automatisch senkrecht.
- `align-items` wirkt auf der Querachse.
- `flex-direction: column` vertauscht die beiden Achsen.
- `flex-wrap` fehlt, deshalb bleiben Items in einer einzigen Reihe.
- `height: 100%` ersetzt keine Flex-Ausrichtung.
- `gap` und `margin` an allen Kindern zusammen ergeben doppelte Abstände.
- `order` darf nicht verwendet werden, um falsche HTML-Reihenfolge zu
  korrigieren, weil Tastatur und Screenreader dem HTML folgen.

## Quelle

Die Zusammenfassung basiert auf der **Lektion KM3-05 · Flexbox**:

- Unterrichtseinheit: [Lektion KM3-05-Flexbox](https://github.com/georgernstgraf/GRG-WMC/blob/main/unterricht/KM3-05-flexbox/lesson.html)
- Aufgabe: ***siehe `aufgabe.md` bzw. `abgabe.md`***
