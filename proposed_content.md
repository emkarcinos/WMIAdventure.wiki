Moduł odpowiedzialny za obsługę proponowanych karty tworzonych w Edytorze Kart. 

W przyszłości moduł ten będzie odpowiedzialny także za obsługę proponowanych historii do Trybu Adventure oraz proponowanych pytań do Quizów.

# Spis treści

* [Proponowane karty](#proponowane-karty)
  * [Baza danych](#baza-danych---proponowane-karty)
  * [Modele](#modele)
  * [Serializery](#serializery)
  * [Widoki](#widoki)

# Proponowane karty

## Baza danych - Proponowane karty 

Architektura bazy danych proponowanych kart czerpie wszystko z [architektury bazy danych kart](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#diagram-bazy).

Różni się jedynie następującymi encjami:
* Zamiast [**CardInfo**](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#card) mamy **ProposedCardInfo**
  
  **ProposedCardInfo** przechowuje podstawowe informacje o proponowanej karcie (nazwa, opis, ...). Ma takie same atrybuty, jak [**CardInfo**](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#cardinfo)

* Zamiast [**Card**](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#card) mamy **ProposedCard**
  
  **ProposedCard** Przechowuje informacje o konkretnych poziomach danej proponowanej karty. Ma takie same atrybuty, jak [**Card**](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#card)

* Zamiast [**CardLevelEffects**](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#cardleveleffects) mamy **ProposedCardLevelEffects** 
  
  **ProposedCardLevelEffects**  przechowuje informacje o efektach proponowanej karty na danym poziomie. Ma takie same atrybuty, jak [**CardLevelEffects**](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#cardleveleffects)

## Modele

### `ProposedCardInfo`

```python
class ProposedCardInfo(base_card_info_factory('proposed_content/cards/images/'))
```

`ProposedCardInfo` przechowuje podstawowe informacje o zaproponowanej karcie.

Dziedziczy pola z abstrakcyjnej karty [`BaseCardInfo`](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#basecardinfo) tworzonej w funkcji `base_card_info_factory`. (Dlaczego nie dziedziczy po prostu z `BaseCardInfo`? [Wytłumaczone tutaj](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#BaseCardInfo)).

### `ProposedCard`

```python
class ProposedCard(base_card_factory(ProposedCardInfo))
```

`ProposedCard` przechowuje informacje o danym poziomie proponowanej karty.

Dziedziczy pola z abstrakcyjnej karty [`BaseCard`](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#basecard) tworzonej w funkcji `base_card_factory`. (Dlaczego nie dziedziczy po prostu z `BaseCard`? [Wytłumaczone tutaj](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#BaseCard)).

### `ProposedCardLevelEffects`

```python
class ProposedCardLevelEffects(base_card_level_effects_factory(ProposedCard))
```

`ProposedCardLevelEffects` przechowuje informacje o tym, jakie efekty ma proponowane karta na danym poziomie.

Dziedziczy pola z abstrakcyjnej karty [`BaseCardLevelEffects`](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#basecardleveleffects) tworzonej w funkcji `base_card_level_effects_factory`. (Dlaczego nie dziedziczy po prostu z `BaseCardLevelEffects`? [Wytłumaczone tutaj](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#BaseCardLevelEffects)).

## Serializery

## Widoki