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
Model "autonomicznych" samochodzików jeżdżących po trasie. Trasa zawiera skrzyżowania, na których ruch jest organizowany poprzez światła drogowe.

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
Map pobiera informacje o mapie z pliku typu .txt tworzy ją i następnie wysyła informacje o sposobie jej wyświetlania Rviza. Trasa składa się z dróg jednokierunkowych. Jeżeli mapa wykryje subskrybentów na Topic'u "map_info" jednorazowo wysyła informacje o każdym zakręcie i skrzyżowaniu w kolejności ich występowania na mapie na ten Topic. Nadaje je w postaci map.msg. Zawartość map.msg:  

### 2. Turns
Turns pobiera informacje od o zakrętach z Topicu "map_info" i zapisuje je do listy. Jak wykryje subskrybenta na turns_info wysyła wektor zakretów z informacją o położeniu i możliwych kierunkach jazdy na tych zakrętach.

### 3. Lights
Lights pobiera informacje od o zakrętach z Topicu "map_info" i zapisuje je do listy. Jak wykryje subskrybenta na "lights_info" wysyła wektor skrzyżowań z informacją o położeniu i informacją, w którym kierunku są zielone światła.

### 4. Car
Obsługuje każdy samochód z osobna. Jeżeli chcemy uruchomić kolejny samochód należy otworzyć nowy terminal i włączyć tam nowy węzeł Car podając id nowego samochodu jako argument. Jeżeli chcemy dodać samochód o id już istniejącego samochodu to stary samochód zostanie wyłączony i nowy zostanie wstawiony.
Nasłuchuje Topic'ów "turns_info", "lights_info" i "car_info". Wyszukuje zakręt lub skrzyżowanie, na które się kieruje na podstawie położenia.  
Po uruchomieniu na pierwszym zakręcie z turns.msg kieruje się w kierunku wskazanym przez ten zakręt. Robi to poprzez odpowiednią zmianę wektora przesunięcia i kieruje się do kolejnego elementu (zakręt, skrzyżowanie) na trasie. Po dojechaniu odpowiednio blisko (wielkość radius) kolejnego elementu znajduje go w wektorze zakrętów lub skrzyżowań i pobiera informacje dotyczące kierunku i znowu aktualizuje wektor przesunięcia.
Każdy uruchomiony węzeł Car nadaje na Topic "car_info" informacje o swoim położeniu i rozmiarze. Pozwala to uniknąć kolizji pomiędzy poszczególnymi pojazdami.
### 5. View
Nasluchuje Topici "lights_info", "car_info" i w funkcji callback modeluje i wysyła informacje o sposobie wizualizacji do RVIZ.

***
## Rodzaje wykorzystanych ROS Msg:
* map.msg:  
int x - składowa położenia x  
int y - składowa położenia y  
string type („fourLanes”,”UpLeft”,”UpRight”,”DownLeft”,”DownRight”) - rodzaj elementu na mapie (cztery krzyżujące się linie, droga w górę i lewo, droga w górę i prawo, droga w dół i lewo, droga w dół i prawo)
* turnsVector.msg:  
turn[ ] turns - wektor wiadomości turn  
uint8 size - wielkosc wektora  
* turn.msg:  
float64 x - składowa położenia x  
float64 y - składowa położenia y  
bool NS- true to można jechać na północ, false to można jechać na południe
bool WM - true to można jechać na zachód, false to można jechać na zachód
* lightsVector.msg:  
light[ ] lights - wektor wiadomości light  
uint8 size - wielkosc wektora  
* light.msg:  
float64 x - składowa położenia x  
float64 y - składowa położenia y  
bool NS- true to zielone północ-południe  
bool WM - true zielone wschód-zachód  
* car.msg:  
int64 id – podawany jako argument przy tworzeniu node CAR  
float64 x - składowa położenia x  
float64 y - składowa położenia y  
float64 scale – wielkość samochodu  

