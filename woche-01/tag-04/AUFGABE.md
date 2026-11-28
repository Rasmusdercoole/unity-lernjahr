# Tag 04 – Zahlenraten (dein erstes Spiel!)

> **Kurs dazu:** Code Monkey C#-Kurs, das Video zu *Loops*.
> Erst lesen, dann Video, dann Mission.

---

## 1. Verstehen

### Warum Schleifen?
Ohne Schleife müsstest du für 10 Rateversuche 10-mal denselben Code schreiben. Eine Schleife sagt: **„Mach das nochmal.“**

### `while` = „Solange …, wiederhole“
```csharp
int munition = 3;

while (munition > 0)
{
    Console.WriteLine("Peng!");
    munition--;   // eins weniger
}
Console.WriteLine("Leer!");
```
So läuft das ab:
1. Frage: `munition > 0`? (3 > 0 → ja) → Block läuft, munition wird 2
2. Frage nochmal (2 > 0 → ja) → Block, munition wird 1
3. Frage nochmal (1 > 0 → ja) → Block, munition wird 0
4. Frage nochmal (0 > 0 → **nein**) → raus aus der Schleife → „Leer!“

**Nimm `while`, wenn du nicht weißt, wie oft.** (Wie oft rät der Spieler? Keine Ahnung!)

### Endlosschleife: der Klassiker
```csharp
while (munition > 0)
{
    Console.WriteLine("Peng!");
    // munition-- vergessen → die Bedingung bleibt für immer wahr
}
```
Wenn dein Programm hängt, ist es fast immer das. Abbrechen mit **Strg + C**.

### `for` = „Genau X-mal“
```csharp
for (int i = 1; i <= 5; i++)
{
    Console.WriteLine($"Runde {i}");
}
```
Die drei Teile in `( )`: **Start** (`i = 1`); **solange** (`i <= 5`); **danach jedes Mal** (`i++`).
**Nimm `for`, wenn du die Anzahl vorher kennst.**

### Zufall
```csharp
Random zufall = new Random();
int wurf = zufall.Next(1, 7);   // 1 bis 6. Die obere Zahl ist NICHT dabei!
```

---

## 2. Probier aus
1. Lass die `for`-Schleife rückwärts von 10 bis 1 zählen.
2. Bau absichtlich eine Endlosschleife und brich sie mit Strg + C ab.
3. Würfle 10-mal mit `Next(1, 7)`. Kommt jemals eine 7?

---

## 3. Mission
Der PC denkt sich eine Zahl von 1–100 aus. Du rätst, er sagt „höher“ oder „tiefer“, bis du sie hast.
```
Rate: 50
Höher!
Rate: 75
Tiefer!
...
Geschafft in 7 Versuchen!
```

## 4. Fertig, wenn …
- [ ] Das Spiel läuft, bis die Zahl erraten ist
- [ ] Die Versuche werden gezählt
- [ ] Du kannst ohne Nachschauen erklären:
  - Wann nimmst du `while`, wann `for`?
  - Warum hängt ein Programm bei einer Endlosschleife?
  - Warum ist bei `Next(1, 101)` die 100 dabei, aber die 101 nicht?
- [ ] Commit + Push

## Bonus 🔥
- Schwierigkeitsstufen: leicht 1–10, mittel 1–100, schwer 1–1000
- Max. 10 Versuche, dann `GAME OVER – die Zahl war 42`
