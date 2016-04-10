
***
# Terminy: Beta - 18.04, Final - 25.04

***
HOW_TO:
* Utworzyć pakiet anro1 poleceniem: catkin_create_pkg anro1 std_msgs rospy roscpp
* Poleceniem git clone skopiować repo do katalogu */catkin_ws/src/
* Upewnić się że katalog anro1 zawiera kod z repo

***
### Zasady SOLID: http://www.daedtech.com/solid-principles-real-life/

***


# Schemat wstępny:
![](https://github.com/eatrunner/anro1/blob/karol/Dokumentacja/Schemat.jpg)
***
# Trasa:
![](https://github.com/eatrunner/anro1/blob/karol/Dokumentacja/TRASA.JPG)
# Tutorial Git:
https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches
# MSG:
MAP MSG:
STRING ,
FLOAT X,
FLOAT Y

CAR MSG:
INT ID,
FLOAT X,
FLOAT Y

LIGHTS MSG:
FLOAT X,
FLOAT Y,
INT COLOR

TURNS MSG :
FLOAT X,
FLOAT Y,
INT DIRECTION(-1 LEWO; 1 PRAWO)
