# Tag 05 – Zahlenraten 2.0

> **Kurs dazu:** Code Monkey C#-Kurs, das Video zu *Arrays, Lists*.
> Erst lesen, dann Video, dann Mission.

---

## 1. Verstehen

### Problem
Du willst die Versuche **jeder Runde** speichern. Eine Variable pro Runde (`runde1`, `runde2`, …)? Du weißt ja nicht, wie viele Runden es werden.
**Lösung:** eine Kiste mit vielen Fächern.

### Array = feste Anzahl Fächer
```csharp
int[] inventar = new int[3];   // 3 Fächer, alle starten mit 0
inventar[0] = 5;               // erstes Fach (Zählen startet bei 0!)
inventar[2] = 9;               // drittes Fach
// inventar[3] = 1;            // CRASH: Fach 3 gibt's nicht (0, 1, 2)
```
Ein Array kann **nicht wachsen**. 3 Fächer bleiben 3 Fächer.

### List = wächst mit
```csharp
List<string> gegner = new List<string>();
gegner.Add("Goblin");
gegner.Add("Ork");
Console.WriteLine(gegner.Count);   // 2
Console.WriteLine(gegner[0]);      // Goblin
gegner.Sort();                     // alphabetisch / der Größe nach sortieren
```
**Faustregel:** Weißt du die Anzahl vorher → Array. Sonst → List. In Spielen nimmst du fast immer List.

### `foreach` = „für jedes Ding in der Liste“
```csharp
foreach (string g in gegner)
{
    Console.WriteLine($"Ein {g} greift an!");
}
```
Du musst nicht mitzählen, `foreach` geht automatisch alle durch.

### Schleife in Schleife
```csharp
bool nochmal = true;
while (nochmal)              // äußere Schleife: das ganze Spiel
{
    // ... eine Runde spielen (innere Schleife: Rateversuche) ...
    Console.Write("Nochmal? (j/n) ");
    nochmal = Console.ReadLine() == "j";
}
```

---

## 2. Probier aus
1. Mach ein Array mit 3 Fächern und greif auf `[3]` zu. Lies die Fehlermeldung genau.
2. Füg 5 Zahlen in eine List ein, sortier sie und gib sie mit `foreach` aus.
3. Erklär laut: Warum startet das Zählen bei 0?

---

## 3. Mission
Bau dein Zahlenraten von gestern aus:
- „Nochmal spielen? (j/n)“
- Die Versuche jeder Runde landen in einer `List<int>`
- Am Ende: alle Runden sortiert + dein Bestwert
```
Deine Runden: 4, 6, 7, 11
Bestwert: 4 Versuche
```

## 4. Fertig, wenn …
- [ ] Beliebig viele Runden spielbar
- [ ] Am Ende kommen die sortierte Liste und der Bestwert
- [ ] **Test:** Neues leeres Projekt, Tag 04 **aus dem Kopf** in unter 45 Min. nachbauen
- [ ] Du kannst ohne Nachschauen erklären:
  - Array oder List: Was ist der Unterschied?
  - Warum crasht `[3]` bei 3 Fächern?
  - Was macht `foreach`?
- [ ] Commit + Push

## Bonus 🔥
- Spielername zu jedem Score speichern (Tipp: such nach `Dictionary`)
- Durchschnitt aller Runden ausrechnen

---

**Freitag:** Schreib Claude „Check-in Woche 01“, danach ist Fun-Freitag. 🎮
