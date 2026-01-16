# OAuth2 SDK for PHP - Otodom API

## Wprowadzenie

Projekt ten ma na celu pomoc deweloperom w korzystaniu z Partner API (Otodom/OLX). SDK zapewnia kompleksowe narzędzia do zarządzania ogłoszeniami poprzez OAuth2 autoryzację.

## Zastosowane technologie

- **PHP 7.4+** - język programowania
- **Guzzle HTTP 7.3+** - klient HTTP do komunikacji z API
- **OAuth2 Client** - biblioteka do obsługi autoryzacji OAuth2
- **PHP Data Structures (php-ds)** - struktury danych
- **Docker** - konteneryzacja aplikacji
- **PHPUnit 6.0+** - framework do testów jednostkowych
- **Mockery** - biblioteka do mockowania w testach
- **PSR-4** - standard autoloadingu
- **Composer** - menedżer zależności PHP

## Wymagania

- PHP 7.4 lub nowszy
- Composer
- Docker (opcjonalnie, do uruchomienia lokalnego serwera)
- Rozszerzenie PHP: `ext-json`

## Instalacja

1. Sklonuj repozytorium:
```bash
git clone <repository-url>
cd demo_otodom-api
```

2. Zainstaluj zależności:
```bash
composer install
```

## Konfiguracja

### Utworzenie pliku konfiguracyjnego

Konieczne jest utworzenie pliku `config.json` w głównym katalogu projektu. W repozytorium znajduje się plik `config.json.example`, który pokazuje strukturę konfiguracji. Usuń rozszerzenie `.example` z pliku i zmień wartości na własne.

Parametry konfiguracyjne:

* `client_id` (wymagane): ID klienta OAuth2
* `client_secret` (wymagane): Sekret klienta OAuth2
* `api_key` (wymagane): Klucz API dostarczony przez OLX
* `base_url` (opcjonalne): Bazowy URL serwera OAuth2. Pozostaw puste, aby użyć domyślnego serwera OLX
* `oauth2_path` (opcjonalne): Ścieżka w URL wskazująca na zasoby OAuth2. Pozostaw puste, aby użyć domyślnej wartości dla OLX
* `user_agent` (opcjonalne): Nazwa Twojego CRM
* `code` (opcjonalne): Podczas inicjalizacji aplikacji musisz podać kod z przepływu OAuth2 Authorization Code Flow

### Uwaga: Nie zapomnij o kodzie

Podczas pierwszego uruchomienia projektu nie istnieje żaden `Token`. Z tego powodu plik konfiguracyjny musi zawierać pole `code` z kodem z przepływu OAuth2 Authorization Code Flow. Pamiętaj, że ten kod jest ważny tylko przez 60 sekund.

## Uruchomienie

### Lokalny serwer deweloperski

Projekt oferuje Dockerfile, który uruchamia lokalny serwer deweloperski na `localhost:8080` w celu testowania funkcjonalności demo. Zmiany w plikach automatycznie aktualizują lokalny serwer, gdy kontener jest uruchomiony.

#### Uruchomienie serwera z Docker

```shell
docker-compose up
```

#### Uruchomienie serwera z przebudową obrazu Docker

```shell
docker-compose up --build
```

## Struktura projektu

```
demo_otodom-api/
├── src/                    # Kod źródłowy
│   ├── Api/               # Klasy API
│   ├── Model/             # Modele danych
│   ├── Repository/        # Repozytoria
│   └── Service/           # Serwisy biznesowe
├── examples/               # Przykłady użycia
├── tests/                 # Testy jednostkowe
├── data/                  # Dane testowe
└── config.json.example    # Przykładowa konfiguracja
```

## Przykłady użycia

W folderze `/examples` znajdują się pliki pokazujące przykładowe użycie narzędzi dostępnych w tym repozytorium:

- `initialize.php` - inicjalizacja serwisu
- `syncMetadata.php` - synchronizacja metadanych
- `helpers.php` - funkcje pomocnicze

## Testy

Uruchomienie testów jednostkowych:

```bash
composer test
```

lub bezpośrednio:

```bash
phpunit
```

## Licencja

Projekt jest dostępny na licencji MIT. Szczegóły znajdują się w pliku `LICENSE.md`.
