# Instalacja OpenAleph na Ubuntu z użyciem Docker

Ten przewodnik opisuje instalację [OpenAleph](https://openaleph.org) — open
source'owej platformy do przechowywania, indeksowania i przeszukiwania dużych
zbiorów dokumentów i danych — na serwerze z Ubuntu, przy użyciu Docker i
Docker Compose.

> **Ważne.** OpenAleph to rozbudowany, wieloskładnikowy system przetwarzający
> potencjalnie wrażliwe materiały śledcze. Oficjalna dokumentacja wprost
> zaznacza, że przykładowy `docker-compose.yml` jest tylko punktem wyjścia i
> **nie należy go kopiować 1:1 na produkcję** bez przeglądu bezpieczeństwa,
> sieci i skalowania (zob. [docs/produkcja.md](produkcja.md)). Ten dokument
> prowadzi przez instalację testową/deweloperską oraz wskazuje, co trzeba
> dodatkowo zrobić przed wystawieniem instancji publicznie.

Źródła: [openaleph.org/docs](https://openaleph.org/docs/) oraz repozytorium
[github.com/openaleph/openaleph](https://github.com/openaleph/openaleph)
(pliki `docker-compose.example.yml`, `aleph.env.tmpl`, `Makefile` i
dokumentacja w katalogu `docs/dev-admin-guide/`).

## Spis treści

1. [Wymagania](#1-wymagania)
2. [Instalacja Docker i Docker Compose na Ubuntu](#2-instalacja-docker-i-docker-compose-na-ubuntu)
3. [Ustawienia systemowe wymagane przez Elasticsearch](#3-ustawienia-systemowe-wymagane-przez-elasticsearch)
4. [Przygotowanie katalogu i plików konfiguracyjnych](#4-przygotowanie-katalogu-i-plików-konfiguracyjnych)
5. [Konfiguracja `aleph.env`](#5-konfiguracja-alephenv)
6. [Uruchomienie stosu](#6-uruchomienie-stosu)
7. [Inicjalizacja bazy danych i indeksu](#7-inicjalizacja-bazy-danych-i-indeksu)
8. [Weryfikacja instalacji](#8-weryfikacja-instalacji)
9. [Pierwsze logowanie i konto administratora](#9-pierwsze-logowanie-i-konto-administratora)
10. [Rozwiązywanie problemów](#10-rozwiązywanie-problemów)
11. [Co dalej](#11-co-dalej)

## 1. Wymagania

### System operacyjny

- Ubuntu 22.04 LTS lub 24.04 LTS (dowolna aktualnie wspierana wersja LTS).
- Dostęp `sudo`/root do serwera.
- Publiczny adres IP / domena, jeśli instancja ma być dostępna spoza sieci
  lokalnej (patrz [docs/produkcja.md](produkcja.md) w kwestii TLS i reverse proxy).

### Zasoby sprzętowe

OpenAleph to nie jest lekka aplikacja — uruchamia własną bazę PostgreSQL,
klaster Elasticsearch i kilka procesów roboczych (workerów) do przetwarzania
dokumentów. Orientacyjne minimum dla małej instalacji testowej/pilotażowej:

| Zasób  | Minimum (test/dev) | Zalecane (produkcja, mały zespół) |
|--------|---------------------|-------------------------------------|
| CPU    | 2 rdzenie           | 4+ rdzenie                          |
| RAM    | 8 GB                | 16 GB+                              |
| Dysk   | 40 GB (SSD)         | zależnie od wolumenu danych, SSD    |

Elasticsearch domyślnie rezerwuje ok. 1 GB sterty JVM w konfiguracji
deweloperskiej (`ES_JAVA_OPTS=-Xms1g -Xmx1g`) — w środowisku produkcyjnym
dostosuj to do ilości danych i dostępnej pamięci RAM.

### Oprogramowanie

- Docker Engine (silnik kontenerów).
- Plugin Docker Compose v2 (polecenie `docker compose`, **nie** starsze
  samodzielne `docker-compose`).
- PostgreSQL w wersji minimum 13 (zalecana najnowsza, obecnie 17) —
  standardowo uruchamiany jako kontener, ale może być usługą zewnętrzną.
- Elasticsearch w wersji minimum 9, z wtyczką ICU Analysis — oficjalny obraz
  `ghcr.io/openaleph/elasticsearch` ma ją już wbudowaną.

## 2. Instalacja Docker i Docker Compose na Ubuntu

Poniższe kroki instalują Docker Engine z oficjalnego repozytorium Docker
(metoda zalecana przez Docker dla serwerów produkcyjnych).

```bash
# 1. Usuń stare/konfliktowe pakiety, jeśli istnieją
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do
  sudo apt-get remove -y $pkg
done

# 2. Zależności i klucz GPG repozytorium Docker
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 3. Dodaj repozytorium Docker
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 4. Zainstaluj Docker Engine, CLI i plugin Compose
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 5. (opcjonalnie) pozwól uruchamiać docker bez sudo bieżącemu użytkownikowi
sudo usermod -aG docker $USER
newgrp docker
```

Zweryfikuj instalację:

```bash
docker --version
docker compose version
docker run --rm hello-world
```

## 3. Ustawienia systemowe wymagane przez Elasticsearch

Elasticsearch wymaga zwiększonego limitu `vm.max_map_count`. Bez tej zmiany
kontener Elasticsearch nie wystartuje (lub padnie po chwili).

```bash
sudo sysctl -w vm.max_map_count=262144
```

Aby ustawienie przetrwało restart serwera, dodaj je na stałe:

```bash
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## 4. Przygotowanie katalogu i plików konfiguracyjnych

```bash
sudo mkdir -p /opt/openaleph
cd /opt/openaleph
```

Skopiuj do tego katalogu pliki `docker-compose.yml` i `aleph.env` — w tym
repozytorium znajdziesz gotowe wzorce w [`examples/docker-compose.yml`](../examples/docker-compose.yml)
oraz [`examples/aleph.env.example`](../examples/aleph.env.example). Zawsze
warto porównać je z aktualną wersją oficjalnego pliku referencyjnego w
repozytorium OpenAleph:
<https://github.com/openaleph/openaleph/blob/main/docker-compose.example.yml>,
ponieważ tagi obrazów i domyślne wartości mogą się zmieniać między wydaniami.

```bash
cp /ścieżka/do/tego/repo/examples/docker-compose.yml .
cp /ścieżka/do/tego/repo/examples/aleph.env.example ./aleph.env
```

## 5. Konfiguracja `aleph.env`

Otwórz plik `aleph.env` i uzupełnij co najmniej:

1. **`ALEPH_SECRET_KEY`** — losowy sekret, np.:

   ```bash
   openssl rand -hex 32
   ```

2. **`ALEPH_UI_URL`** — publiczny adres, pod którym instancja będzie
   dostępna (np. `https://aleph.twojadomena.pl/`).

3. **`OPENALEPH_DB_URI`** — connection string do bazy PostgreSQL. W
   przykładowym compose domyślne dane logowania to `aleph:aleph@postgres`
   — **zmień hasło** na produkcji.

4. Zdecyduj o modelu logowania:
   - `ALEPH_SINGLE_USER=true` — brak uwierzytelniania, tylko do szybkich
     testów lokalnych, **nigdy na produkcji**;
   - `ALEPH_ADMINS=twoj-email@domena.pl` — pierwszy zalogowany użytkownik z
     tym adresem e-mail automatycznie dostaje uprawnienia administratora
     (wymaga włączonego logowania hasłem lub OAuth).

Pełny opis wszystkich dostępnych zmiennych (OAuth, S3, e-mail, limity
API, replikacja indeksu, Sentry itd.) znajduje się w
[docs/konfiguracja.md](konfiguracja.md).

## 6. Uruchomienie stosu

```bash
cd /opt/openaleph
docker compose up -d
docker compose ps
```

Sprawdź logi Elasticsearch i poczekaj, aż status zdrowia (`health`) zmieni
się na `green` lub `yellow`:

```bash
docker compose logs -f elasticsearch
```

## 7. Inicjalizacja bazy danych i indeksu

Przy pierwszym uruchomieniu (świeża baza i pusty indeks) API i workery będą
zgłaszać błędy o brakujących migracjach bazy i indeksach Elasticsearch —
to oczekiwane. Zainicjalizuj (lub zaktualizuj) schemat, uruchamiając:

```bash
docker compose run --rm worker aleph upgrade
```

To polecenie należy uruchomić także po każdej aktualizacji wersji obrazów
(patrz [docs/produkcja.md](produkcja.md#aktualizacje)).

## 8. Weryfikacja instalacji

Po zakończeniu `aleph upgrade` i wystartowaniu wszystkich serwisów,
interfejs powinien być dostępny lokalnie pod:

```
http://localhost:8080
```

(W przykładowym `docker-compose.yml` z tego repozytorium port UI jest
związany tylko z `127.0.0.1`, żeby wymusić dostęp przez reverse proxy —
patrz [docs/produkcja.md](produkcja.md). Jeśli testujesz zdalnie przez SSH,
przekieruj port: `ssh -L 8080:localhost:8080 user@serwer`.)

Sprawdź też stan wszystkich kontenerów:

```bash
docker compose ps
```

Wszystkie serwisy powinny być w stanie `running`/`healthy`, bez ciągłych
restartów.

## 9. Pierwsze logowanie i konto administratora

- Jeśli ustawiłeś `ALEPH_SINGLE_USER=true`, każdy wchodzący na instancję
  jest automatycznie zalogowany jako administrator — bez ekranu logowania.
- W trybie standardowym: zarejestruj konto z adresem e-mail wymienionym w
  `ALEPH_ADMINS`, aby otrzymać uprawnienia administratora.
- Do logowania SSO skonfiguruj OAuth/OIDC (Google, Keycloak, Azure AD,
  Amazon Cognito) — zmienne `ALEPH_OAUTH*` opisane w
  [docs/konfiguracja.md](konfiguracja.md).

## 10. Rozwiązywanie problemów

**Elasticsearch nie startuje / restartuje się w pętli**
Sprawdź `vm.max_map_count` (krok 3) oraz logi:
```bash
docker compose logs elasticsearch
```

**Błędy "brak migracji" / "indeks nie istnieje" po starcie**
To normalne przy pierwszym uruchomieniu — wykonaj krok 7 (`aleph upgrade`).

**Port zajęty (np. 8080)**
```bash
sudo lsof -i :8080
```
Zmień mapowanie portu w `docker-compose.yml` lub zatrzymaj konflikującą
usługę.

**Problemy z uprawnieniami do woluminów**
```bash
sudo chown -R $USER:$USER /opt/openaleph
```

**Baza danych nie odpowiada**
```bash
docker compose ps postgres
docker compose logs postgres
```

## 11. Co dalej

- [docs/konfiguracja.md](konfiguracja.md) — pełny opis zmiennych środowiskowych.
- [docs/produkcja.md](produkcja.md) — reverse proxy, TLS, kopie zapasowe,
  aktualizacje, twardnienie (hardening) przed wystawieniem na produkcję.
- Oficjalna dokumentacja i wsparcie społeczności: [openaleph.org/docs](https://openaleph.org/docs/),
  forum [darc.social](https://darc.social).
