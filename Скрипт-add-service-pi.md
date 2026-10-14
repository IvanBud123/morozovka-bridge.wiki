# Скрипт add-service-pi.sh

Создаёт и запускает новый systemd-сервис `socat-<имя>.service`, который пробрасывает VPN-порт на целевой сервис в локальной сети.

## Где лежит

`~/morozovka-bridge/scripts_rpi/add-service-pi.sh` на Малинке.

## Когда запускать

Первым, до скрипта EXT-стороны. Тогда при добавлении iptables на внешнем сервере целевой порт уже будет готов принять трафик.

## Как запускать

```bash
sudo ~/morozovka-bridge/scripts_rpi/add-service-pi.sh
```

## Диалог скрипта

### Первый вопрос

```
Куда форвардить (IP:порт, напр. 192.168.50.3:5000, 127.0.0.1:22):
```

**Что вводить:** адрес сервиса внутри ЛВС. Формат `IP:порт`.

Варианты:

- Сервис на самой Малинке: `127.0.0.1:22` (SSH), `127.0.0.1:3000` (что-то локальное).
- Сервис на другом сервере: `192.168.50.3:5000` (приложение на сервере 3).

**Что проверяет скрипт:**
- Порт на целевом хосте отвечает? Если нет — предупредит и спросит подтверждение.
- Не занят ли VPN-порт на Малинке.

### Второй вопрос

```
VPN-порт на Малинке (bind на tun0, напр. 5050):
```

**Что вводить:** порт, на котором socat будет слушать на `10.8.0.2`. Обычно равен `external_port` (но не обязательно). Должен быть свободен.

### Третий вопрос

```
Название сервиса (латиница, без пробелов, напр. webapp-srv3):
```

**Что вводить:** короткое имя без пробелов и кириллицы. Создастся `/etc/systemd/system/socat-<имя>.service`.

## Что создаёт

Файл `/etc/systemd/system/socat-<имя>.service`:

```ini
[Unit]
Description=socat forwarder (VPN:<vpn_port> -> <dest_ip>:<dest_port>)
After=network-online.target openvpn-client@client.service
Wants=network-online.target
Requires=openvpn-client@client.service

[Service]
Type=simple
ExecStartPre=-/usr/bin/fuser -k <vpn_port>/tcp
ExecStart=/usr/bin/socat -d -d TCP-LISTEN:<vpn_port>,fork,reuseaddr,bind=10.8.0.2 TCP:<dest_ip>:<dest_port>
Restart=always
RestartSec=5
User=root

[Install]
WantedBy=multi-user.target
```

Плюс выполняет:

```bash
systemctl daemon-reload
systemctl enable --now socat-<имя>
```

Сервис активируется и запускается сразу. Включится автоматически при следующей загрузке Малинки.

## Финальный вывод

```
[+] Сервис socat-<имя> запущен.

  • destination:      192.168.50.3:5000
  • VPN-порт Малинки: 10.8.0.2:5050
  • unit-файл:        /etc/systemd/system/socat-<имя>.service

  На внешнем сервере:
    - Запусти add-bridge-ext.sh
    - Укажи VPN-порт 5050
    - Укажи внешний порт (можно тот же или свой)
```

## Проверка после

```bash
# Сервис активен?
systemctl status socat-<имя> --no-pager

# Порт слушается?
ss -tlnp | grep <vpn_port>

# Лог
journalctl -u socat-<имя> -n 20 --no-pager
```

## Что читать дальше

- [Скрипт add-bridge-ext.sh](Скрипт-add-bridge-ext)
- [Порядок работы](Порядок-работы)
