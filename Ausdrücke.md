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

