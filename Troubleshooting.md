# Troubleshooting

Что делать, если что-то не работает.

## Мост снаружи не работает, но всё «есть»

Диагностика по шагам.

### Шаг 1. Проверить с домашнего ПК

```bash
curl -I http://31.128.43.79:<external_port>/
# или
nc -zv 31.128.43.79 <external_port>
```

Результаты:

- `Connection refused` — порт закрыт firewall'ом или DNAT отсутствует.
- `Timed out` — трафик уходит в никуда, DNAT есть, но цель недоступна.

### Шаг 2. Проверить DNAT на внешнем сервере

```bash
iptables -t nat -L PREROUTING -n | grep <external_port>
```

### Шаг 3. Проверить socat на Малинке

```bash
systemctl status socat-<имя> --no-pager
ss -tlnp | grep <vpn_port>
```

### Шаг 4. Проверить доступ с внешнего сервера до Малинки

```bash
ping -c2 10.8.0.2
nc -zv 10.8.0.2 <vpn_port>
```

### Шаг 5. Проверить доступ с Малинки до целевого сервиса

```bash
nc -zv <dest_ip> <dest_port>
```

Какая-то из пяти проверок упадёт — там и проблема.

## Порт снаружи filtered, а не open

Причины по вероятности.

### Причина 1. Забыт MASQUERADE

Проверь:

```bash
iptables -t nat -L POSTROUTING -n | grep <vpn_port>
```

Если пусто — добавь:

```bash
iptables -t nat -A POSTROUTING -o tun0 -p tcp --dport <vpn_port> -j MASQUERADE
netfilter-persistent save
```

### Причина 2. Политика INPUT = DROP

```bash
iptables -L INPUT -n | head -5
```

Если `policy DROP`, добавь:

```bash
iptables -I INPUT 1 -p tcp --dport <external_port> -j ACCEPT
netfilter-persistent save
```

### Причина 3. ufw блокирует

Проверь `ufw status` и добавь правило:

```bash
ufw allow <external_port>/tcp
```

## socat уходит в бесконечный рестарт

Симптом в `journalctl`:

```
E bind(5, {AF=2 10.8.0.2:<vpn_port>}, 16): Address already in use
```

Причина: порт `vpn_port` уже занят другим процессом.

Лечение:

```bash
sudo fuser -k <vpn_port>/tcp
sudo pkill -f "socat.*<vpn_port>"
sleep 1
sudo ss -tlnp | grep <vpn_port> || echo "свободен"
sudo systemctl restart socat-<имя>
```

В юните уже стоит `ExecStartPre=-/usr/bin/fuser -k <vpn_port>/tcp`, что должно решать проблему автоматически.

## Веб-морда возвращает 500 на /api/state

Проверь лог:

```bash
sudo journalctl -u bridge-webui -n 30 --no-pager
```

Частые причины:

- **SSH к внешнему не работает:** `ssh root@10.8.0.1 hostname` с Малинки.
- **iptables не установлен на внешнем:** проверь.
- **Ошибка парсинга вывода iptables:** в новых версиях формат может отличаться, `-m tcp` в выводе.

## Хост в мониторинге всегда offline

Проверь на сервере 3:

```bash
sudo ssh -o BatchMode=yes root@<host> hostname
```

Если пароль спрашивает — ключ не установлен. Положи:

```bash
ssh-copy-id -i /root/.ssh/id_ed25519.pub root@<host>
```

Если `Connection refused` — sshd на хосте не запущен:

```bash
# На удалённом хосте
sudo systemctl enable --now sshd
```

## Метрики приходят с запятыми вместо точек

Признак: `json parse error: Expecting property name enclosed in double quotes`.

Причина: русская локаль на сервере.

Лечение — в `collector.sh` уже стоит `export LC_ALL=C` в начале. Если после обновления проблема осталась — проверь, что файл сохранён на всех серверах.

## Полезные команды для диагностики

```bash
# Открытые порты
ss -tlnp

# Все DNAT-правила
iptables -t nat -L PREROUTING -n -v

# Все правила FORWARD
iptables -L FORWARD -n -v

# Все правила MASQUERADE
iptables -t nat -L POSTROUTING -n -v

# Активные соединения
ss -tnp

# Логи OpenVPN
journalctl -u openvpn-client@client -n 50       # на Малинке
journalctl -u openvpn-server@server -n 50       # на внешнем

# Пинг через туннель
ping -c3 10.8.0.1                               # с Малинки
ping -c3 10.8.0.2                               # с внешнего

# Логи веб-морды
journalctl -u bridge-webui -n 50

# Логи конкретного socat-сервиса
journalctl -u socat-<имя> -n 50
```

## Что читать дальше

- [Порядок работы](Порядок-работы)
- [Справочник](Справочник)
