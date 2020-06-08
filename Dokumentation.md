Diese Bibliothek ermöglicht das Analysieren und Umformen deutscher Wörter und Sätze. Dazu wird eine Datenbank genutzt, die alle Wörter der deutschen Sprache beinhaltet verwendet. Hierzu kann die im Ordner `data` mitgelieferte Datenbank genutzt werden.

## Klassen
- gmrde.**Woerterbuch**(path="data/german.csv")
- gmrde.**Abkuerzungen**()

### Dokumentation
#### gmrde.Woerterbuch(path="data/german.csv")
Diese Klasse ermöglicht das Importieren und Benutzen einer Datenbank.

##### Funktionen  
- **konjugiere**(verb, person, zeit, kj=0)  
  Konjugiere ein Verb. `person`: ("SIN:1", ..., "PLU:3"), `zeit`: ("PRÄ", "PRT"), `kj`: Konjunktiv (0=keiner, 1, 2)  
- **suche**(wort, case=True)  
  Suche in der Datenbank nach einem Wort. `case`: Groß-/Kleinschreibung beachten

#### gmrde.Abkuerzungen()
Wofür steht welche Abkürzung in der Datenbank?

##### Funktionien
- **info**(abk)  
  Gibt die Bedeutung der Abürzung zurück

## Funktionen
- gmrde.umformen.**frageZuAntwort**(woerterbuch, satz, case=True)
- gmrde.umformen.**pronomenTauschen**(pronom)

### Dokumentation
#### gmrde.umformen.frageZuAntwort(woerterbuch, satz, case=True)
Formt eine Frage zu einer Antwort um.  
`woerterbuch`: ein gmrde.Woerterbuch() object  
`case`: Groß-/Kleinschreibung beachten?
  
Beispiel: "Wer bist du?" wird zu "Ich weiß nicht, wer ich bin."  
  
#### gmrde.umformen.pronomenTauschen(pronom)
Tauscht ein Pronom 1. Person Singular gegen das entsprechende der 2. Person Singular oder anders herum.  
  
Beispiel: "du" wird zu "ich", "mein" wird zu "dein"