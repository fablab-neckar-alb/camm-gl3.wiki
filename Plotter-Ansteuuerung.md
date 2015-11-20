Auf dem XP Rechner kann man mit portmon.exe den Parallelen Port monitoren. Dazu muss man erst mal den Port freibekommen: Printers and Faxes -> Settings -> Ports -> auf anderen port als LP0 legen.
dann portmon starten und unter capture -> ports LP0 aktivieren. Dann den Drucker wieder zurueck auf lp0 legen und etwas drucken. Man sollte vorher noch in portmon eingestellt haben, ob man hex oder ascii angeyeigt bekommen moechte und vor allem wieviele bytes pro paket geloggt werden sollen (max 4096...).

Auf den ersten Blick sieht das so aus:
Jeder Druckbefehl faengt mit einigen Whitespaces an, gefolgt von
```
IN;PA0,0;IW0,0,47000,64000;VS30;
```
an. Hier wird initialisiert (IN), ein einelementiger Pfad geplottet (PA), die Blattgroesse festgelegt (IW), und die Geschwindigkeit (VS). Witzigerweise ist die Geschwindikeit mit 30 ueber meinen Specs (20).

Danach folgt nur eine lange Reihe von PU- und PA-Befehlen, immer im Wechsel. Diese stehen fuer PenUp und PenDown. Alle Shortcuts, zB das zeichnen von Kreisen und Buchstaben wird komplett ignoriert.

Druckerauftraege werden in Blocks von 65536 Bytes uebermittelt. Wie der Rechner weiss, wann der naechste Block faellig ist, weiss ich nicht. Eventuell uebernimmt das auch der Treiber.

Jeder Druckauftrag endet mit 0x0a , also '\n'. Sonst kommt danach nichts.