***server_adsrv***
DNS / IIS / SSL
SLL - podpis własny, domenowy (wewnętrzne), komercyjny (produkcyjne wdrożenia)

user -> menedżer serw -> Role -> usługi domenowe -> users -> ad.local

***web_gis***
menedżer zadań-> usługi
jeśli usługa nie jest uruchomiona to mój komputer, zmień nazwę -> zmiana grupy roboczej -> na grupę "x" -> a potem znowu wracamy na domenę. 

*Zarządzanie AGS*
```
https://nazwamaszyny.nazwadomeny:ip/arcgis/manager
```
AGS -> LOGs
service -> capabilities -> adres REST

klucz licencyjny - c:\programfiles\esri\license..\sysgen

**instalacja portal**
Minimum 10GB na instalacje

* login portal: ad\adadmin
* pass portal: gis12345

autoryzacja - podczas instalacji serwera zaautoryzowano i portal więc anulowanie.
Trzeba dodać stronę do wyjątków (2 razy)

**narzędzia do wdrożeń**
* Chef
* ArcGIS Enterprise Builder