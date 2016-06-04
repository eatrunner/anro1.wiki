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
* Konrad Sobolewski
* Kacper Szczypior

***
## Zadanie:
Model "autonomicznych" samochodzików jeżdżących po trasie. Trasa zawiera skrzyżowania, na których ruch jest organizowany poprzez światła drogowe.

***
## Wykonanie:
Projekt został podzielony na 5 modułów:
* MapOfCity
* NodesAndRoutes
* Car
* Model  
Każdy moduł pełni funkcję ROS Node, czyli może nasłuchiwać i nadawać na ROS Topic.

### Schemat modułów z nazwami Topic na które nadają Msg:
![xxx](https://github.com/eatrunner/anro1/blob/karol/Dokumentacja/Schemat.jpg)



***

## Opis modułów:
### 1. MapOfCity
Map pobiera informacje o mapie z pliku typu .txt i wysyła te informacje do węzła Model, NodesAndRoutes oraz sposób wyświetlania do RVIZA. Trasa składa się z dróg dwukierunkowych o różnej ilości pasów, z których można sk©ecać tylko w określonych kierunkach. Jeżeli mapa wykryje subskrybentów na Topic'u "map_info" jednorazowo wysyła informacje o każdym zakręcie i skrzyżowaniu w kolejności ich występowania na mapie na ten Topic. Nadaje je w postaci map.msg. Zawartość map.msg:  

### 2. NodesAndRoutes
Pobiera informacje o mapie od MapOfCity. Na jej podstawie generuje skrzyżowania i światła, które zmieniają się automatycznie. Wysyła informacje o tym jak należy wyświetlić światła do modelu poprzez light.msg.

### 4. Car
Obsługuje każdy samochód z osobna. Jeżeli chcemy uruchomić kolejny samochód należy otworzyć nowy terminal i włączyć tam nowy węzeł Car podając id nowego samochodu jako argument. Jeżeli chcemy dodać samochód o id już istniejącego samochodu to stary samochód zostanie wyłączony i nowy zostanie wstawiony.
Nasłuchuje Topic'ów "turns_info", "lights_info" i "car_info". Wyszukuje accespoint, na które się kieruje na podstawie położenia.  
Gdy samochód dojeżdża do krzyżówki wybiera stronę, z której jedzie i przeszukuje te stronę tak długo, aż jego koordynaty się pokryją z którymś punktem wjazdowym, jeśli się aktualnie żaden nie pokrywa to jedzie dalej. Gdy tak się stanie (jest w tym punkcie) to sprawdza światło. Jeśli samochód ma zielone to losuje jedną ze stron, której vector.size jest różny od 0 (jest więc co najmniej jedna możliwość jazdy w tym kierunku z tego pasa), a następnie losuje element z tego vectora- punkt jest punktem, do którego teraz będzie zmierzał. Na tej podstawie wyliczają sobie trajektorię i jadą.
Każdy uruchomiony węzeł Car nadaje na Topic "car_info" informacje o swoim położeniu i rozmiarze. Pozwala to uniknąć kolizji pomiędzy poszczególnymi pojazdami.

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

