# Projektaufgabe 12
Dies ist die Benutzungsdokumentation für die Lagerverwaltungssoftware.

Technische Daten:
 - Lager ist 20x20x50 groß. (PID: 0 bis 19999)
 - Lager besitzt 10x Temperatursensoren.

# Verzeichnis
 - [Befehle](https://github.com/MatDaniel/PA12/wiki/Befehle)

# Kurzanleitung
Mit [Get-Palette](https://github.com/MatDaniel/PA12/wiki/Befehle#get-palette) kann man Informatioen zu jeder Palette bekommen. Um ein Produkt einzulagern, nutzt man [Set-Ware](https://github.com/MatDaniel/PA12/wiki/Befehle#set-ware). Die Lagerbedingungen können mit [Set-Lagerbedingungen](https://github.com/MatDaniel/PA12/wiki/Befehle#set-lagerbedingungen) gesetzt werden. Die Anzahl im nachhinein ändert man mit [Set-Anzahl](https://github.com/MatDaniel/PA12/wiki/Befehle#set-anzahl).
Um die Lagerbedingungen zu löschen, benutzt man [Remove-Lagerbedingungen](https://github.com/MatDaniel/PA12/wiki/Befehle#remove-lagerbedingungen). Um die Ware von der Palette zu nehmen, benutzt man [Remove-Ware](https://github.com/MatDaniel/PA12/wiki/Befehle#remove-ware).

Die Defektmarkierung eines Stellplatzes kann mit [Set-Defekt](https://github.com/MatDaniel/PA12/wiki/Befehle#set-defekt) eingestellt werden.

Mit [Swap-Palette](https://github.com/MatDaniel/PA12/wiki/Befehle#swap-palette) und [Transfer-Palette](https://github.com/MatDaniel/PA12/wiki/Befehle#transfer-palette) verschiebt und ordnet man die Paletten im Lager an.

Um sich ein besseren Überblick über's Lager zu verschaffen, kann [Export](https://github.com/MatDaniel/PA12/wiki/Befehle#export) und [Backup](https://github.com/MatDaniel/PA12/wiki/Befehle#backup) genutzt werden, die jeweils CSV-Dateien mit Paletten/Stellplätzen im Format {ID, Anzahl, Name, Lagerbedingungen, Defekt} erstellen.

Die Temperatur-Sensoren kann man sich mit [List-Temp](https://github.com/MatDaniel/PA12/wiki/Befehle#list-temp) anzeigen lassen. Mit [Update-Temp](https://github.com/MatDaniel/PA12/wiki/Befehle#update-temp) kann man die Temperatur der einzelnen Sensoren verändern.

Für Hilfe im Programm kann [Help](https://github.com/MatDaniel/PA12/wiki/Befehle#help) benutzt werden und um das Programm herunterzufahren, benutzt man [Exit](https://github.com/MatDaniel/PA12/wiki/Befehle#exit).

