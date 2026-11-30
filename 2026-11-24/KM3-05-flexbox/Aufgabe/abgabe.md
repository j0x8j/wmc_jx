# Aufgabe von 2026-11-24

`Jetzt Du!` von KM3-05 Flexbox

#### 1. Vorhersage: welche Leiste entsteht?

Wo stehen die drei Elemente?

┌─────────────────────────────────────┐
│ Kopfleiste                          │
│ ┌─────┐       ┌────┐       ┌──────┐ │
│ │Logo │       │Nav │       │Button│ │
│ └─────┘       └────┘       └──────┘ │
└─────────────────────────────────────┘
Alle Items haben den gleichen Abstand. Items am anfang und Ende stehem am Rand.

Was bewirkt `margin-left: auto` am Button zusätzlich zu `space-between` — und was passiert, wenn du die Zeile mit dem `margin-left` löschst?

`margin-left: auto` schiebt das Element nach rechts bzw. nimmt den ganzen platz von links auf, wobei `space-between` kein Platz mehr hat die Items aufzuteilen. Wenn `margin-left` gelöscht wird passiert optisch gar nichts, da der Button am Ende ist und durch `space-between` ans Rand getrieben wird.

#### 2. Vorhersage: wie breit wird welche Karte?

Ein Streifen ist 600 px breit, `gap: 15px`. Drei Karten haben `flex: 1 1 90px`. Rechne die Breite jeder Karte aus, bevor du es baust. Danach änderst du die mittlere Karte auf `flex: 2 1 90px` und rechnest noch einmal.

Breite gesamt:
600px - 15px*2 = 570px übrig

Breite von den Karten:
90px * 3 = 270px

Restliche Breite:
570px - 270px = 300px

Aufgrund von `flex: 1` wird die restliche Breite gleichmäßig aufgeteilt. Dies bedeutet das jede Karte 190px breit ist.

#### 3 · Bauen: der Merch-Stand

***siehe `index.html` & `style.css`***
