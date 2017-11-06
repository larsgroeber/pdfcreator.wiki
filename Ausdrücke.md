# Ausdrücke

## Grundlegendes

Mit _Ausdrücken_ können "Manipulationen" an _Variablen_ und _Platzhaltern_ ausgeführt werden. Möglich sind:
* Berechnungen
* Anhängen von Texten
* Ausführen bestimmter Manipulationen basierend auf einer Kondition

Definiert werden sie folgendermaßen:
```
<= <Ausdruck> =>
```

Werte aus _Platzhaltern_ oder _Variablen_ können über `<NAME>` eingefügt werden. Hierbei steht "NAME" für den Namen des Platzhalters oder der Variable.

## Berechnungen

Mit _Ausdrücken_ können Berechnungen durchgeführt werden. Dabei ist es wichtig, keine Kommarzahlen zu verwenden. Leider ist aktuell nur die englische `1.2` Schreibweise möglich.

Beispiele:
```
<// Definiere eine Variable oder einen Platzhalter //>
<$ Stunden $>

<// Nun können Berechnungen durchgeführt werden: //>
<= <Stunden> * 10 =>
<= <Stunden> / 10 =>
<= <Stunden> + 10 =>
<= <Stunden> - 10 =>
<// Modulo 10 //>
<= <Stunden> % 10 =>

<// Der Wert der Variable wird nicht geändert und kann mehrmals verwendet werden:
<= <Stunden> * 10 + <Stunden> =>
```

## Anhängen von Texten

Ähnlich wie Berechnungen können auch Texte angehängt werden. Hierbei wird aber nur der `+` Operator unterstützt.
Texte (Strings) müssen mit `"` eingegrenzt werden. Falls ein Anführungszeichen im String vorkommt, kann es "escaped" werden: `"\"Name\""` wird zu `"Name"`. Wird ein String als Wert erwartet, muss auch die verwendete Variable mit `"` eingeschlossen werden.

Beispiele:
```
<$ Name $>

<// Hängt "'s" (ohne Leerzeichen!) an den Namen an //>
<= "<Name>" + "'s" =>
```

## Konditionen

Um Konditionen zu verwenden, wird der sogenannte ternäre Operator `?:` verwendet werden. Er funktioniert nach der folgenden Anweisung:
```
<Kondition> ? <Wahr> : <Falsch>
```
Ist die Kondition wahr (true) wird der Wert in `<Wahr>` zurückgegeben, anderenfalls (false) `<Falsch>`.

Die Kondition kann die folgenden Operatoren verwenden:
* `==`/`!=` für Test auf Gleichheit/Ungleichheit
* `<`/`>` für Test auf echt größer/kleiner
* `<=`/`>=` für Test auf größer/kleiner gleich

Zusätzlich können mehrere Konditionen mit `&&` (logisches und) bzw. `||` (logisches oder) verknüpft werden.

Beispiele:
```
<// Angenommen <Stunden> ist 10, dann geben die folgenden Ausdrücke "Wahr" zurück //>
<= <Stunden> == 10 ? "Wahr" : "Falsch" =>
<= <Stunden> <= 10 ? "Wahr" : "Falsch" =>
<= <Stunden> != 11 ? "Wahr" : "Falsch" =>
<= <Stunden> == 10 && <Stunden> < 11 ? "Wahr" : "Falsch" =>

<// Es können auch Manipulationen in Wahr/Falsch Blöcken stehen: //>
<$ Hat_Bachelorabschluss ; "ja", alles andere falsch $>
<= Hat_Bachelorabschluss == "ja" ? <Stunden> * 11 : <Stunden> * 9.5 =>
```