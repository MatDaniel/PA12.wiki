
## Verzeichnis
 - [Help](https://github.com/MatDaniel/PA12/wiki/Befehle#help)
 - [Get-Palette](https://github.com/MatDaniel/PA12/wiki/Befehle#get-palette)
 - [Set-Ware](https://github.com/MatDaniel/PA12/wiki/Befehle#set-ware)
 - [Remove-Ware](https://github.com/MatDaniel/PA12/wiki/Befehle#remove-ware)
 - [Set-Defekt](https://github.com/MatDaniel/PA12/wiki/Befehle#set-defekt)
 - [Set-Anzahl](https://github.com/MatDaniel/PA12/wiki/Befehle#set-anzahl)
 - [List-Temp](https://github.com/MatDaniel/PA12/wiki/Befehle#list-temp)
 - [Update-Temp](https://github.com/MatDaniel/PA12/wiki/Befehle#update-temp)
 - [Swap-Palette](https://github.com/MatDaniel/PA12/wiki/Befehle#swap-palette)
 - [Transfer-Palette](https://github.com/MatDaniel/PA12/wiki/Befehle#transfer-palette)
 - [Set-Lagerbedingungen](https://github.com/MatDaniel/PA12/wiki/Befehle#set-lagerbedingungen)
 - [Remove-Lagerbedingungen](https://github.com/MatDaniel/PA12/wiki/Befehle#remove-lagerbedingungen)
 - [Export](https://github.com/MatDaniel/PA12/wiki/Befehle#export)
 - [Backup](https://github.com/MatDaniel/PA12/wiki/Befehle#backup)
 - [Exit](https://github.com/MatDaniel/PA12/wiki/Befehle#exit)
## Befehle
### Help
`help` - Zeigt alle Befehle an.

`help <Befehl>` - Zeigt die Benutzungshilfe für den *Befehl* an.

### Get-Palette
`get-palette <PID>` - Ziegt die Informationen zur Palette an, sucht sie über die *PID*. 

`get-palette <Regal> <Reihe> <Zelle>` - Zeigt die Informationen zur Palette an, sucht sie über die Regal-Position.

### Set-Ware
`set-ware <PID> <Ware> [Anzahl = 1]` - Fügt die Warenbezeichnung und Warenanzahl zur Palette hinzu. Falls man die Anzahl nicht angibt wird dafür automatisch die 1 gespeichtert.

### Remove-Ware
`remove-ware <PID>` - Löscht die Warenbezeichnung.

### Set-Defekt
`set-defekt <PID> <True/False>` - Speichert ab, ob der Stellplatz defekt ist. Dient nur zur Information, Ware kann weiterhin eingelagert werden.

### Set-Anzahl
`set-anzahl <PID> <Anzahl>` - Speichert die Anzahl für die Ware auf der Palette.

### List-Temp
`list-temp` - Listet die Werte von den Temperatursensoren auf. Wenn die Temperatur bei einem Sensor 18°C überschreitet, wird eine Warnung anzgezeigt.

### Update-Temp
`update-temp <SID> <Temperatur>` - Gibt die Temperatur für den ausgewählten Sensor an.

### Swap-Palette
`swap-palette <A-PID> <B-PID>` - Tauscht Palette *A* mit Palette *B*.

### Transfer-Palette
`transfer-palette <Src-PID> <Dst-PID>` - Verschiebt die Werte von Palette *A* auf den Platz von Palette *B* , wobei die Werte von Palette *B* gelöscht werden.

### Set-Lagerbedingungen
`set-lagerbedingungen <PID> <Bedingungen>` - Speichert die Bedningungen (z.B. Mindesthaltbarkeitsdatum) für die ausgewählte Palette.   

### Remove-Lagerbedingungen
`remove-lagerbedingungen <PID>` - Löscht die Lagerbedingungen.

### Export
`export free` - Speichert eine CSV-Datei *free.csv* im Arbeitsverzeichnis ab mit leeren Stellplätzen.

`export empty` - Speichert eine CSV-Datei *empty.csv* im Arbeitsverzeichnis ab mit leeren Paletten.

`export filled` - Speichert eine CSV-Datei *filled.csv* im Arbeitsverzeichnis ab mit gefüllten Paletten.

`export defekt` - Speichert eine CSV-Datei *defekt.csv* im Arbeitsverzeichnis ab mit defekten Stellplätzen.

### Backup
`backup` - Speichert *paletten.csv* im Arbeitsverzeichnis ab. Es werden alle veränderten Paletten gespeichert.

### Exit
`exit` - Beendet das Programm.