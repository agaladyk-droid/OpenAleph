# Konfiguracja OpenAleph — opis zmiennych środowiskowych

OpenAleph konfiguruje się wyłącznie przez zmienne środowiskowe (plik
`aleph.env` ładowany przez Docker Compose), nadpisujące domyślne wartości
zdefiniowane w kodzie (`aleph/settings.py`). Nigdy nie edytuj domyślnych
ustawień w kodzie — wszystko ustawiaj przez `aleph.env`.

Wzorcowy plik znajdziesz w [`examples/aleph.env.example`](../examples/aleph.env.example).
Poniżej opis najważniejszych grup zmiennych — pełna, autorytatywna lista
zawsze znajduje się w oficjalnej dokumentacji:
[openaleph.org/docs](https://openaleph.org/docs/) → *Deploy & Contribute* →
*Configuration reference*.

## Konwencje

- Wartości logiczne: `true`, `yes`, `1` (bez rozróżniania wielkości liter) = prawda.
- Listy: domyślnie rozdzielane przecinkiem (niektóre zmienne używają innego
  separatora — zaznaczone przy danej zmiennej).
- Zmienne z prefiksem `ALEPH_` dotyczą głównie aplikacji (Flask/UI/logika
  biznesowa), zmienne z prefiksem `OPENALEPH_` dotyczą nowszych,
  wydzielonych bibliotek (`openaleph-search`, `openaleph-procrastinate`).

## 1. Wymagane do uruchomienia

| Zmienna | Opis |
|---|---|
| `ALEPH_SECRET_KEY` | Losowy sekret do podpisywania sesji i tokenów. **Wymagany.** |
| `OPENALEPH_DB_URI` (lub starsze `ALEPH_DATABASE_URI`) | Connection string PostgreSQL, format `postgresql://user:hasło@host:port/baza`. **Wymagany.** |

## 2. Tożsamość i wygląd instancji

| Zmienna | Domyślnie | Opis |
|---|---|---|
| `ALEPH_APP_TITLE` | `OpenAleph` | Nazwa wyświetlana w UI i tytule strony |
| `ALEPH_APP_NAME` | `aleph` | Slug używany m.in. w nazwie indeksu Elasticsearch |
| `ALEPH_UI_URL` | `http://localhost:8080/` | Publiczny adres UI (wpływa na linki w e-mailach i wymuszanie HTTPS) |
| `ALEPH_LOGO` / `ALEPH_LOGO_AR` / `ALEPH_FAVICON` | domyślne assety | Własne logo / favicon (ścieżka lub URL) |
| `ALEPH_APP_BANNER` | brak | Statyczny komunikat na górze każdej strony |
| `ALEPH_APP_MESSAGES_URL` | brak | Alternatywa dla banera — endpoint JSON z komunikatami |
| `ALEPH_UI_LANGUAGES` | `ru,es,de,en,ar,fr` | Dostępne języki interfejsu |

## 3. Bezpieczeństwo i sieć

| Zmienna | Domyślnie | Opis |
|---|---|---|
| `ALEPH_FORCE_HTTPS` | `true`, jeśli `ALEPH_UI_URL` zaczyna się od `https` | Wymusza HTTPS |
| `ALEPH_URL_SCHEME` | pochodna `ALEPH_FORCE_HTTPS` | Schemat używany przy generowaniu linków |
| `ALEPH_CONTENT_POLICY` | permisywna domyślna CSP | Nagłówek Content-Security-Policy |
| `ALEPH_CORS_ORIGINS` | `*` (separator `\|`) | Dozwolone originy CORS |
| `ALEPH_DEBUG` | `false` | Tryb debugowania — **nigdy nie włączaj na produkcji** |
| `ALEPH_MAINTENANCE` | `false` | Tryb tylko-do-odczytu (przydatne razem z `ALEPH_APP_BANNER` przy pracach serwisowych) |

## 4. Uwierzytelnianie i autoryzacja

| Zmienna | Domyślnie | Opis |
|---|---|---|
| `ALEPH_SINGLE_USER` | `false` | Wyłącza całe uwierzytelnianie, każdy = admin. **Tylko dev.** |
| `ALEPH_REQUIRE_LOGGED_IN` | `false` | Wymusza logowanie do wszystkiego, wyłącza anonimowe przeglądanie |
| `ALEPH_PASSWORD_LOGIN` | `true`, jeśli OAuth wyłączony | Logowanie hasłem |
| `ALEPH_ADMINS` | pusto | Adresy e-mail (przecinki) automatycznie z rolą administratora |
| `ALEPH_SESSION_EXPIRE` | zależnie od trybu | Czas ważności sesji w sekundach |

### OAuth / OpenID Connect

| Zmienna | Opis |
|---|---|
| `ALEPH_OAUTH` | Włącza logowanie przez OAuth/OIDC |
| `ALEPH_OAUTH_HANDLER` | `oidc`, `keycloak`, `google`, `cognito`, `azure` lub własny plugin |
| `ALEPH_OAUTH_KEY` / `ALEPH_OAUTH_SECRET` | Dane klienta od dostawcy tożsamości |
| `ALEPH_OAUTH_METADATA_URL` | URL discovery OIDC, np. `https://accounts.google.com/.well-known/openid-configuration` |
| `ALEPH_OAUTH_ADMIN_GROUP` | Nazwa grupy OAuth, której członkowie dostają rolę admina |

## 5. Przechowywanie plików (Archive)

| Zmienna | Domyślnie | Opis |
|---|---|---|
| `ARCHIVE_TYPE` | `file` | `file` (lokalny system plików), `s3` lub Google Cloud Storage |
| `ARCHIVE_PATH` | — | Ścieżka montowania przy `ARCHIVE_TYPE=file` |
| `ARCHIVE_BUCKET`, `AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | — | Konfiguracja S3 (klucze można pominąć przy uwierzytelnianiu przez rolę IAM) |

Pliki źródłowe są przechowywane pod kluczem będącym sumą `sha1` treści, w
strukturze prefiksów `aa/bb/cc/aabbcc.../data`.

## 6. Baza danych PostgreSQL

OpenAleph używa **wyłącznie PostgreSQL** (lub silników kompatybilnych), w
trzech rolach — dla małych/średnich instalacji wszystkie trzy mogą wskazywać
na tę samą bazę:

| Zmienna | Rola |
|---|---|
| `OPENALEPH_DB_URI` (dawniej `ALEPH_DATABASE_URI`) | Dane aplikacji: użytkownicy, grupy, uprawnienia, metadane kolekcji, tabela `documents` |
| `FTM_FRAGMENTS_URI` | Dane encji w formacie [FollowTheMoney](https://followthemoney.tech) — źródło prawdy dla Elasticsearch, może urosnąć do wielu TB |
| `PROCRASTINATE_DB_URI` | Kolejka zadań ([Procrastinate](https://procrastinate.readthedocs.io/)) — dużo odczytów/zapisów przy wielu workerach |

Minimalna wersja PostgreSQL to **13**, zalecana najnowsza (obecnie 17).

Dodatkowe strojenie puli połączeń: `ALEPH_SQLALCHEMY_POOL_SIZE` (domyślnie
`5`), `ALEPH_SQLALCHEMY_POOL_RECYCLE` (domyślnie `3600` s),
`ALEPH_SQLALCHEMY_POOL_TIMEOUT` (domyślnie `30` s).

## 7. Elasticsearch

| Zmienna | Domyślnie | Opis |
|---|---|---|
| `OPENALEPH_ELASTICSEARCH_URI` (dawniej `OPENALEPH_SEARCH_URI`) | `http://localhost:9200` | Adres węzła (lub JSON-owa lista węzłów, round-robin) |
| `ALEPH_INDEX_PREFIX` | = `ALEPH_APP_NAME` | Prefiks nazw indeksów (przydatne przy wielu instancjach na jednym klastrze) |
| `ALEPH_INDEX_REPLICAS` / `OPENALEPH_SEARCH_INDEX_REPLICAS` | `0` | Liczba replik shardów |
| `OPENALEPH_SEARCH_INDEX_SHARDS` | `10` | Liczba shardów podstawowych |

Minimalna wersja Elasticsearch to **9**, wymagana jest wtyczka **ICU
Analysis** — oficjalny obraz `ghcr.io/openaleph/elasticsearch` ma ją już
wbudowaną. Cały indeks można w każdej chwili odbudować z bazy PostgreSQL
(`FTM_FRAGMENTS_URI`) poleceniem reindeksującym.

## 8. Cache — Redis

| Zmienna | Domyślnie | Opis |
|---|---|---|
| `REDIS_URL` | `redis://redis:6379/0` | Warstwa cache; nie musi być trwała (persistent) |

## 9. Poczta (powiadomienia, reset hasła)

`ALEPH_MAIL_FROM`, `ALEPH_MAIL_HOST`, `ALEPH_MAIL_USERNAME`,
`ALEPH_MAIL_PASSWORD`, `ALEPH_MAIL_PORT` (domyślnie `465`),
`ALEPH_MAIL_TLS` (domyślnie `true`), `ALEPH_MAIL_SSL` (domyślnie `false`),
`ALEPH_MAIL_DEBUG`.

## 10. Treść i lokalizacja

| Zmienna | Domyślnie | Opis |
|---|---|---|
| `ALEPH_OCR_DEFAULTS` | `eng` | Domyślny język OCR (kod ISO 639-3) |
| `ALEPH_DEFAULT_LANGUAGE` | `en` | Domyślny język treści/UI |
| `ALEPH_RESULT_HIGHLIGHT` | `true` | Podświetlanie dopasowań w wynikach wyszukiwania |
| `ALEPH_MAX_EXPAND_ENTITIES` | `200` | Maks. liczba rozwijanych powiązanych encji na właściwość |

## 11. Limity i eksport

| Zmienna | Domyślnie | Opis |
|---|---|---|
| `ALEPH_API_RATE_LIMIT` | `30`/min | Limit zapytań API dla anonimowych użytkowników |
| `EXPORT_MAX_SIZE` | `1073741824` (1 GB) | Maks. rozmiar eksportu |
| `EXPORT_MAX_RESULTS` | `100000` | Maks. liczba wyników w eksporcie |

## 12. Monitoring i logowanie

| Zmienna | Domyślnie | Opis |
|---|---|---|
| `LOG_FORMAT` | — | `TEXT` lub `JSON` |
| `SENTRY_DSN` | pusto | Włącza raportowanie błędów do Sentry |
| `SENTRY_ENVIRONMENT` | pusto | Etykieta środowiska w Sentry (np. `production`) |
| `PROMETHEUS_ENABLED` / `PROMETHEUS_PORT` | `false` / `9100` | Metryki Prometheus |

## 13. Analiza dokumentów (ftm-analyze / ingest-file)

| Zmienna | Domyślnie | Opis |
|---|---|---|
| `FTM_ANALYZE_NER_ENGINE` | `spacy` | Silnik NER: `spacy` (szybki), `flair` (dokładniejszy, wolniejszy), `bert` (najdokładniejszy, najwolniejszy) |
| `FTM_ANALYZE_NER_DEFAULT_LANG` | `eng` | Domyślny język dla rozpoznawania encji (NER) |
| `FTM_TRANSLATE_SOURCE_LANGUAGE` / `FTM_TRANSLATE_TARGET_LANGUAGE` | — | Języki dla usługi tłumaczenia (`ftm-translate`) |
| `INGESTORS_CONVERT_TIMEOUT` | `300` s | Timeout konwersji dokumentów (headless LibreOffice) |
| `INGESTORS_TIKA_FALLBACK` | `false` | Użycie Apache Tika jako zapasowego ekstraktora tekstu |

## Przykłady

### Minimalna konfiguracja produkcyjna

```bash
ALEPH_SECRET_KEY=wygenerowany-losowy-sekret
OPENALEPH_DB_URI=postgresql://aleph:silne-haslo@postgres:5432/aleph

ALEPH_APP_TITLE=Moja instancja OpenAleph
ALEPH_UI_URL=https://aleph.przyklad.pl/

ALEPH_MAIL_FROM=noreply@przyklad.pl
ALEPH_MAIL_HOST=smtp.przyklad.pl
ALEPH_MAIL_USERNAME=smtp-user
ALEPH_MAIL_PASSWORD=smtp-haslo

ALEPH_ADMINS=admin@przyklad.pl
```

### Logowanie przez OAuth/OIDC

```bash
ALEPH_OAUTH=true
ALEPH_OAUTH_HANDLER=oidc
ALEPH_OAUTH_KEY=client-id
ALEPH_OAUTH_SECRET=client-secret
ALEPH_OAUTH_METADATA_URL=https://idp.przyklad.pl/.well-known/openid-configuration
ALEPH_OAUTH_ADMIN_GROUP=aleph-admins
ALEPH_PASSWORD_LOGIN=false
```

### Środowisko deweloperskie (lokalnie)

```bash
ALEPH_SECRET_KEY=dev-nieprodukcyjny-sekret
ALEPH_DEBUG=true
ALEPH_SINGLE_USER=true
OPENALEPH_DB_URI=postgresql://aleph:aleph@localhost/aleph
```

## Zobacz też

- [docs/instalacja.md](instalacja.md) — instalacja krok po kroku
- [docs/produkcja.md](produkcja.md) — reverse proxy, TLS, backup, aktualizacje
