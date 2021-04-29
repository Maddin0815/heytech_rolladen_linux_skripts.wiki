# HEYtech Rolladensteuerung mittels Linux-Skripts ansprechen

## Thema:
Hier wird beschrieben wie man eine HEYtech Rolladensteuerung mit ganz einfachen Linux-Skripten ansprechen kann. Durch diesen rudimentären Ansatz kann die Rolladensteuerung in alle Heimautomatisierungslösungen eingebunden werden wie z.B.
* openHAB
* ioBroker
* FHEM
* Home Assistant
* NodeRed

## Funktionsbeschreibung
Die Rolladensteuerung wird mittels eines Telnet-Aufrufs angesprochen, während dessen die Steuerungsbefehle übergeben werden. Dies ist grundsätzlich auch unter Windows möglich, hier widme ich mich jedoch nur dem Aufruf unter Linux.

## Funktionstest
In dem Ordner [Testaufrufe](https://github.com/Maddin0815/heytech_rolladen_linux_skripts/tree/main/Testaufrufe) habe ich ein paar ganz einfache Skripte abgelegt mittels derer die Funktion getestet werden kann.

Die Skripte mit "EOF" im Namen geben die Befehle ohne Verzögerung nacheinander an die Rolladensteuerung weiter, dies funktioniert bei mir einwandfrei und diese Methode wird hier als Standard verwendet. Da ein Freund von mir Probleme damit hatte, habe ich noch die Testskripte mit "echo" im Namen eingefügt. Dort kann man zwischen den einzelnen an die Steuerung übergebenen Befehlen noch eine Verzögerung von z.B. 50ms einbauen.

Nachdem man eine Telnet-Verbindung aufgebaut hat, ist dies die grundlegende Befehlsstruktur, die vom LAN-Modul mittels RS232-Schnittstelle übergeben wird:
```
rhi <CR><CR>   // Receive Handsteuerung Initialisierung --> Display wechselt auf Handsteuerungsmaske
rhb <CR>       // Receive Handsteuerung Befehl
5   <CR>       // Anzusteuernder Kanal, hier beispielsweise 5
up  <CR><CR>   // Richtung up, down oder off (für Stop) / oder Öffnungsprozent / oder Prozentwert für Dimmer
                                                          --> also z.B. 30 für 30%
rhe <CR>       // Receive Handsteuerung Exit --> Display zurück zur Grundstellun (Anzeige von Uhrzeit und Datum)
```
