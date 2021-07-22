# Struktura plików

## Główny katalog

## Katalog źródłowy

```
/src
    /assets
    /js
    /main-styles
    index.js
```

* **/assets** - pliki graficzne
* **/js** - pliki z kodem *javascript*
* **/main-styles** - globalne pliki *css*
* **index.js** - startowy plik *js*

## Logika javascript

```
/js
    /pages
    /utils
    App.jsx
    reportWebVitals.js
    setupTests.js
```

* **/pages** - komponenty poszczególnych podstron
* **/utils** - pliki *js* z globalnymi zmiennymi
* **App.jsx** - główny komponent aplikacji
* **reportWebVitals.js** - plik konfiguracyjny do PWA
* **setupTests.js** - plik konfiguracyjny do testów jednostkowych

## Struktura komponentów

```
/pages
    /administration
    /creative
    /entertainment
```

Komponenty stron, dzielą się na strefy;
* **/administration** - administracyjna, zawierająca komponenty dotyczące administracji
* **/creative** - kreatywna, zawierająca komponenty dotyczące tworzenia treści do aplikacji
* **/entertainment** - publiczna, zawierająca elementy grywalne dla użytkowników