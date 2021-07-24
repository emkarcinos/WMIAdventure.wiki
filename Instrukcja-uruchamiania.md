# Instrukcja uruchamiania

Oficjalna domena: [wmi-adventure.pl](wmi-adventure.pl)

Środowisko testowe: [http://wmiadventure.westeurope.cloudapp.azure.com/](http://wmiadventure.westeurope.cloudapp.azure.com/)

Komendy dla środowiska deweloperskiego w katalogu *WMIAdventure/WMIAdventure/frontend/*: 
1. `docker build -t wmiadventure_frontend` (przy pierwszym uruchomieniu) 
2. `docker run wmiadventure_frontend`  

Lub bez dockera, gdy posiadamy *node js* oraz *npm*:
1. `npm install` (przy pierwszym uruchomieniu)
2. `npm start`