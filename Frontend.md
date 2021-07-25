# Ogólny opis warstwy Frontend

## Uruchamianie
Oficjalna domena: [wmi-adventure.pl](wmi-adventure.pl)  
Środowisko testowe: [http://wmiadventure.westeurope.cloudapp.azure.com/](http://wmiadventure.westeurope.cloudapp.azure.com/)

### Środowisko developerskie

#### Docker

Komendy dla środowiska deweloperskiego w katalogu *WMIAdventure/WMIAdventure/frontend/*: 
1. `docker build -t wmiadventure_frontend` (przy pierwszym uruchomieniu) 
2. `docker run wmiadventure_frontend`  

#### Bez dockera

1. Jeśli nie mamy, instalujemy *node js* - [link](https://nodejs.org/en/download/)
2. Podrzebny również *npm* - [link](https://nodejs.org/en/download/)
3. `npm install` (przy pierwszym uruchomieniu)
4. `npm start`  

**Uwaga:** Aby w tym przypadku aplikacja pobierała dane należy uruchomić również warstwę *backend*.

## Narzędzia

### Node js
**Node js** to *javascript*, którego możemy używać poza przeglądarką - 
[dokumentacja](https://nodejs.org/en/docs/)

### React
**React** to biblioteka *js*, którą używamy do budowania frontendu Wmi Adventure -
[dokumentacja](https://reactjs.org/docs/getting-started.html).

### Webpack
**Webpack** to narzędzie pomagające zbudować aplikację webową z plików źródłowych -
[dokumentacja](https://webpack.js.org/).
 
### Npm modules
**Npm** pomaga w zarządzaniu bibliotekami *js* -
[dokumentacja](https://docs.npmjs.com/).

### Styled-components
**Styled-components** pozwala wygodnie stylować aplikację łącząc *js* ze składnią *css* - 
[dokumentacja](https://styled-components.com/docs).

### Eslint
**Eslint** pomaga zachować porządek w kodzie za pomocą dodatkowych reguł - 
[dokumentacja](https://eslint.org/docs/user-guide/).

## Moduły

### Edytor kart

Edytor kart służy do tworzenia kart, za pomocą których przebiega walka w trybie battle.  
Edytor kart składa się z następujących komponentów:

```
/src
    /pages
        /creative
            /CardsCreator
            /CardsCreatorStart
```

* **/CardsCreator** - przedstawia widok, gdzie możemy stworzyć lub edytować kartę
* **/CardsCreatorStart** - przedstawia widok, gdzie wybieramy czy chcemy stworzyć nową kartę czy edytować już istniejącą