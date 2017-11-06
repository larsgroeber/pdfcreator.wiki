# Template Syntax

Die Template Syntax ist elementarer Bestandteil des **PDFCreators** und ermöglicht die Erstellung zahlreicher Zertifikate/Verträge etc. mit nur einem LaTeX Dokument.

Die Template Syntax basiert auf verschiedenen Arten von _Template Feldern_, die der folgenden Syntax folgen:
```
<BGL> <Inhalt> [; <Kommentar>] <BGR>
```
Hier steht `BGL`/`BGR` für "Begrenzung links/rechts". `Inhalt` und `Kommentar` sind jeweils reiner Text. `Kommentar` ist optional.

## Feldtypen

### Platzhalter
Ein _Platzhalter_ ist der einfachste Feldtyp und ermöglicht es, beliebigen Text anstelle des Platzhalters einzufügen. Die Syntax ist wie folgt:
```
<< <Platzhalter-Name> ; <Kommentar> >>
```
`Platzhalter-Name` ist ein zusammenhängender Ausdruck (ohne Leerzeichen).

Beispiel:
```
<< Name >>
<< Name_der_TeilnehmerIn ; Hier bitte den Namen des Teilnehmers/der Teilnehmerin eintragen >>
```

### Variablen
_Variablen_ werden nicht ersetzt, sondern ermöglichen es, sie in _Ausdrücken_ zu nutzen und erscheinen nicht im fertigen Dokument. Die Syntax ist wie folgt:
```
<$ <Variablen-Name> ; <Kommentar> $>
```

Beispiel:
```
<$ Name $>
<$ Stunden_gearbeitet ; Hier bitte die Anzahl der gearbeiteten Stunden eingeben $>
```

### Ausdrücke
_Ausdrücke_ sind die mächtigsten Feldtypen und ermöglichen es, Berechnungen auszuführen oder Variablen und Platzhalter zu manipulieren. Das Feld wird dabei mit dem Ergebnis des Ausdrucks ersetzt. Die Syntax ist wie folgt:
```
<= <Ausdruck> =>
```
`Ausdruck` kann hierbei Leerzeichen enthalten. Es kann auf Variablen und Platzhalter mit `<NAME>` zugegriffen werden. Ausdrücke werden nicht im Client (Browser) angezeigt und haben daher keine Kommentarfunktion.

Beispiel:
```
<$ Stunden $>
<= <Stunden> * 10 =>
```
[[Weitere Informationen zu Ausdrücken|Ausdrücke]]

### Kommentare

_Kommentare_ werden vom Template Parser ignoriert und dienen nur der Dokumentation:
```
<// Kommentar //>
```