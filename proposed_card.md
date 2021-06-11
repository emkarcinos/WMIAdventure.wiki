Moduł odpowiedzialny za obsługę proponowanych karty tworzonych w Edytorze Kart. 

W przyszłości moduł ten będzie odpowiedzialny także za obsługę proponowanych historii do Trybu Adventure oraz proponowanych pytań do Quizów.

## Spis treści

* [Modele](#modele)
* [Serializery](#serializery)
* [Widoki](#widoki)

## Modele

### `ProposedCardInfo`

```python
class ProposedCardInfo(base_card_info_factory('proposed_content/cards/images/'))
```

`ProposedCardInfo` przechowuje podstawowe informacje o zaproponowanej karcie.

Dziedziczy z abstrakcyjnej karty `BaseCardInfo` tworzonej w funkcji `base_card_info_factory`. (Dlaczego nie dziedziczy po prostu z `BaseCardInfo`? [Wytłumaczone tutaj](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#BaseCardInfo)).

### `ProposedCard`

```python
class ProposedCard(base_card_factory(ProposedCardInfo))
```

`ProposedCard` przechowuje informacje o danym poziomie proponowanej karty.

Dziedziczy z abstrakcyjnej karty `BaseCard` tworzonej w funkcji `base_card_factory`. (Dlaczego nie dziedziczy po prostu z `BaseCard`? [Wytłumaczone tutaj](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#BaseCard)).

### `ProposedCardLevelEffects`

```python
class ProposedCardLevelEffects(base_card_level_effects_factory(ProposedCard))
```

`ProposedCardLevelEffects` przechowuje informacje o tym, jakie efekty ma proponowane karta na danym poziomie.

Dziedziczy z abstrakcyjnej karty `BaseCardLevelEffects` tworzonej w funkcji `base_card_level_effects_factory`. (Dlaczego nie dziedziczy po prostu z `BaseCardLevelEffects`? [Wytłumaczone tutaj](https://github.com/emkarcinos/WMIAdventure/wiki/Cards#BaseCardLevelEffects)).

## Serializery

## Widoki