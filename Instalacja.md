# Budowanie

Budowanie i uruchamianie całej aplikacji zautomatyzowne jest za pomocą *Docker compose* - wymagany [Docker](https://www.docker.com).

## Budowanie całego obrazu
```bash
cd ./WMIAdventure
docker-compose build
```
Zbuduje moduły `backend` i `frontend` z ich domyślnymi ustawieniami.

### Argumenty buildu
Jeżeli chcemy połączyć się do backendu z poza naszego komputera, lub wykorzystać inną bazę danych, obecna konfiguracja Dockera umożliwia dodanie następnych parametrów na koniec komendy `docker-compose`:
```
--build-arg API_URL=adres:port - adres backendu - wszystkie requesty wysyłane będą pod ten adres
--build-arg DB_SOURCE=(AZURE|localhost) - wybór bazy danych
--build-arg DB_PASSWD - hasło do bazy AZURE
--build-arg DJANGO_SECRET=sekret_do_django - Klucz SECRET_KEY używany do kryptografii w Django
--build-arg DJANGO_DEBUG=(True|False)
```
`--build-arg` powinien być dodawany przed każdym kolejnym parametrem.
# Uruchamianie
```
docker-compose up
```
Uruchomi serwer Django i frontend na localhost.

# Budowanie i uruchamianie bez Dockera / pojedyncze kontenery
Więcej w [[Backend]] i [[Frontend]]