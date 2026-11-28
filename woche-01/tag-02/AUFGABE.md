# Tag 02 – Taschenrechner

> **Kurs dazu:** Code Monkey C#-Kurs, die Videos zu *Data Types* und *Math/Operators*.
> Erst lesen, dann Video, dann Mission.

---

## 1. Verstehen

### Datentypen = welche Kiste für was?
| Typ | Was passt rein | Beispiel |
| --- | --- | --- |
| `int` | ganze Zahlen | `5`, `-3`, `1000` |
| `float` | Kommazahlen (ungenauer, Unity nutzt das!) | `1.5f` |
| `double` | Kommazahlen (genauer, Standard in C#) | `3.14` |
| `string` | Text | `"Hallo"` |
| `bool` | nur wahr oder falsch | `true`, `false` |

Achtung: Im Code ist das Komma ein **Punkt**: `3.5`, nicht `3,5`. Bei `float` kommt ein `f` dahinter: `3.5f`.

### Rechnen
```csharp
int a = 10;
int b = 3;
Console.WriteLine(a + b);   // 13
Console.WriteLine(a - b);   // 7
Console.WriteLine(a * b);   // 30
Console.WriteLine(a / b);   // 3  ← !!!
Console.WriteLine(a % b);   // 1  (Rest von 10 : 3)
```

### Die Falle: `10 / 3 = 3`?!
Wenn **beide Zahlen `int`** sind, rechnet C# auch als `int` und **schneidet die Kommastellen ab**. Es rundet nicht, es schneidet ab.
```csharp
double x = 10;
double y = 3;
Console.WriteLine(x / y);   // 3.3333333
```
**Merke:** Für Kommaergebnisse muss mindestens eine Zahl ein `double` sein.

### `%` (Modulo) = der Rest
`17 % 5 = 2`, weil 17 = 3 × 5 + **2**. In Spielen braucht man das ständig, z. B. „Ist die Zahl gerade?“ → `zahl % 2 == 0`.

### Kommazahlen einlesen
```csharp
double zahl = double.Parse(Console.ReadLine());
```
Tipp: Auf deutschem Windows erwartet `double.Parse` je nach Einstellung `3,5` statt `3.5`. Probier beides aus!

---

## 2. Probier aus
1. Was ergibt `7 / 2`? Und `7.0 / 2`? Erklär den Unterschied laut.
2. Was ergibt `20 % 6`? Rechne erst im Kopf, dann prüfen.
3. Schreib `int x = 3.5;`. Was passiert und warum?

---

## 3. Mission
Ein Rechner, der nach zwei Zahlen fragt und alle vier Ergebnisse ausgibt:
```
Erste Zahl: 7
Zweite Zahl: 2
7 + 2 = 9
7 - 2 = 5
7 * 2 = 14
7 / 2 = 3.5
```

## 4. Fertig, wenn …
- [ ] Alle 4 Rechenarten stimmen, auch mit Kommazahlen
- [ ] Du kannst ohne Nachschauen erklären:
  - Warum ist `7 / 2` als `int` gleich 3?
  - Wann nimmst du `int`, wann `double`?
  - Was macht `%`?
- [ ] Commit + Push

## Bonus 🔥
- „17 Äpfel auf 5 Leute → jeder 3, Rest 2“ mit `/` und `%`
- Teil durch 0, einmal mit `int` und einmal mit `double`. Die Ergebnisse sind unterschiedlich! Schreib in `NOTIZEN.md`, was passiert.
