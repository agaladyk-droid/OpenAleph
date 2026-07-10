# OpenAleph

Dokumentacja instalacji i konfiguracji [OpenAleph](https://openaleph.org) na
Ubuntu z użyciem Docker.

## Dokumentacja

- [Instalacja na Ubuntu + Docker](docs/instalacja.md) — instalacja krok po
  kroku: wymagania, Docker, uruchomienie stosu, inicjalizacja bazy i indeksu.
- [Konfiguracja](docs/konfiguracja.md) — opis zmiennych środowiskowych
  (`aleph.env`): uwierzytelnianie, przechowywanie plików, baza danych,
  Elasticsearch, poczta, monitoring.
- [Wdrożenie produkcyjne](docs/produkcja.md) — reverse proxy i TLS, kopie
  zapasowe, aktualizacje, twardnienie konfiguracji.

## Przykładowe pliki

- [`examples/docker-compose.yml`](examples/docker-compose.yml)
- [`examples/aleph.env.example`](examples/aleph.env.example)

## Źródła

Ta dokumentacja opiera się na oficjalnej dokumentacji projektu
([openaleph.org/docs](https://openaleph.org/docs/)) oraz repozytorium
[github.com/openaleph/openaleph](https://github.com/openaleph/openaleph).
OpenAleph jest utrzymywany przez [Data and Research Center (DARC)](https://dataresearchcenter.org)
jako otwarty fork zarzuconego projektu Aleph.