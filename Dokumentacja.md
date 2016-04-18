# Symulacja ruchu drogowego
Autorzy:
* Aleksander Brzozowski
* Kamil Gabryjelski
* Daniel Giełdowski
* Mateusz Koroś
* Karol Niedzielewski
* Ksawery Pasikowski
* Michał Pilarek
* Antek Różański
* Paweł Rybak
* Kacper Szczypior

***
## Zadanie:
Stworzyć model "autonomicznych" samochodzików jeżdżących po trasie. Trasa zawiera skrzyżowania, na których ruch jest organizowany poprzez światła drogowe.

***
## Wykonanie:
Projekt został podzielony na 5 modułów:
* Map
* Turns
* Lights
* Car
* Model  
Każdy moduł pełni funkcję ROS Node, czyli może nasłuchiwać i nadawać na ROS Topic.

### Schemat modułów z nazwami Topic na które nadają Msg:
![xxx](https://github.com/eatrunner/anro1/blob/karol/Dokumentacja/Schemat.jpg)


***

## Opis modułów:
### 1. Map
Map tworzy pobiera informacje o mapie z pliku typu .txt tworzy ją i następnie wysyła informacje o sposobie jej wyświetlania Rviza. Jeżeli mapa wykryje subskrybentów na Topic'u "map_info" jednorazowo wysyła informacje o każdym zakręcie i skrzyżowaniu w kolejności ich występowania na mapie na ten Topic. Nadaje je w postaci map.msg. Zawartość map.msg:  
int x - składowa położenia x  
int y - składowa położenia y  
string type („fourLanes”,”UpLeft”,”UpRight”,”DownLeft”,”DownRight”) - rodzaj elementu na mapie (cztery krzyżujące się linie, droga w górę i lewo, droga w górę i prawo, droga w dół i lewo, droga w dół i prawo)

### 2. Turns
Turns pobiera informacje od o zakrętach z Topicu "map_info" i zapisuje je do listy. Jak wykryje subskrybenta na turns_info wysyła wektor zakretów z informacją o położeniu i możliwych kierunkach jazdy na tych zakrętach.

### 3. Lights
Lights pobiera informacje od o zakrętach z Topicu "map_info" i zapisuje je do listy. Jak wykryje subskrybenta na "lights_info" wysyła wektor skrzyżowań z informacją o położeniu i informacją, w którym kierunku są zielone światła.

### 4. Car
Nasłuchuje Topici "turns_info" i "lights_info". Wyszukuje zakret lub skrzyzowanie na które się kieruje na podstawie połozenia.  
Po uruchomieniu na pierwszym zakręcie z turns.msg. Po odpytaniu zakretu zmienia odpowiednio wektor przesunięcia i kieruje się do kolejnego elementu (zakręt, skrzyżowanie) na trasie. Po dojechaniu odpowiednio blisko (wielkość radius) kolejnego elementu znajduje go w wektorze i pobiera informacje dotyczące kierunku i znowu aktualizuje wektor przesunięcia.

### 5. View
