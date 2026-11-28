# Tag 03 – Entscheidungen

> **Kurs dazu:** Code Monkey C#-Kurs, die Videos zu *If* und *Switch*.
> Erst lesen, dann Video, dann Mission.

---

## 1. Verstehen

### `if` = „Wenn …, dann …“
Bis jetzt lief jede Zeile immer. Mit `if` entscheidet das Programm **selbst**, ob ein Block läuft.
```csharp
int leben = 0;

if (leben <= 0)
{
    Console.WriteLine("Game Over");
}
```
- In `( )` steht eine **Frage**, die nur `true` oder `false` sein kann.
- In `{ }` steht, was passiert, wenn die Antwort `true` ist.

### `else if` und `else` = „sonst …“
```csharp
if (leben <= 0)
{
    Console.WriteLine("Game Over");
}
else if (leben < 20)
{
    Console.WriteLine("Fast tot, heil dich!");
}
else
{
    Console.WriteLine("Alles gut");
}
```
C# prüft von **oben nach unten** und nimmt den **ersten** Treffer. Danach wird der Rest übersprungen.

### Vergleichen
| Zeichen | Bedeutung |
| --- | --- |
| `==` | ist gleich (**zwei** `=`! Ein `=` heißt „reinlegen“) |
| `!=` | ist nicht gleich |
| `<` `>` | kleiner, größer |
| `<=` `>=` | kleiner gleich, größer gleich |

### Kombinieren
```csharp
if (hatSchlüssel && türIstNah)   // && = UND: beides muss stimmen
if (istTag || hatTaschenlampe)   // || = ODER: eins reicht
if (!istTot)                     // !  = NICHT: dreht true/false um
```

### Punkte zählen
```csharp
int punkte = 0;
punkte = punkte + 1;   // nimm den alten Wert, +1, leg ihn zurück
punkte++;              // genau dasselbe, nur kürzer
```

---

## 2. Probier aus
1. Schreib `if (leben = 0)` mit **einem** `=`. Was sagt Visual Studio und warum?
2. Dreh die Reihenfolge von `if` und `else if` oben um. Was passiert bei `leben = 0`?
3. Was ist `true && false`? Und `true || false`? Erst denken, dann testen.

---

## 3. Mission
1. **Alters-Check:** „Darfst du GTA spielen?“ Ab 18 → ja, sonst → „Nein, noch X Jahre.“
2. **Mini-Quiz:** 3 Fragen (One Piece, Gaming …), am Ende `Du hast 2/3 richtig!`

## 4. Fertig, wenn …
- [ ] Alters-Check rechnet die fehlenden Jahre aus
- [ ] Das Quiz zählt richtig
- [ ] „LUFFY“, „luffy“ und „Luffy“ zählen alle als richtig (Tipp: such nach `ToLower`)
- [ ] Du kannst ohne Nachschauen erklären:
  - Unterschied `=` und `==`?
  - Warum ist die Reihenfolge bei `else if` wichtig?
  - Was ist `&&` und was ist `||`?
- [ ] Commit + Push

## Bonus 🔥
- Je nach Punktzahl kommt ein anderer Spruch am Ende.
- Bau eine Frage mit `switch` statt `if`. Schreib in `NOTIZEN.md`, wann du was nehmen würdest.
