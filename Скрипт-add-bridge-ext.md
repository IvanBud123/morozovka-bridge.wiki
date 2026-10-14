# Скрипт add-bridge-ext.sh

Добавляет четыре правила iptables: DNAT, два FORWARD, MASQUERADE. Сохраняет правила, чтобы они переживали перезагрузку.

## Где лежит

`~/morozovka-bridge/scripts_vne/add-bridge-ext.sh` на внешнем сервере.

## Когда запускать

После `add-service-pi.sh`. Тогда PI-сторона уже готова, и iptables сразу начнёт нормально работать.

## Как запускать

```bash
sudo ~/morozovka-bridge/scripts_vne/add-bridge-ext.sh
```

## Диалог скрипта

### Первый вопрос

```
Внешний порт (публично доступный, напр. 5050):
```

**Что вводить:** порт на внешнем сервере, куда будут стучаться пользователи. Этот порт будет открыт в интернет. Проверь, что он свободен и не занят другими сервисами.

### Второй вопрос

```
VPN-порт Малинки (тот, что указан в add-service-pi.sh, напр. 5050):
```

**Что вводить:** тот же `vpn_port`, что вводил в `add-service-pi.sh`. Обычно совпадает с `external_port`.

### Третий вопрос

```
IP Малинки в VPN (Enter = 10.8.0.2):
```

Обычно `10.8.0.2`, можно оставить пустым — подставится значение по умолчанию.

## Что проверяет скрипт

1. Пингуется ли Малинка (`ping 10.8.0.2`). Если нет — предупреждение, спросит подтверждение.
2. Отвечает ли VPN-порт на Малинке (`nc -zv 10.8.0.2 <vpn_port>`). Если нет — предупреждение.
3. Не занят ли внешний порт уже другим DNAT-правилом.

## Что создаёт

Четыре правила iptables:

```bash
# 1. DNAT - переписать назначение
iptables -t nat -A PREROUTING -p tcp --dport <external_port> -j DNAT --to-destination 10.8.0.2:<vpn_port>

# 2. FORWARD - разрешить трафик в сторону Малинки
iptables -A FORWARD -p tcp -d 10.8.0.2 --dport <vpn_port> -j ACCEPT

# 3. FORWARD - разрешить обратный трафик
iptables -A FORWARD -p tcp -s 10.8.0.2 --sport <vpn_port> -m state --state ESTABLISHED,RELATED -j ACCEPT

# 4. MASQUERADE - подменить source на IP туннеля
iptables -t nat -A POSTROUTING -o tun0 -p tcp --dport <vpn_port> -j MASQUERADE

# Сохранить
netfilter-persistent save
```

## Почему MASQUERADE обязателен

Без него Малинка получит пакет с исходным IP клиента, ответит напрямую через USB-модем в интернет, минуя внешний сервер, и клиент увидит ответ от незнакомого адреса. MASQUERADE подменяет source на `10.8.0.1` — Малинка видит запрос от своего прямого VPN-соседа и отвечает ему.

## Финальный вывод

```
======================================================
 Проброс добавлен.
======================================================

  Публично доступно:  http://<PUBLIC_IP>:<external_port>/
  Прокидывает на:     10.8.0.2:<vpn_port>

  Не забудь открыть порт в firewall, если он есть:
    ufw allow <external_port>/tcp
```

## Что нужно сделать после

Если на внешнем сервере активен `ufw` — открыть порт:

```bash
ufw allow <external_port>/tcp
```

Если `ufw` не установлен и используется голый `iptables` — INPUT-policy обычно `ACCEPT`, порт уже открыт.

## Проверка после

```bash
# Правило DNAT
iptables -t nat -L PREROUTING -n | grep <external_port>

# Правило FORWARD
iptables -L FORWARD -n | grep <vpn_port>

# Правило MASQUERADE
iptables -t nat -L POSTROUTING -n | grep <vpn_port>
```

## Что читать дальше

- [Скрипт remove-bridge-ext.sh](Скрипт-remove-bridge-ext)
- [Порядок работы](Порядок-работы)
