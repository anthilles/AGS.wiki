**Strona "Create or Join a Portal"**
1. Możemy dołączyć do już istniejącego portalu - podając url i dane admina (np 2 portale sięgające do jednego AGS)
2. Nowy portal: kreatorem + Create

**kolaboracja portali**

* portal centralny + portale pomniejsze, uzgadnianie do centrali
* portale pracujące równolegle 

Możemy ustawiać, które portale są ważniejsze (jeśli będzie konflikt danych, to czyje zmiany, dane są ważniejsze)

**Narzędzia do instalacji**
* ArcGIS Enterprise Builder - instalacja pojedyncza ale ograniczona wydajność + domyślne nazwy, nie mamy wpływu na dane konfiguracyjne (nazwa portalu, usera, etc), instalacja tylko na IIS.
* Chef * - automatyzacja instalacji na wielu maszynach. Potrzebujemy plik konfiguracyjny w którym podajemy ścieżki instalacyjne, nazwy, hasła etc a potem uruchamiamy.

**SITE**
Instancja, nasz byt sieciowy do którego user się łączy. Każdy AGS ma swój SITE lub wszystkie AGSy mogą mieć jeden wspólny. 

** SLL **

* 6080 i 6443 AGS po tych portach komunikuje się do IIS WebAdaptora
* 443 i 80 po tych portach WebAdaptor łączy się z netem