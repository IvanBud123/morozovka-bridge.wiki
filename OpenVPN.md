# OpenVPN

Как устроен VPN в проекте, зачем он нужен, как отлаживать.

## Зачем VPN

Малинка находится за NAT провайдера (Tele2). У неё нет белого IP, к ней
нельзя подключиться снаружи. Но она сама может **исходящим**
соединением дотянуться до внешнего сервера.

VPN решает две задачи:

1. **Даёт Малинке постоянный адрес в виртуальной сети.** Nginx на
   внешнем сервере знает, что по `10.8.0.2` живёт Малинка, и всегда
   проксирует туда.
2. **Шифрует трафик** между Малинкой и внешним сервером. Провайдер
   видит только зашифрованный UDP-поток.

## Архитектура

```
┌───────────────────────────┐         ┌───────────────────────────┐
│  Внешний сервер           │         │  Raspberry Pi             │
│                           │         │                           │
│  OpenVPN Server           │◄───────►│  OpenVPN Client           │
│  • 10.8.0.1/24            │  UDP    │  • tun0 → 10.8.0.2        │
│  • порт 1194              │  1194   │                           │
│  • eth0: 95.163.232.136   │         │  • wwan0: динамический    │
└───────────────────────────┘         └───────────────────────────┘
```

Малинка сама инициирует соединение. Провайдер не знает, что это VPN —
видит просто шифрованный UDP-поток.

## Что генерируется при установке

При первом запуске `install.sh` на внешнем сервере создаётся PKI:

```
/etc/openvpn/easy-rsa/pki/
├── ca.crt                    # Корневой сертификат (10 лет)
├── issued/
│   ├── server.crt            # Сертификат сервера
│   └── client.crt            # Сертификат клиента (Малинки)
├── private/
│   ├── ca.key                # Приватный ключ CA (храни строго!)
│   ├── server.key
│   └── client.key
├── dh.pem                    # Diffie-Hellman параметры
└── crl.pem                   # Список отозванных сертификатов

/etc/openvpn/server/ta.key    # TLS-auth ключ
```

Клиентские файлы (`ca.crt`, `client.crt`, `client.key`, `ta.key`)
копируются на Малинку в `/etc/openvpn/client/client.conf` — всё
встроено в один `.conf`-файл.

## Конфиг сервера

`/etc/openvpn/server/server.conf`:

```
port 1194
proto udp
dev tun

ca /etc/openvpn/server/ca.crt
cert /etc/openvpn/server/server.crt
key /etc/openvpn/server/server.key
dh /etc/openvpn/server/dh.pem
tls-auth /etc/openvpn/server/ta.key 0
crl-verify /etc/openvpn/server/crl.pem

server 10.8.0.0 255.255.255.0
ifconfig-pool-persist /etc/openvpn/server/ipp.txt
client-config-dir /etc/openvpn/server/ccd

keepalive 10 120
cipher AES-256-GCM
data-ciphers AES-256-GCM:AES-128-GCM
auth SHA256
tls-version-min 1.2

user nobody
group nogroup
persist-key
persist-tun

status /var/log/openvpn/openvpn-status.log
log-append /var/log/openvpn/openvpn.log
verb 3
```

Ключевые моменты:

- `client-config-dir /etc/openvpn/server/ccd` — папка с
  per-client конфигами.
- `cipher AES-256-GCM` — современный AEAD-шифр.
- `tls-version-min 1.2` — отключает устаревшие TLS.

## Фиксированный IP для Малинки

Отдельная «фишка» проекта — Малинке всегда выдаётся один и тот же IP
`10.8.0.2`, даже если она переподключается.

Делается через `ccd`. Файл `/etc/openvpn/server/ccd/client`:

```
ifconfig-push 10.8.0.2 255.255.255.0
```

Имя файла — **Common Name клиентского сертификата**. При генерации
клиентский сертификат создаётся с CN=`client`. Если будешь добавлять
новых клиентов — каждому свой CN и свой файл в `ccd/`.

Зачем это нужно: Nginx-конфиги на внешнем сервере захардкожены на
`10.8.0.2`. Если бы IP менялся, конфиги ломались бы при каждом
переподключении.

## Конфиг клиента

`/etc/openvpn/client/client.conf` на Малинке:

```
client
dev tun
proto udp
remote 95.163.232.136 1194
resolv-retry infinite
nobind
persist-key
persist-tun
remote-cert-tls server
cipher AES-256-GCM
data-ciphers AES-256-GCM:AES-128-GCM
auth SHA256
tls-version-min 1.2
verb 3

<ca>...</ca>
<cert>...</cert>
<key>...</key>
<tls-auth>...</tls-auth>
key-direction 1
```

Всё, что в угловых скобках — это inline-сертификаты. Так удобнее: один
файл, легко копировать.

## Проверка

### На Малинке

```bash
# Сервис запущен?
systemctl status openvpn-client@client

# Интерфейс поднят?
ip a show tun0
# Должно быть: inet 10.8.0.2/24

# Пинг до внешнего сервера по VPN?
ping 10.8.0.1

# Логи
journalctl -u openvpn-client@client -f
```

### На внешнем сервере

```bash
# Сервис запущен?
systemctl status openvpn-server@server

# Кто подключён?
cat /var/log/openvpn/openvpn-status.log

# Пинг до Малинки
ping 10.8.0.2

# Логи
journalctl -u openvpn-server@server -f
```

В `openvpn-status.log` должно быть:

```
CLIENT_LIST,client,10.8.0.2:xxxxx,10.8.0.2,,,12345,67890,Mon Jan 1 00:00:00 2024
```

Если клиента нет — Малинка не подключилась.

## Автозапуск

`install.sh` включает автозапуск через systemd:

```bash
sudo systemctl enable openvpn-client@client   # на Малинке
sudo systemctl enable openvpn-server@server   # на внешнем сервере
```

Малинка сама поднимает VPN при загрузке. Если туннель падает —
systemd перезапускает OpenVPN.

## Что если VPN не поднимается

Симптомы и причины:

### `Cannot open TUN/TAP dev /dev/net/tun`

Модуль tun не загружен:

```bash
sudo modprobe tun
echo "tun" | sudo tee /etc/modules-load.d/tun.conf
```

### `TLS handshake failed`

- Проблема с сертификатами. Проверь, что `ca.crt` и `ta.key` на обеих
  сторонах совпадают.
- Часы на Малинке могут быть неправильно установлены. Проверь:
  ```bash
  date
  sudo timedatectl set-ntp true
  ```

### `Connection refused`

- OpenVPN-сервер не запущен на внешнем сервере.
- Firewall блокирует UDP/1194.

### Туннель поднимается, но пинг не идёт

- `net.ipv4.ip_forward=1` на внешнем сервере.
- Проверь маршруты:
  ```bash
  ip route | grep tun0
  ```

## Отзыв клиента

Если Малинку украли или потеряли — отзови её сертификат:

```bash
cd /etc/openvpn/easy-rsa
./easyrsa --batch revoke client
./easyrsa gen-crl
cp pki/crl.pem /etc/openvpn/server/crl.pem
systemctl restart openvpn-server@server
```

Сертификат попадёт в CRL, и сервер перестанет пускать клиента.

## Ротация ключей

Раз в год-два стоит перегенерировать PKI. Пока — вручную, по той же
инструкции, что в `remote-setup.sh`. Просто удали `/etc/openvpn/easy-rsa`
и перезапусти `install.sh`.

## Что читать дальше

- **[Проброс-сервисов](Проброс-сервисов)** — как трафик идёт дальше VPN.
- **[Troubleshooting](Troubleshooting)** — если VPN не работает.

---

I use arch BTW.
