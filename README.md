# Script Beschreibung - Inhalt

Die Scripts können verscheiedene Massenabfragen automatisiert ausführen und Liefern Logfiles mit Timestamps und teilweise CSV Dateien als Output

Die Scripts sind dazu gedacht um mehrfachabfragen die immer wieder kommen zu erleichtern

``` powershell
Unblock-File .\install.ps1
.\install.ps1
````

## Allgemeine Files

- hosts-liste.txt: Hostnamen (srv-123-abcde) - 1 Host pro Zeile
- userlist.txt: Usernamen (012344) - 1 Username Pro Zeile

## s-remote-service-check.ps1

Das Script ist dazu gedacht viele Hosts Abzufragen. Welche Services laufen auf dem Host und unter welchem Usercontent. Erzeigt ein LOG 

## s-usercheck.ps1

Wertet alle user in der Liste userlist.txt aus - CSV Return gibt user-id/Vor Nachname/Gruppe zurück  
kann auch für einen User Verwendet werden

## s-users-on-hosts.ps1

Wertet aus der Hostsliste aus und erzeugt ein Listig moit Last Logon User und WEelche Homedirs am PC sind

## s-user-unmask.ps1

Erzeugt ein CSV mit Username Vorname, Nachname, Tel ....  
Wenn der Username als Parameter angegeben wird kommt nur der eine User am Bildschirm  

