
## Verzeichnis
 - [Help](https://github.com/MatDaniel/PA12/wiki/Befehle#help)
 - [Get-Palette](https://github.com/MatDaniel/PA12/wiki/Befehle#get-palette)
 - [Set-Defekt](https://github.com/MatDaniel/PA12/wiki/Befehle#set-defekt)
 - [Set-Anzahl](https://github.com/MatDaniel/PA12/wiki/Befehle#set-anzahl)
 - [Exit](https://github.com/MatDaniel/PA12/wiki/Befehle#exit)
 - [List-Temp](https://github.com/MatDaniel/PA12/wiki/Befehle#list-temp)
 - [Update-Temp](https://github.com/MatDaniel/PA12/wiki/Befehle#update-temp)
 - [Swap-Palette](https://github.com/MatDaniel/PA12/wiki/Befehle#swap-palette)
 - [Transfer-Palette](https://github.com/MatDaniel/PA12/wiki/Befehle#transfer-palette)
 - [Set-Lagerbedingungen](https://github.com/MatDaniel/PA12/wiki/Befehle#set-lagerbedingungen)
 - [Remove-Lagerbedingungen](https://github.com/MatDaniel/PA12/wiki/Befehle#remove-lagerbedingungen)
## Befehle
### Help
`help` - Zeigt alle Befehle an.

`help <Befehl>` - Zeigt die Benutzungshilfe für den *Befehl* an.

### Get-Palette
`get-palette <PID>` - Ziegt die Informationen zur Palette an, sucht sie über die *PID*. 

`get-palette <Regal> <Reihe> <Zelle>` - Zeigt die Informationen zur Palette an, sucht sie über die Regal-Position.

### Set-Ware
`set-ware <PID> <Ware> [Anzahl = 1]` - 
### Remove-Ware
`remove-ware <PID>`
### Set-Defekt
`set-defekt <PID> <True/False>`
### Set-Anzahl
`set-anzahl <PID> <Anzahl>`
### List-Temp
`list-temp`
### Update-Temp
`update-temp`
### Swap-Palette
`swap-palette <A-PID> <B-PID>`
### Transfer-Palette
`swap-palette <Src-PID> <Dst-PID>`
### Set-Lagerbedingungen
`set-lagerbedingungen <PID> <Bedingungen>`
### Remove-Lagerbedingungen
`remove-lagerbedingungen <PID>`
### Exit
`exit` - Beendet das Programm.