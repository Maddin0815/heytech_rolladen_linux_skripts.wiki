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
Die Zeilenumbrüche stellen den `<CR>` bzw. "Return" dar.

## Fertiges Linux-Skript
Das Bash-Skript besteht aus mehreren Dateien. Diese können in diesem Ordner heruntergeladen werden: [Rolladen](https://github.com/Maddin0815/heytech_rolladen_linux_skripts/tree/main/Rolladen)

Dateistruktur:
* [Rolladen_steuern.sh](https://github.com/Maddin0815/heytech_rolladen_linux_skripts/blob/main/Rolladen/Rolladen_steuern.sh)            -->  Dieses ist das Haupt-Skript, welches aufgerufen wird.
* [Rolladen_Variablen.config](https://github.com/Maddin0815/heytech_rolladen_linux_skripts/blob/main/Rolladen/Rolladen_Variablen.config)      -->  In dieser Datei werden Variablen definiert um den Rolladen sprechende Namen zu geben.
* Szenario_Dein_Szenario_Name.sh -->  Für jedes Szenario wird eine eigene Skript-Datei angelegt, die vom Haupt-Skript aufgerufen wird.

Innerhalb der Skript-Dateien habe ich versucht alles so detailliert wie möglich zu dokumentieren, so dass die Erklärung direkt vor Ort stattfindet.

Das Skript Rolladen_steuern.sh wird mit 1 bis 2 Parametern aufgerufen, welche ich hier einfach mit Beispielen erkläre:
* Rolladen_steuern.sh EG_Buero hoch
* Rolladen_steuern.sh EG_Buero runter
* Rolladen_steuern.sh EG_Buero stopp
* Rolladen_steuern.sh EG_Buero verschatten
* Rolladen_steuern.sh Szenario_alle_hoch
* Rolladen_steuern.sh Szenario_Verschattung_Sued_West

Einzelne Rolladenaktionen wie z.B. hochfahren benötigen also 2 Parameter und für ein Szenario muss nur der Name des Szenarios übergeben werden.

## openHAB Integration
Da ich selbst openHAB einsetze, stelle ich meine Einbindung hier ebenfalls kurz dar.

### Items-Datei:
```
String Rolladen_Kommando "Rolladen Kommando"
String Rolladen_Szenario "Rolladen Szenario"
```
### rules-Datei:
```
rule "Rolladen einzeln steuern"
when
    Item Rolladen_Kommando changed
then
        logInfo("Hinweise", "Rolladen werden einzeln gesteuert")
        var Parameter1 = Rolladen_Kommando.state.toString.split(' ').get(0)
        var Parameter2 = Rolladen_Kommando.state.toString.split(' ').get(1)
        executeCommandLine(Duration.ofSeconds(20),"/home/openhabian/scripts_prod/Rolladen/Rolladen_steuern.sh",Parameter1,Parameter2)
        Thread::sleep (200)
        Rolladen_Kommando.postUpdate(NULL)
end

rule "Rolladen Szenario"
when
    Item Rolladen_Szenario changed
then
        logInfo("Hinweise", "Rolladen Szenario wird ausgeführt")
        executeCommandLine(Duration.ofSeconds(20),"/home/openhabian/scripts_prod/Rolladen/Rolladen_steuern.sh",Rolladen_Szenario.state.toString)
        // 200ms warten, so dass der Knopf in der Sitemap kurz gedrückt bleibt
        Thread::sleep (200)
        Rolladen_Szenario.postUpdate(NULL)
end
```

## Restliche Befehlsübersicht der HEYtech-Rolladensteuerung



