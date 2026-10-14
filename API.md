# API

HTTP-эндпоинты веб-морды `bridge-webui`.

## Аутентификация

Все эндпоинты требуют HTTP Basic Auth, если переменная `WEB_PASSWORD` задана (а она задана всегда, устанавливается `install.sh`). Если `WEB_PASSWORD` пуста — аутентификация отключена.

**Логин:** любой (например, `admin`).
**Пароль:** из `/etc/bridge-webui.env`.

Пример запроса с аутентификацией:

```bash
curl -u admin:<пароль> http://127.0.0.1:8080/api/state
```

## Список эндпоинтов

| Метод | Путь | Что делает |
|---|---|---|
| GET | `/` | Страница «Мосты» |
| GET | `/metrics` | Страница «Мониторинг» |
| GET | `/api/state` | JSON-список мостов |
| GET | `/api/metrics` | JSON-метрики всех хостов |
| POST | `/api/add` | Добавить мост |
| POST | `/api/remove` | Удалить мост |
| POST | `/api/test/<name>` | Прогнать тест моста |

## GET /api/state

Возвращает список всех мостов с их состоянием.

**Пример запроса:**

```bash
curl -u admin:<пароль> http://127.0.0.1:8080/api/state
```

**Пример ответа:**

```json
{
  "ok": true,
  "external_host": "31.128.43.79",
  "bridges": [
    {
      "name": "gitea",
      "vpn_port": 3000,
      "dest_ip": "192.168.50.3",
      "dest_port": 3000,
      "external_port": 3000,
      "pi_active": true,
      "pi_exists": true,
      "ext_exists": true,
      "status": "ok"
    },
    {
      "name": "ssh",
      "vpn_port": 8022,
      "dest_ip": "127.0.0.1",
      "dest_port": 22,
      "external_port": 8022,
      "pi_active": true,
      "pi_exists": true,
      "ext_exists": true,
      "status": "ok"
    }
  ]
}
```

**Возможные значения `status`:**

| Значение | Что означает |
|---|---|
| `ok` | Мост есть и на Малинке, и на внешнем, всё активно |
| `warn` | DNAT есть, но socat на Малинке не активен |
| `missing-ext` | socat на Малинке есть, DNAT на внешнем нет |
| `missing-pi` | DNAT есть, socat-сервиса на Малинке нет |

## GET /api/metrics

Возвращает метрики всех хостов из `MONITOR_HOSTS`.

**Пример запроса:**

```bash
curl -u admin:<пароль> http://127.0.0.1:8080/api/metrics
```

**Пример ответа:**

```json
{
  "ok": true,
  "ts": 1728901234567,
  "hosts": [
    {
      "name": "morozovka-rpi",
      "host": "localhost",
      "role": "шлюз",
      "ok": true,
      "error": null,
      "hostname": "morozovka-rpi",
      "uptime": 93600,
      "load": "0.36 0.32 0.27",
      "cores": 4,
      "cpu_pct": 31.7,
      "mem_total_kb": 927744,
      "mem_used_kb": 268904,
      "mem_pct": 29.0,
      "disk_total_kb": 14432256,
      "disk_used_kb": 4833280,
      "disk_pct": 33,
      "temp_c": 67,
      "net_rx": 43410215936,
      "net_tx": 29864017920,
      "top": "python:7.1;openvpn:6.2;socat:0.6"
    },
    {
      "name": "morozovka-super",
      "host": "192.168.50.2",
      "role": "сервер",
      "ok": false,
      "error": "timeout"
    }
  ]
}
```

**Поля для онлайн-хоста:** все метрики из `collector.sh`.

**Поля для оффлайн-хоста:** только `name`, `host`, `role`, `ok: false`, `error`.

## POST /api/add

Добавляет мост (создаёт PI-сторону на Малинке и EXT-сторону на внешнем сервере).

**Тело запроса (JSON):**

```json
{
  "name": "webapp-srv3",
  "dest_ip": "192.168.50.3",
  "dest_port": 5000,
  "vpn_port": 5050,
  "external_port": 5050
}
```

**Пример запроса:**

```bash
curl -u admin:<пароль> -X POST http://127.0.0.1:8080/api/add \
  -H "Content-Type: application/json" \
  -d '{
    "name": "webapp-srv3",
    "dest_ip": "192.168.50.3",
    "dest_port": 5000,
    "vpn_port": 5050,
    "external_port": 5050
  }'
```

**Пример ответа:**

```json
{
  "ok": true,
  "message": "Мост webapp-srv3 добавлен"
}
```

**Что делает сервер:**

1. Проверяет входные данные (имя латиницей, IP корректный, порты в диапазоне 1-65535).
2. Проверяет, что unit-файл ещё не существует.
3. Проверяет, что VPN-порт свободен на Малинке.
4. Создаёт `/etc/systemd/system/socat-<имя>.service`.
5. Запускает сервис, проверяет, что он активен.
6. По SSH заходит на внешний сервер, добавляет 4 правила iptables, сохраняет через `netfilter-persistent save`.
7. При ошибке на любом шаге — откатывает изменения.

## POST /api/remove

Удаляет мост (удаляет PI-сторону на Малинке и EXT-сторону на внешнем сервере).

**Тело запроса (JSON):**

```json
{
  "name": "webapp-srv3"
}
```

**Пример запроса:**

```bash
curl -u admin:<пароль> -X POST http://127.0.0.1:8080/api/remove \
  -H "Content-Type: application/json" \
  -d '{"name": "webapp-srv3"}'
```

**Пример ответа:**

```json
{
  "ok": true,
  "message": "Мост webapp-srv3 удалён"
}
```

## POST /api/test/<name>

Прогоняет тест цепочки для конкретного моста.

**Пример запроса:**

```bash
curl -u admin:<пароль> -X POST http://127.0.0.1:8080/api/test/webapp-srv3
```

**Пример ответа:**

```json
{
  "ok": true,
  "checks": [
    {
      "name": "socat на Малинке",
      "ok": true,
      "detail": "активен"
    },
    {
      "name": "Порт 5050 на Малинке",
      "ok": true,
      "detail": "users:((\"socat\",pid=6123,fd=5))"
    },
    {
      "name": "Доступ к 192.168.50.3:5000",
      "ok": true,
      "detail": "Connection to 192.168.50.3 5000 port [tcp/*] succeeded!"
    },
    {
      "name": "DNAT на внешнем",
      "ok": true,
      "detail": "порт 5050"
    },
    {
      "name": "Внешний -> 10.8.0.2:5050",
      "ok": true,
      "detail": "Connection to 10.8.0.2 5050 port [tcp/*] succeeded!"
    }
  ]
}
```

**Поле `ok` у верхнего объекта:** `true`, если все 5 проверок прошли. `false`, если хотя бы одна упала.

## Что читать дальше

- [Веб-интерфейс](Веб-интерфейс)
