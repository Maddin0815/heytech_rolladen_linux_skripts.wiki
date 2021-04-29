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

## Voraussetzungen
Das hier gezeigte funktioniert in jedem Fall mit der Firmware-Version V8.027r. Mit einer älteren Version funktionierte bei mir z.B. die Übergabe eines Öffnungsprozentwertes (z.B. für Verschattungen) nicht.

Geteste OS-Umgebungen bei mir:
* Raspberry Pi 4 mit openhabian (raspbian 10 (buster)) --- Kernel v5.10.11-v7l+ --- Telnet v0.17-41.2
* Ubuntu 18.04.1 LTS --- Kernel 4.15.0-38-generic --- Telnet v0.17-41

## Grundlegende Befehlsstruktur der HEYtech-Rolladensteuerung
Nachdem man eine Telnet-Verbindung aufgebaut hat, ist dies die grundlegende Befehlsstruktur, die vom LAN-Modul mittels RS232-Schnittstelle übergeben wird:
```
rhi <CR><CR>   // Receive Handsteuerung Initialisierung --> Display wechselt auf Handsteuerungsmaske
rhb <CR>       // Receive Handsteuerung Befehl
5   <CR>       // Anzusteuernder Kanal, hier beispielsweise 5
up  <CR><CR>   // Richtung up, down oder off (für Stop) / oder Öffnungsprozent / oder Prozentwert für Dimmer
                                                          --> also z.B. 30 für 30%
rhe <CR>       // Receive Handsteuerung Exit --> Display zurück zur Grundstellun (Anzeige von Uhrzeit und Datum)
```

## Funktionstest
In dem Ordner [Testaufrufe](https://github.com/Maddin0815/heytech_rolladen_linux_skripts/tree/main/Testaufrufe) habe ich ein paar ganz einfache Linux-Skripte abgelegt mittels derer die Funktion getestet werden kann.

Die Skripte mit "EOF" im Namen geben die Befehle ohne Verzögerung nacheinander an die Rolladensteuerung weiter, dies funktioniert bei mir einwandfrei und diese Methode wird hier als Standard verwendet. Da ein Freund von mir Probleme damit hatte, habe ich noch die Testskripte mit "echo" im Namen eingefügt. Dort kann man zwischen den einzelnen an die Steuerung übergebenen Befehlen noch eine Verzögerung von z.B. 50ms einbauen.

Und hier ist nun das fertige Testskript ([Download](https://github.com/Maddin0815/heytech_rolladen_linux_skripts/blob/main/Testaufrufe/rolladentest_EOF_down.sh)):
```
telnet 192.168.1.151 1002 <<EOF
rhi

rhb
1
down

rhe

EOF
```
Die Zeilenumbrüche stellen den "<CR>" bzw. "Return" dar.