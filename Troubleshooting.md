# Troubleshooting

Что делать, если что-то не работает.

## Быстрая навигация

- [Пинг не идёт](#пинг-не-идёт)
- [VPN не поднимается](#vpn-не-поднимается)
- [socat не запускается](#socat-не-запускается)
- [Nginx отдаёт 502](#nginx-отдаёт-502)
- [Внешний порт закрыт](#внешний-порт-закрыт)
- [Сервис не отвечает](#сервис-не-отвечает)
- [Веб-морда не стартует](#веб-морда-не-стартует)
- [Забыл пароль админа](#забыл-пароль-админа)
- [Ошибки Python](#ошибки-python)

## Пинг не идёт

### Симптом

```
$ ping 192.168.50.2
From 192.168.50.1 icmp_seq=1 Destination Host Unreachable
```

или

```
$ ping 192.168.50.1
ping: connect: Сеть недоступна
```

### Причины и решения

**1. Опечатка в IP.**

Проверь, что ты пингуешь `192.168.50.2`, а не `192.160.50.2` или
`192.168.5.2`. Это самая частая причина.

```bash
ip a  # посмотри свой IP, чтобы понять подсеть
```

**2. Неправильная подсеть.**

Если твой IP `192.168.50.1/24`, а пингуешь `192.168.5.2` — не в той
подсети. Должны совпадать первые три октета.

**3. Кабель.**

Замени патч-корд. Возьми заведомо рабочий.

**4. Порт на коммутаторе.**

Попробуй другой порт. На TP-Link на порту должно гореть **два**
светодиода — линк и скорость 1000 Мбит/с. Если горит один —
скорость 100 Мбит/с, вероятно проблема с кабелем.

**5. USB-Ethernet адаптер.**

Если ты используешь USB-свисток для Ethernet — выкинь его. В Linux
они глючат. Используй встроенный Ethernet.

**6. Конфликт с роутером вуза.**

Отключи роутер (порт 1 на коммутаторе) на время диагностики. Если
пинг заработал — роутер раздаёт IP в твоей подсети или имеет свой
IP, конфликтующий с Малинкой.

**7. Firewall.**

На сервере, до которого пингуешь, отключи фильтрацию ICMP:

```bash
sudo iptables -P INPUT ACCEPT
sudo iptables -F
```

**8. ARP-таблица.**

Посмотри, что скажет Малинка:

```bash
ip neigh show dev eth0
```

Если `192.168.50.2 FAILED` — не приходят ARP-ответы. Смотри пункты
3, 4, 6.

## VPN не поднимается

### Симптом

```
$ systemctl status openvpn-client@client
● openvpn-client@client.service - OpenVPN connection to client
   Active: activating (auto-restart) (Result: exit-code)
```

### Диагностика

```bash
sudo journalctl -u openvpn-client@client -n 100 --no-pager
```

### Частые ошибки

**`Cannot open TUN/TAP dev /dev/net/tun: No such file or directory`**

Модуль tun не загружен:

```bash
sudo modprobe tun
echo "tun" | sudo tee /etc/modules-load.d/tun.conf
sudo systemctl restart openvpn-client@client
```

**`TLS Error: TLS key negotiation failed`**

- Часы разъехались. Проверь: `date`. Синхронизируй:
  ```bash
  sudo timedatectl set-ntp true
  ```
- Сертификаты не совпадают. Проверь, что `ca.crt` и `ta.key` — с того
  же сервера.

**`Connection refused`**

- OpenVPN-сервер не запущен. Зайди на внешний сервер:
  ```bash
  ssh root@95.163.232.136 "systemctl status openvpn-server@server"
  ```
- Firewall блокирует UDP/1194:
  ```bash
  ssh root@95.163.232.136 "ufw status | grep 1194"
  ```

**`RESOLVE: Cannot resolve host address`**

В клиентском конфиге неправильно указан `remote`. Проверь
`/etc/openvpn/client/client.conf`.

## socat не запускается

### Симптом

```
$ systemctl status socat@webapp
● socat@webapp.service - morozovka-bridge socat forwarder (webapp)
   Active: failed (Result: exit-code)
```

### Диагностика

```bash
sudo journalctl -u socat@webapp -n 50 --no-pager
cat /etc/vuz-bridge/services/webapp.env
```

### Частые ошибки

**`EADDRINUSE` — адрес занят**

Порт `VPN_PORT` уже используется. Проверь:

```bash
sudo ss -tlnp | grep 8081
```

Либо другой socat, либо что-то ещё. Если это старый socat — убей:

```bash
sudo systemctl stop socat@webapp
```

**`Cannot assign requested address`**

`PI_VPN_IP` (`10.8.0.2`) не существует, потому что VPN не поднят.
Сначала подними VPN:

```bash
sudo systemctl status openvpn-client@client
```

**`socat: command not found`**

socat не установлен:

```bash
sudo apt install socat
```

## Nginx отдаёт 502

### Симптом

```bash
$ curl -I http://95.163.232.136:9654/
HTTP/1.1 502 Bad Gateway
```

### Причины

Nginx не может достучаться до upstream (`10.8.0.2:8081`).

### Диагностика

1. **VPN работает?**

   На внешнем сервере:
   ```bash
   ping -c2 10.8.0.2
   ```

2. **socat слушает?**

   На Малинке:
   ```bash
   sudo ss -tlnp | grep 8081
   ```

3. **Локальный сервер доступен?**

   На Малинке:
   ```bash
   nc -zv 192.168.50.2 9999
   ```

4. **Логи Nginx на внешнем сервере:**

   ```bash
   ssh root@95.163.232.136 "tail -50 /var/log/nginx/error.log"
   ```

### Решения

- Если VPN не работает — перезапусти OpenVPN.
- Если socat не слушает — `systemctl restart socat@webapp`.
- Если локальный сервер недоступен — проблема в нём.

## Внешний порт закрыт

### Симптом

```bash
$ nc -zv 95.163.232.136 9654
nc: connect to 95.163.232.136 port 9654 (tcp) failed: Connection refused
```

### Причины

**1. Nginx не слушает.**

```bash
ssh root@95.163.232.136 "ss -tlnp | grep 9654"
```

Если пусто — конфиг Nginx не создан. Запусти:

```bash
cd ~/morozovka-bridge
sudo ./scripts/add-service.sh
```

**2. Firewall блокирует.**

```bash
ssh root@95.163.232.136 "ufw status | grep 9654"
```

Если нет — открой:

```bash
ssh root@95.163.232.136 "ufw allow 9654/tcp"
```

**3. Провайдер внешнего сервера блокирует.**

Некоторые провайдеры блокируют нестандартные порты. Проверь:

```bash
ssh root@95.163.232.136 "ss -tlnp | grep 9654"
# Если тут есть, а снаружи нет — блокирует провайдер.
```

Обойди: используй порт 443 или 80.

## Сервис не отвечает

### Симптом

```bash
$ curl -I http://95.163.232.136:9654/
curl: (52) Empty reply from server
```

или код `5xx`.

### Диагностика

Пройди цепочку вручную:

```bash
# 1. Сервис на внутреннем сервере
ssh user@192.168.50.2 "curl -I http://localhost:9999/"

# 2. Порт слушает?
ssh user@192.168.50.2 "ss -tlnp | grep 9999"
# Должно быть 0.0.0.0:9999, не 127.0.0.1:9999

# 3. С Малинки
curl -I http://192.168.50.2:9999/

# 4. С Малинки через VPN
curl -I http://10.8.0.2:8081/

# 5. С внешнего сервера через VPN
ssh root@95.163.232.136 "curl -I http://10.8.0.2:8081/"
```

### Что проверять

- Сервис **слушает 0.0.0.0**, а не `127.0.0.1`. Если только
  `127.0.0.1` — правь конфиг сервиса.
- Firewall на внутреннем сервере:
  ```bash
  sudo iptables -L
  sudo ufw status
  ```

## Веб-морда не стартует

### Симптом

```bash
$ systemctl status morozovka-web
● morozovka-web.service - morozovka-bridge Web UI
   Active: failed (Result: exit-code)
```

### Диагностика

```bash
sudo journalctl -u morozovka-web -n 100 --no-pager
```

### Частые ошибки

**`ModuleNotFoundError: No module named 'web'`**

`WorkingDirectory` в юните неправильный. Проверь
`/etc/systemd/system/morozovka-web.service`:

```
WorkingDirectory=/opt/morozovka-bridge
```

**`WEB_SECRET не задан`**

Добавь в `config.env`:

```bash
WEB_SECRET=$(openssl rand -hex 32)
```

Или запусти `install-web.sh` заново.

**`Address already in use`**

Порт 5000 занят. Проверь:

```bash
sudo ss -tlnp | grep 5000
```

Или измени `WEB_PORT` в `config.env`.

**`sqlite3.OperationalError: unable to open database file`**

Права на файл БД. Проверь:

```bash
ls -la /opt/morozovka-bridge/web/
```

Пользователь `root` (в юните `User=root`) должен иметь права на запись.

**`ImportError: cannot import name 'X' from 'bcrypt'`**

Старая версия `passlib` в `.venv`. Пересоздай:

```bash
sudo rm -rf /opt/morozovka-bridge/web/.venv
sudo ./install-web.sh
```

## Забыл пароль админа

```bash
cd /opt/morozovka-bridge
./web/.venv/bin/python -m web.manage set-password admin
# Новый пароль: ****
```

Если у тебя нет доступа к shell Малинки — только через восстановление
из бэкапа.

## Ошибки Python

### `pip: command not found`

```bash
sudo apt install python3-pip python3-venv
```

### `error: externally-managed-environment`

Ubuntu 23.04+ запрещает `pip install` вне venv. Проект использует venv
— эта ошибка означает, что ты пытаешься ставить глобально. Не делай так,
используй `install-web.sh`.

### `ModuleNotFoundError: No module named 'sqlmodel'`

Зависимости не установлены. Пересоздай venv:

```bash
sudo rm -rf /opt/morozovka-bridge/web/.venv
sudo ./install-web.sh
```

## Логи и где их смотреть

| Компонент | Где смотреть |
|---|---|
| OpenVPN-клиент | `journalctl -u openvpn-client@client -f` |
| OpenVPN-сервер | `ssh ext "journalctl -u openvpn-server@server -f"` |
| socat | `journalctl -u socat@<имя> -f` |
| Nginx | `ssh ext "tail -f /var/log/nginx/error.log"` |
| Веб-морда | `journalctl -u morozovka-web -f` |
| Статус VPN на сервере | `ssh ext "cat /var/log/openvpn/openvpn-status.log"` |

## Полный сброс

Если ничего не помогает — снеси и поставь заново:

```bash
cd ~/morozovka-bridge
sudo ./uninstall.sh

# Проверь, что удалилось:
ls /etc/openvpn/
ls /etc/nginx/sites-enabled/
ls /etc/systemd/system/ | grep -E "socat|morozovka"

# Если что-то осталось — удали руками.

# Переустанови:
sudo ./install.sh
sudo ./install-web.sh
```

БД веб-морды при этом сохранится (`/opt/morozovka-bridge/web/morozovka.db`),
если только не удалишь её вручную.

## Что читать дальше

- **[Тестирование](Тестирование)** — автоматическая диагностика.
- **[FAQ](FAQ)** — частые вопросы.

---

I use arch BTW.
