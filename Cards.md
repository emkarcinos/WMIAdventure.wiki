# Cards
Moduł przeznaczony na karty zlokalizowany w folderze `cards`. Nie ma tutaj logiki biznesowej (na dzień dzisiejszy), jest tylko model bazy danych i ORM w Django.

Karty to "przedmioty", których gracze używają do pojedynków między sobą. Istnieją też karty kolekcjonerskie *(TODO)* służące jako achievementy w aplikacji. Tworzone są w specjalnym Edytorze Kart. Wszystkie requesty dotyczące kart trafiają do klas widoków właśnie w tym module.

## Diagram bazy
![](images/backend/diagrams/cards-diagram.svg)

## `CardInfo`
Encja przechowująca podstawowe informacje o karcie w prostej formie.
- `name` - Wyświetlana nazwa karty
- `tooltip` - Krótki opis karty
- `subject` - Przedmiot którego dotyczy karta - Na razie jest to String, w przyszłości powinien się tu pojawić klucz obcy na faktyczną encję z przedmiotami, które obecnie nie są zaimplementowane
- `image` - obraz w karcie - na razie nie używane nigdzie w systemie.

## `CardEffect`
Ogólne efekty kart. Każdy wpis w tabeli reprezentuje jeden **typ** efektu. Każda karta może mieć wiele takich efektów jednocześnie. Modyfikacja ID lub nazwy efektu nie powinna być wykonywana w bazie czy aktualizowana za pomocą requestów, w `models.py/CardEffect` zdefiniowany jest specjalny enumerate przeznaczony na wiązanie nazwy efektów z jego identyfikatorami. Pomaga to przy pracach programistycznych.
- `name` - Nazwa efektu
- `tooltip` - Krótki opis efektu
- `has_modifier` - Pole boolowskie mówiące o tym, czy dany efekt może być modyfikowany przez mnożniki. Przykładem efektu, który będzie miał to pole jako `true` może być efekt zadający obrażenia, a `false` znajdziemy przy efekcie pomijania następnej karty.

## `CardLevel`
Lista dostępnych poziomów dla kart. Właściwie jest to po prostu tabela słownikowa - poziomy są konkretnie nazwane, jeżeli chcemy je modyfikować to właśnie tutaj. Podobnie jak w CardEffects, w `models/CardLevel` zdefiniowany jest specjalny enumerate i najlepiej tam wprowadzać zmiany.
- `level` - numer poziomu
- `name` - wyświetlana nazwa

## `Card`
Zrozumienie idei tej encji może być nieco skomplikowane. Każda karta którą stworzymy będzie miała jeden opis, wiele poziomów i na każdym z tych poziomów wiele efektów. Widzimy, że `Card` ma pola `level` i `effects`. Połączenie wielu poziomów z wieloma efektami jest skomplikowane i zostało rozwiązane w ten sposób, że dla każdego jednego poziomu w jednej karcie tworzymy nowy wpis w tej tabeli. Zatem tworząc kartę, która ma trzy poziomy, tworzymy jeden `CardInfo`, i dla każdego poziomu tworzymy `Card` z odnośnikiem do `CardInfo` i numerem poziomu. Efekty zostaną dodane w innej encji - [CardLevelEffects](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#cardleveleffects)
- `info` - klucz obcy na `CardInfo`
- `level` - klucz obcy na `CardLevel`
- `next_level_cost` - koszt ulepszenia karty na kolejny poziom jako *int

## `CardLevelEffects`
Ta encja może być rozumiana jako rozszerzone-wiele-do-wielu, tj. wiążemy efekty z encją `Card` i nadajemy im jakieś parametry. Mówi nam zatem o tym jakie efekty występują na konkretnym poziomie danej karty i o ich parametrach.
- `card` - klucz obcy na `Card`
- `card_effect` - klucz obcy na `CardEffect`
- `target` - cel, na który ten efekt zadziała - baza jest ograniczona na dwie wartości - 1, jako cel na gracza i 2 jako cel na przeciwnika.
- `power` - moc efektu
- `range` - 'losowość' efektu - ostateczna wartość efektu będzie z przedziału `(power - range), (power + range)` - więcej w [Battle - Wyliczanie mocy efektu](https://github.com/emkarcinos/WMIAdventure/wiki/Battle#wyliczanie-mocy-efektu)