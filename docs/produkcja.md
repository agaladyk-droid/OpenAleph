# OpenAleph na produkcji — reverse proxy, backup, aktualizacje

Ten dokument uzupełnia [docs/instalacja.md](instalacja.md) o elementy
niezbędne przed wystawieniem instancji OpenAleph poza sieć lokalną.

> Oficjalna dokumentacja OpenAleph zaznacza wprost: platforma przechowuje
> potencjalnie wrażliwe materiały śledcze, a jej wdrożenie produkcyjne
> wymaga wiedzy o infrastrukturze, skalowaniu usług i zabezpieczeniu
> serwisów wystawionych do internetu. Przykładowy `docker-compose.yml` to
> **wyłącznie punkt startowy** — nie kopiuj go bez przeglądu.

## Architektura usług (skrót)

| Usługa | Obraz | Rola |
|---|---|---|
| `postgres` | `postgres:17` | Baza danych aplikacji, encji (FTM) i kolejki zadań |
| `elasticsearch` | `ghcr.io/openaleph/elasticsearch` | Indeks pełnotekstowy (odtwarzalny z PostgreSQL) |
| `redis` | `redis:alpine` | Cache aplikacji (nie musi być trwały) |
| `ingest` | `ghcr.io/openaleph/ingest-file` | Import i ekstrakcja treści/OCR z dokumentów |
| `analyze` | `ghcr.io/openaleph/ftm-analyze` | Rozpoznawanie encji (NER), detekcja języka |
| `worker` | `ghcr.io/openaleph/openaleph` | Indeksowanie, cross-referencing, zadania administracyjne |
| `api` | `ghcr.io/openaleph/openaleph` | API Flask (gunicorn), obsługiwane przez UI |
| `ui` | `ghcr.io/openaleph/aleph-ui` | Statyczny frontend (nginx) + reverse pass-through do API |

> **Uwaga.** Oficjalna dokumentacja zaleca, aby w większych wdrożeniach
> PostgreSQL i Elasticsearch działały *poza* Dockerem, jako usługi na
> osobnych maszynach, dedykowane do tego celu i odpowiednio strojone.

Więcej workerów `worker`/`ingest`/`analyze` = szybsze przetwarzanie równoległe.
Dla małych wdrożeń 2–3 repliki workera aplikacyjnego zwykle wystarczają; przy
większej skali warto rozdzielić różne kolejki zadań na dedykowane workery
(zob. dokumentację biblioteki `openaleph-procrastinate`).

## Reverse proxy i TLS

Kontener `ui` powinien być dostępny wyłącznie z `localhost` (tak jak w
[`examples/docker-compose.yml`](../examples/docker-compose.yml), gdzie port
jest związany z `127.0.0.1:8080`), a ruch z internetu ma trafiać przez
reverse proxy terminujący TLS.

Przykład z **nginx** i certyfikatem Let's Encrypt (Certbot):

```bash
sudo apt-get install -y nginx certbot python3-certbot-nginx
```

Przykładowa konfiguracja `/etc/nginx/sites-available/aleph.conf`:

```nginx
server {
    listen 80;
    server_name aleph.przyklad.pl;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # duże wysyłki dokumentów
        client_max_body_size 0;
        proxy_read_timeout 300s;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/aleph.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d aleph.przyklad.pl
```

Alternatywnie: [Caddy](https://caddyserver.com/) automatycznie obsłuży TLS
przy minimalnej konfiguracji (`Caddyfile`), lub [Traefik](https://traefik.io/)
jeśli wolisz konfigurację reverse proxy jako kontener obok stosu OpenAleph.

Po skonfigurowaniu proxy ustaw w `aleph.env`:

```bash
ALEPH_UI_URL=https://aleph.przyklad.pl/
```

(`ALEPH_FORCE_HTTPS` włączy się automatycznie, bo URL zaczyna się od `https`.)

## Twardnienie (hardening) — checklista

- [ ] `ALEPH_SINGLE_USER=false` — tryb bez uwierzytelniania tylko lokalnie/w testach.
- [ ] `ALEPH_DEBUG=false` — debug ujawnia szczegóły błędów.
- [ ] Silne, unikalne hasło do PostgreSQL (nie zostawiaj `aleph`/`aleph`).
- [ ] `ALEPH_SECRET_KEY` wygenerowany losowo, przechowywany jak sekret (nie w repozytorium).
- [ ] Porty baz danych (`postgres`, `elasticsearch`, `redis`) niewystawione
      publicznie — w przykładowym compose nie mają w ogóle `ports:`, więc są
      dostępne tylko wewnątrz sieci Dockera.
- [ ] TLS wymuszony na reverse proxy, przekierowanie HTTP → HTTPS.
- [ ] Regularne kopie zapasowe (patrz niżej) i przetestowane odtwarzanie.
- [ ] Aktualizowane obrazy i system operacyjny (patrz sekcja Aktualizacje).
- [ ] Jeśli używasz OAuth/SSO — rozważ `ALEPH_PASSWORD_LOGIN=false`, by
      wymusić logowanie przez centralnego dostawcę tożsamości.

## Kopie zapasowe

Strategia backupu to kompromis między dostępnością, czasem odzyskiwania i
kosztem. Minimalny, wystarczający zestaw do backupu to:

1. **Archive** (pliki źródłowe) — katalog/wolumin `archive-data`
   (lub bucket S3, jeśli używasz `ARCHIVE_TYPE=s3`).
2. **PostgreSQL** — pełny zrzut bazy (`pg_dump`/`pg_basebackup`).

Indeks Elasticsearch **nie wymaga backupu** — można go w całości odtworzyć z
danych w PostgreSQL (encje FTM są tam "źródłem prawdy").

Przykładowy zrzut bazy z kontenera:

```bash
docker compose exec postgres pg_dump -U aleph -d aleph | gzip > backup-$(date +%F).sql.gz
```

Przykładowa kopia katalogu Archive (przy `ARCHIVE_TYPE=file`):

```bash
docker run --rm -v openaleph_archive-data:/data -v $(pwd):/backup \
  alpine tar czf /backup/archive-$(date +%F).tar.gz -C /data .
```

Dla wdrożeń o wysokiej dostępności rozważ dodatkowo replikację bucketu
Archive, replikację PostgreSQL (streaming replication) i replikację
Elasticsearch — pozwala to na szybkie przełączenie (fail-over) na replikę
zamiast czekania na odtworzenie z backupu.

## Aktualizacje

1. Zapoznaj się z release notes / [historią wersji OpenAleph](https://openaleph.org/docs/)
   — niektóre wydania (np. 5.0 → 5.1) wymagają reindeksowania danych ze
   względu na zmiany w strukturze indeksu Elasticsearch.
2. Wykonaj backup (patrz wyżej) przed każdą aktualizacją.
3. Zaktualizuj tag obrazu (`ALEPH_TAG`) w `docker-compose.yml`/`.env` i
   pobierz nowe obrazy:

   ```bash
   docker compose pull
   docker compose up -d
   ```

4. Uruchom migracje bazy i ewentualną aktualizację indeksu:

   ```bash
   docker compose run --rm worker aleph upgrade
   ```

5. Jeśli wydanie wymaga reindeksowania (patrz release notes), wykonaj je
   zgodnie z instrukcją danej wersji — indeks można bezpiecznie budować od
   nowa równolegle do działającej instancji, ponieważ dane źródłowe leżą w
   PostgreSQL.
6. Migracja z bardzo starych wersji (Aleph 3.x/4.x) wymaga dodatkowych
   kroków opisanych w oficjalnej dokumentacji migracyjnej — w razie
   wątpliwości poproś o pomoc na forum [darc.social](https://darc.social).

## Monitoring

- `SENTRY_DSN` — raportowanie wyjątków/błędów aplikacji do Sentry.
- `PROMETHEUS_ENABLED=true` + `PROMETHEUS_PORT` — metryki do zbierania przez
  Prometheus/Grafana.
- `docker compose logs -f <serwis>` oraz `LOG_FORMAT=JSON` — ułatwia
  przesyłanie logów do centralnego systemu (np. Loki, ELK).

## Zobacz też

- [docs/instalacja.md](instalacja.md)
- [docs/konfiguracja.md](konfiguracja.md)
- Oficjalna dokumentacja: [openaleph.org/docs](https://openaleph.org/docs/)
- Społeczność i pomoc: [darc.social](https://darc.social)
