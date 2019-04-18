# Power duration curve

* Ein Parsevorgang + 1 Liste mit 1 Wert pro Sekunde reicht aus
* Betrachten von Sekunde t 
* Zurückblicken (T1) und Vorwärtsblicken (T2) bis jeweils erstmals Wert kleiner als p 
* Wenn T = T1 + T2 Schritte nötig, konnte T Sekunden Leistung gehalten werden
* Vergleich mit Datenpunkt an Stelle T Sekunden
* Falls p größer, wird p in Array in dieser Stelle ersetzt
* Falls p kleiner, das Minimum aus letztem Wert und p hinten anhängen