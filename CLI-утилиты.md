# CLI-утилиты

Справочник по скриптам проекта.

## Обзор

| Скрипт | Запускается где | Что делает |
|---|---|---|
| `install.sh` | Малинка | Полная установка проекта |
| `install-web.sh` | Малинка | Установка веб-морды |
| `uninstall.sh` | Малинка | Удаление |
| `scripts/add-service.sh` | Малинка | Применение сервисов |
| `scripts/status.sh` | Малинка | Статус всех компонентов |
| `scripts/pi-setup.sh` | Малинка | Вызывается из `install.sh` |
| `scripts/remote-setup.sh` | Внешний сервер | Вызывается из `install.sh` |
| `scripts/lib.sh` | — | Общие функции (source-ится) |
| `web/manage.py` | Малинка | Управление БД и пользователями |

## install.sh

Главный установщик. Запускается от root на Малинке.

```bash
sudo ./install.sh
```

**Что делает:**

1. Проверяет `config.env`.
2. Проверяет, что `eth0` имеет IP `PI_LAN_IP`.
3. Генерирует SSH-ключ (если его нет) и копирует его на внешний сервер.
4. Загружает `remote-setup.sh` на внешний сервер и запускает его.
5. Скачивает клиентские файлы OpenVPN.
6. Рендерит `client.conf` и ставит его на Малинку.
7. Запускает `scripts/pi-setup.sh` локально.
8. Запускает `scripts/add-service.sh` для применения сервисов.
9. Показывает итоговый статус.

**Идемпотентен** — можно запускать повторно, если что-то пошло не так.

## install-web.sh

Установка веб-морды.

```bash
sudo ./install-web.sh
```

**Что делает:**

1. Ставит пакеты (`python3-venv`, `rsync`, `netcat-openbsd`, `openssl`).
2. Копирует проект в `/opt/morozovka-bridge`.
3. Генерирует `WEB_SECRET` и дописывает в `config.env`.
4. Создаёт `.venv` и ставит Python-зависимости.
5. Инициализирует SQLite-БД.
6. Импортирует сервисы из `config.env` в БД.
7. Ставит и запускает `morozovka-web.service`.
8. Проверяет `healthz`.

**Идемпотентен** — можно запускать повторно. БД сохраняется.

## uninstall.sh

Полное удаление.

```bash
sudo ./uninstall.sh
```

**Что удаляет:**

- На Малинке: `socat@*`, OpenVPN-клиент, `sysctl.d/99-vuz-bridge.conf`.
- На внешнем сервере: Nginx-конфиги `vuz-*.conf`, OpenVPN-сервер, PKI,
  `iptables` правила проекта.

**Что НЕ удаляет:**

- Firewall-правила на внешнем сервере (открытые порты).
- Существующие сертификаты Let's Encrypt.
- Существующий Nginx-конфиг на стандартных портах.

Спрашивает подтверждение перед запуском.

## add-service.sh

Применение сервисов из `config.env` на Малинке и внешнем сервере.
Идемпотентен. Именно его вызывает веб-морда после каждого изменения.

```bash
sudo ./scripts/add-service.sh
```

**Что делает:**

1. Проверяет SSH-доступ к внешнему серверу.
2. Для каждого сервиса в `SERVICES`:
   - создаёт `/etc/vuz-bridge/services/<имя>.env` на Малинке,
   - запускает `systemctl restart socat@<имя>`,
   - рендерит Nginx-конфиг и загружает его на внешний сервер,
   - для `http` — в `sites-available/`, для `tcp` — в `stream.d/`.
3. Удаляет Nginx-конфиги `vuz-*`, которых больше нет в `config.env`.
4. Валидирует Nginx (`nginx -t`) и перезагружает его.

**Вывод:**

```
[*] SSH-соединение с внешним сервером есть
[*] Настраиваем socat-сервисы на Малинке
[+]   socat@gittea → 192.168.50.2:3000 (VPN :8080)
[+]   socat@webapp → 192.168.50.2:9999 (VPN :8081)
[*] Настраиваем Nginx на внешнем сервере
[+]   nginx http vuz-gittea: 8080 → 10.8.0.2:8080
[+]   nginx http vuz-webapp: 9654 → 10.8.0.2:8081
[+] Nginx перезагружен
[+] Готово. Проверьте: sudo ./scripts/status.sh
```

## status.sh

Краткий статус всех компонентов.

```bash
sudo ./scripts/status.sh
```

Показывает:

- Состояние OpenVPN-клиента на Малинке.
- Наличие `tun0` и его IP.
- Состояние каждого `socat@<имя>`.
- Состояние OpenVPN-сервера и Nginx на внешнем сервере.
- Доступность Малинки с внешнего сервера по VPN.
- Список сервисов с адресами.

## scripts/lib.sh

Не запускается напрямую. Содержит функции, которые используют другие
скрипты:

- `log`, `ok`, `warn`, `err`, `die` — цветной вывод.
- `require_root` — проверка на root.
- `load_config` — загрузка `config.env`.
- `validate_services` — проверка массива `SERVICES`.
- `ssh_remote`, `scp_to_remote`, `scp_from_remote` — SSH-утилиты.

## web/manage.py

CLI для управления БД и пользователями. Используется, если веб-морда
недоступна или нужно сделать что-то массово.

```bash
cd /opt/morozovka-bridge
PY=./web/.venv/bin/python
```

### init-db

Создаёт таблицы в БД (идемпотентно).

```bash
$PY -m web.manage init-db
```

### import

Импортирует сервисы из `config.env` в БД. Существующие не трогает.

```bash
$PY -m web.manage import
```

Полезно после ручной правки `config.env` — чтобы морда увидела новые
сервисы.

### create-admin

Создаёт администратора.

```bash
$PY -m web.manage create-admin admin
# Пароль: ****
# [+] Админ admin создан

# Пароль можно передать флагом (осторожно с историей bash)
$PY -m web.manage create-admin admin --password 'Секрет123' --email 'a@b.c'
```

### set-password

Меняет пароль пользователя.

```bash
$PY -m web.manage set-password admin
# Новый пароль: ****
```

### list-users

Список всех пользователей.

```bash
$PY -m web.manage list-users

# ID   Логин                Роль       Активен  Email
# 1    admin                admin      True     a@b.c
# 2    student              operator   True
```

### list-services

Список сервисов.

```bash
$PY -m web.manage list-services

# ID   Имя                  Внутр.                 Внешний    Тип    Владелец
# 1    gittea               192.168.50.2:3000      8080       http   1
# 2    webapp               192.168.50.2:9999      9654       http   1
```

## Полезные ручные команды

### Проверить состояние socat

```bash
systemctl status socat@webapp
journalctl -u socat@webapp -n 50
```

### Проверить OpenVPN

```bash
# На Малинке
systemctl status openvpn-client@client
journalctl -u openvpn-client@client -n 50

# На внешнем сервере
ssh root@95.163.232.136 "cat /var/log/openvpn/openvpn-status.log"
```

### Проверить Nginx на внешнем сервере

```bash
ssh root@95.163.232.136 "nginx -t"
ssh root@95.163.232.136 "systemctl reload nginx"
ssh root@95.163.232.136 "cat /etc/nginx/sites-available/vuz-webapp.conf"
ssh root@95.163.232.136 "cat /etc/nginx/stream.d/vuz-ssh-srv1.conf"
```

### Перезапустить всё

```bash
# На Малинке
sudo systemctl restart openvpn-client@client
sudo systemctl restart 'socat@*'

# На внешнем сервере
ssh root@95.163.232.136 "systemctl restart openvpn-server@server nginx"
```

## Что читать дальше

- **[Веб-морда](Веб-морда)** — альтернативный способ управления.
- **[Тестирование](Тестирование)** — автоматическая диагностика.

---

I use arch BTW.
