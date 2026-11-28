# Tag 01 – Dein erstes Programm

> **Kurs dazu:** Code Monkey „Learn C# – Beginner Complete Course“ (YouTube), Videos bis einschließlich *Variables*.
> Erst diese Datei lesen, dann das Video, dann die Mission.

---

## 1. Verstehen

### Was ist ein Programm?
Ein Programm ist eine **Liste von Befehlen**, die der Computer **von oben nach unten** abarbeitet, Zeile für Zeile. Wie ein Kochrezept: Schritt 1, dann Schritt 2, dann Schritt 3.

```csharp
Console.WriteLine("Hallo");   // Schritt 1: schreibt "Hallo"
Console.WriteLine("Welt");    // Schritt 2: schreibt "Welt"
```
- `Console` = das schwarze Fenster
- `WriteLine` = „schreib eine Zeile“
- Text steht immer in `"Anführungszeichen"`
- Jeder Befehl endet mit `;` (wie ein Punkt am Satzende)
- `//` = Kommentar, nur für dich, der Computer ignoriert es

### Was ist eine Variable?
Eine Variable ist eine **beschriftete Kiste**, in die du etwas reinlegst und später wieder rausholst.

```csharp
string haustier = "Hund";   // Kiste vom Typ "Text", Name: haustier, Inhalt: "Hund"
int beine = 4;              // Kiste vom Typ "ganze Zahl", Name: beine, Inhalt: 4
```
- `string` = Text, `int` = ganze Zahl
- Der Typ sagt, **was** in die Kiste passt. In eine `int`-Kiste passt kein Text.

### Text und Variablen mischen
```csharp
Console.WriteLine($"Mein {haustier} hat {beine} Beine.");
// Ausgabe: Mein Hund hat 4 Beine.
```
Das `$` vor dem Text erlaubt `{kistenname}`. Dort wird der Inhalt eingesetzt.

### Etwas vom Spieler einlesen
```csharp
string antwort = Console.ReadLine();   // wartet, bis du etwas tippst + Enter
```
`ReadLine` gibt **immer Text** zurück, auch wenn du `22` tippst. Für eine Zahl musst du umwandeln:
```csharp
int zahl = int.Parse(antwort);   // "22" (Text) → 22 (Zahl)
```

---

## 2. Probier aus (5 Minuten, nicht überspringen!)
1. Lösch ein `;`. Was sagt Visual Studio? (Fehlermeldungen lesen lernen!)
2. Schreib `int x = "Hallo";`. Warum meckert er?
3. Tausch zwei `WriteLine`-Zeilen. Was ändert sich?

---

## 3. Mission
Ein Programm, das nach **Name** und **Alter** fragt und antwortet:
```
Wie heißt du? Rasmus
Wie alt bist du? 22
Yo Rasmus! In 10 Jahren bist du 32.
```
Visual Studio → Neues Projekt → **Konsolen-App (C#)** → Name `Tag01` → Speicherort: dieser Ordner.

## 4. Fertig, wenn …
- [ ] Das Programm läuft wie oben
- [ ] Du kannst diese Fragen **ohne nachzuschauen** beantworten:
  - Was ist der Unterschied zwischen `string` und `int`?
  - Warum brauchst du `int.Parse`?
  - Was macht das `$` vor dem Text?
- [ ] Commit + Push

## Bonus 🔥
- Frag nach dem Lieblingsspiel und antworte etwas dazu.
- Tipp beim Alter „hallo“ ein. Das Programm stürzt ab. Schreib in `NOTIZEN.md` **in eigenen Worten**, warum.

## Stuck?
20 Minuten selbst probieren. Dann Claude: „Erklär mir …“, nicht „Schreib mir …“.
