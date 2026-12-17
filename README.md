# Демоэкзамен 09.02.06 — сетевое и системное администрирование

Практический конспект: **где выполнять → что написать → зачем → как проверить**. Основной стенд — из `Разбор ДЭ 1 модуль.docx`; дополнения — из `Demo_Exam_090206_SysNet_Admin.pdf` (практикум 2025). Команды предназначены для учебного стенда, не для рабочего сервера. Перед экзаменом отработай их на виртуалках.

## Содержание

- [0. Быстрый старт и адресация](#start)
- [1. ISP](#isp)
- [2. HQ-RTR и BR-RTR](#routers)
- [3. HQ-SW и VLAN](#switch)
- [4. HQ-SRV, BR-SRV, HQ-CLI, BR-CLI](#linux)
- [5. BR-FW (Ideco)](#fw)
- [6. GRE, OSPF, NAT, DHCP](#routing)
- [7. Пользователи и SSH](#ssh)
- [8. DNS на HQ-SRV](#dns)
- [9. Проверка модуля 1](#check1)
- [10. Модуль 2: RAID, NFS, Chrony, Ansible, Docker, Moodle, NAT, nginx, Samba](#module2)
- [11. Что делать, если ничего не работает](#debug)
- [12. Расхождения в исходниках и отчет](#sources)

<a id="start"></a>
## 0. Быстрый старт

**Главная мысль:** сначала поднять сеть и пинги, потом пользователей, SSH и DNS, потом сервисы. Не пытайся ставить Moodle, когда ещё не работает Интернет.

### Схема стенда из разбора

```text
                      Интернет
                          |
                    ISP (Альт)
            172.16.1.1        172.16.2.1
                 |                 |
          172.16.1.2          172.16.2.2
             HQ-RTR <--- GRE ---> BR-RTR
                 |   10.10.10.0/30  | 10.20.10.1/30
            trunk 100,200,999       | 10.20.10.2/30
               HQ-SW              BR-FW (Ideco)
              /     \               /       \
       VLAN100      VLAN200   10.20.20.0/28 10.20.30.0/29
        HQ-SRV       HQ-CLI      BR-SRV       BR-CLI
```

HQ — главный офис; BR — филиал; ISP — провайдер; RTR — маршрутизатор; SW — коммутатор; SRV — сервер; CLI — клиент; FW — межсетевой экран.

### Адреса: запомни эту таблицу

| Машина | Интерфейс / назначение | IPv4 | Шлюз |
|---|---|---|---|
| ISP | ens3 — Интернет | DHCP | DHCP |
| ISP | ens4 — HQ | 172.16.1.1/28 | — |
| ISP | ens5 — BR | 172.16.2.1/28 | — |
| HQ-RTR | isp | 172.16.1.2/28 | 172.16.1.1 |
| HQ-RTR | vl100 | 10.10.100.1/27 | — |
| HQ-RTR | vl200 | 10.10.200.1/28 | — |
| HQ-RTR | vl999 | 10.10.30.1/29 | — |
| HQ-RTR | tunnel.0 | 10.10.10.1/30 | — |
| BR-RTR | isp | 172.16.2.2/28 | 172.16.2.1 |
| BR-RTR | fw | 10.20.10.1/30 | — |
| BR-RTR | tunnel.0 | 10.10.10.2/30 | — |
| BR-FW | Leth2 — BR-RTR | 10.20.10.2/30 | по маршрутам |
| BR-FW | Leth3 — BR-SRV | 10.20.20.1/28 | — |
| BR-FW | Leth4 — BR-CLI | 10.20.30.1/29 | — |
| HQ-SRV | ens3 | 10.10.100.2/27 | 10.10.100.1 |
| HQ-CLI | ens3 | DHCP, в примере 10.10.200.2/28 | 10.10.200.1 |
| BR-SRV | ens3 | 10.20.20.2/28 | 10.20.20.1 |
| BR-CLI | ens3 | 10.20.30.2/29 | 10.20.30.1 |
| HQ-SW | bridge hq-sw, MGMT VLAN999 | проверить фактический IP | 10.10.30.1 при необходимости |

DNS-сервер для клиентов: `10.10.100.2`. Домен: `au-team.irpo`. Публичный DNS-пересыльщик в разборе: `77.88.8.8`. Часовой пояс в разборе: `Europe/Moscow` (UTC+3).

**Важно:** в практикуме другие WAN-сети (`172.16.4.0/28`, `172.16.5.0/28`) и примеры `192.168.x.x`. Не смешивай их с таблицей выше. На реальном экзамене первично выданное задание. Названия интерфейсов проверяй, а не угадывай. Служебные интерфейсы `169.254.x.x` не трогай без задания.

### Маски — чтобы быстро посчитать подсеть

| CIDR | Маска | Всего адресов | Обычно для устройств |
|---|---|---:|---:|
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

Формула: `2^(32-префикс)`; минус 2 — адрес сети и broadcast. Например, `10.10.200.0/28`: сеть .0, шлюз .1, клиенты .2–.14, broadcast .15.

### Терминал Linux (Альт)

```bash
su -                       # стать root (ввести пароль root)
hostname                   # имя машины
ip -br a                   # короткая таблица IP
ip r                       # маршруты
cat /etc/resolv.conf        # DNS
systemctl status network   # состояние сети
```

В `vim`: `i` — ввод текста, `Esc` — выйти из ввода, `:wq` — сохранить и выйти, `:q!` — выйти без сохранения, `/слово` — поиск. Если удобнее, используй `nano` (Ctrl+O, Enter, Ctrl+X).

`systemctl enable --now SERVICE` — запустить службу сейчас и включить автозапуск; `restart` — применить изменения; `status` — посмотреть ошибки; `journalctl -u SERVICE -n 50` — последние сообщения.

### EcoRouterOS (НЕ Linux)

```text
enable
configure terminal
```

`enable` (`en`) переводит из `>` в `#`; `conf t` входит в настройку; `exit` поднимается на уровень; `end` возвращает в `#`; `write memory` сохраняет конфигурацию. Команды `show` (`sh`) выполняй в `#`. `?` и Tab помогают вспомнить синтаксис. Все последующие блоки EcoRouter начинай из режима `#`, если указано `conf t`.

### Что сначала проверить на готовом стенде

- ISP: IP, маршрутизация, NAT.
- HQ-RTR / BR-RTR: `show ip interface brief`, `show users localdb`, `show running-config`.
- HQ-SW: `ovs-vsctl show`.
- HQ-CLI: DHCP; BR-FW: IP интерфейсов и маршруты.
- Если уже настроено правильно, **не переделывай**, даже если в этом README есть команды с нуля.

<a id="isp"></a>
## 1. ISP — выход в Интернет

**Где:** ISP, root. В DOCX адреса, forwarding и часовой пояс уже были настроены.

```bash
hostnamectl set-hostname isp.au-team.irpo
exec bash
ip -br a
ip r
sysctl net.ipv4.ip_forward
iptables -t nat -L -n -v
```

В практикуме ISP — исключение из FQDN (имя `isp`); в DOCX используется полное имя. Выбери по заданию.

Если сети не настроены, используй etcnet (см. раздел 4): ens3 — `BOOTPROTO=dhcp`, ens4 — `172.16.1.1/28`, ens5 — `172.16.2.1/28`. На внутренних портах шлюз не указывай. У ISP должен быть только правильный внешний default route.

Если forwarding = 0, открой `/etc/net/sysctl.conf`, установи:

```ini
net.ipv4.ip_forward = 1
```

```bash
sysctl -w net.ipv4.ip_forward=1
# если iptables отсутствует:
apt-get update
apt-get install -y iptables
# добавлять только если аналогичного правила ещё нет:
iptables -t nat -C POSTROUTING -o ens3 -j MASQUERADE || iptables -t nat -A POSTROUTING -o ens3 -j MASQUERADE
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables
```

Зачем: forwarding позволяет передавать пакеты между интерфейсами; MASQUERADE подменяет исходный адрес на внешний адрес ISP. `-t nat` — таблица трансляции, `-A` — добавление, `-o ens3` — выход через Интернет, `-j` — действие. Использовано `>` вместо `>>` из исходника, чтобы не дублировать полный набор правил при повторном сохранении.

**Проверка:** `sysctl net.ipv4.ip_forward` → 1; `iptables -t nat -L -n -v` → MASQUERADE в POSTROUTING; `ping -c 3 77.88.8.8` → ответы.

<a id="routers"></a>
## 2. HQ-RTR и BR-RTR — базовая настройка

На HQ-RTR:

```text
en
conf t
hostname HQ-RTR
ip domain-name au-team.irpo
end
write memory
show hostname
show ip interface brief
show running-config
```

На BR-RTR то же, но `hostname BR-RTR`.

Если IP уже есть и интерфейсы `up`, этот шаг пропускай. Если нет, создай логические интерфейсы. Пример HQ-RTR:

```text
conf t
interface isp
ip address 172.16.1.2/28
exit
interface vl100
ip address 10.10.100.1/27
exit
interface vl200
ip address 10.10.200.1/28
exit
interface vl999
ip address 10.10.30.1/29
end
write memory
```

BR-RTR:

```text
conf t
interface isp
ip address 172.16.2.2/28
exit
interface fw
ip address 10.20.10.1/30
end
write memory
```

**Важно:** логический interface сам по себе не подключен к порту. Сначала `show port brief`, `show running-config`, выясни физические порты. Шаблон для порта к ISP (на обоих RTR) или к FW (на BR-RTR, заменить `isp` на `fw`):

```text
conf t
port <ИМЯ_ФИЗИЧЕСКОГО_ПОРТА>
service-instance <ИМЯ_СЕРВИСА>
encapsulation untagged
connect ip interface isp
end
write memory
```

Угловые скобки в шаблонах — заменить своими значениями, не вводить буквально. `service-instance` связывает физический порт L2 с логическим интерфейсом L3. Для HQ trunk см. следующий раздел.

### Маршрут по умолчанию

HQ-RTR:

```text
conf t
ip route 0.0.0.0 0.0.0.0 172.16.1.1
end
write memory
```

BR-RTR:

```text
conf t
ip route 0.0.0.0 0.0.0.0 172.16.2.1
end
write memory
```

`0.0.0.0/0` — куда отправлять пакет, если более точного маршрута нет. В практикуме также используется запись `ip route 0.0.0.0/0 <шлюз>`; если первый синтаксис не принят, проверь `ip route ?`.

Проверка: `show ip route` → `S* 0.0.0.0/0` через соответствующий ISP. На HQ-RTR `ping 172.16.1.1`, на BR-RTR `ping 172.16.2.1`.

<a id="switch"></a>
## 3. HQ-SW — VLAN

**Зачем:** отделить сеть серверов (100), клиентов (200), управления (999). Access-порт передает кадры без тега конечной машине, trunk несет несколько VLAN с тегами.

На HQ-SW:

```bash
hostnamectl set-hostname hq-sw.au-team.irpo
ip -br a
ovs-vsctl show
systemctl status ovs-vswitchd ovsdb-server
```

В разборе мост `hq-sw` уже есть, `ens3` trunk 100,200,999; `ens4` access 100; `ens5` access 200; `MGMT` — внутренний порт с тегом 999. Если это есть — не повторять. Если чистая VM (по образцу практикума):

```bash
systemctl enable --now ovsdb-server ovs-vswitchd
ovs-vsctl --may-exist add-br hq-sw
ovs-vsctl --may-exist add-port hq-sw ens3
ovs-vsctl set port ens3 trunks=100,200,999
ovs-vsctl --may-exist add-port hq-sw ens4
ovs-vsctl set port ens4 tag=100
ovs-vsctl --may-exist add-port hq-sw ens5
ovs-vsctl set port ens5 tag=200
ovs-vsctl --may-exist add-port hq-sw MGMT
ovs-vsctl set port MGMT tag=999
ovs-vsctl set interface MGMT type=internal
ovs-vsctl show
```

Порты должны быть подняты; в etcnet для OVS физических портов используй manual согласно стенду, не назначай IP на access/trunk. Если пакет OVS отсутствует, проверь доступность пакета `openvswitch` в репозитории. IP управления на MGMT назначай только по заданию, адрес DOCX текстом не указан.

### HQ-RTR: привязка VLAN к trunk

Если ещё нет service-instance для VLAN, на физическом порту, который идет к HQ-SW:

```text
conf t
port <ПОРТ_К_HQ-SW>
service-instance v100
encapsulation dot1q 100
rewrite pop 1
connect ip interface vl100
exit
service-instance v200
encapsulation dot1q 200
rewrite pop 1
connect ip interface vl200
exit
service-instance v999
encapsulation dot1q 999
rewrite pop 1
connect ip interface vl999
end
write memory
```

`rewrite pop 1` снимает один VLAN-тег при обработке входящего трафика. Если вместо HQ-SW используется гипервизор, VLAN-теги 100 и 200 задаются на портах соответствующих ВМ в гипервизоре; не нужно поднимать второй коммутатор. Проверка: `show ip interface brief`, `show running-config`, пинг своего шлюза с HQ-SRV и HQ-CLI.

<a id="linux"></a>
## 4. Linux-машины: имена, статические IP, часовой пояс

На каждой нужной машине выполни её команду (не все на одном компьютере):

```bash
hostnamectl set-hostname hq-srv.au-team.irpo
# либо на BR-SRV:
hostnamectl set-hostname br-srv.au-team.irpo
# либо на HQ-CLI:
hostnamectl set-hostname hq-cli.au-team.irpo
# либо на BR-CLI:
hostnamectl set-hostname br-cli.au-team.irpo
```

### Настройка etcnet с нуля / исправление

На HQ-SRV, BR-SRV, BR-CLI в DOCX меняются четыре файла. `ip -br a` определяет имя интерфейса (например, ens3). На BR-CLI в разборе каталог назывался ens18, но реальный интерфейс был ens3: если это действительно так и каталога ens3 еще нет, `mv /etc/net/ifaces/ens18 /etc/net/ifaces/ens3`. Не переименовывай реальный интерфейс вслепую.

```bash
mkdir -p /etc/net/ifaces/ens3
vim /etc/net/ifaces/ens3/options
```

Содержимое `options` (из скриншота DOCX; сохрани другие необходимые настройки):

```ini
TYPE=eth
CONFIG_WIRELESS=no
BOOTPROTO=static
SYSTEMD_BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
```

Далее **выбирай только свою машину**. Три коротких команды ниже создают содержимое файлов без vim. `printf` печатает текст, `\n` — перенос строки, `>` перезаписывает конкретный файл.

HQ-SRV:

```bash
printf '10.10.100.2/27\n' > /etc/net/ifaces/ens3/ipv4address
printf 'default via 10.10.100.1\n' > /etc/net/ifaces/ens3/ipv4route
printf 'search au-team.irpo\nnameserver 77.88.8.8\n' > /etc/net/ifaces/ens3/resolv.conf
```

После запуска своего BIND поменяй DNS на `127.0.0.1` (см. раздел 8). В разборе были два DNS: сначала внешний, потом localhost; локальный лучше поставить первым, чтобы не терять разрешение внутренних имен.

BR-SRV:

```bash
printf '10.20.20.2/28\n' > /etc/net/ifaces/ens3/ipv4address
printf 'default via 10.20.20.1\n' > /etc/net/ifaces/ens3/ipv4route
printf 'search au-team.irpo\nnameserver 10.10.100.2\n' > /etc/net/ifaces/ens3/resolv.conf
```

BR-CLI:

```bash
printf '10.20.30.2/29\n' > /etc/net/ifaces/ens3/ipv4address
printf 'default via 10.20.30.1\n' > /etc/net/ifaces/ens3/ipv4route
printf 'search au-team.irpo\nnameserver 10.10.100.2\n' > /etc/net/ifaces/ens3/resolv.conf
```

На каждой измененной Linux-машине:

```bash
systemctl restart network
ip -br a
ip r
cat /etc/resolv.conf
```

`ipv4address` — свой адрес и маска; `ipv4route` — шлюз; `resolv.conf` — адрес DNS и поисковый суффикс. Изменять сеть лучше из консоли VM, иначе можно потерять SSH.

### HQ-CLI

В разборе получает адрес по DHCP. Проверить `ip a`, `ip r`, `cat /etc/resolv.conf`. Если не получает — проверить VLAN200 и DHCP на HQ-RTR. Если используется etcnet, `BOOTPROTO=dhcp` в `options`, убрать конфликтующие старые статические параметры; если NetworkManager, выбрать автоматический IPv4 (DHCP) в настройках соединения и переподключить. Не переключай менеджеры сети без необходимости.

### Часовой пояс

Linux (все машины):

```bash
timedatectl
timedatectl set-timezone Europe/Moscow
```

EcoRouter (оба):

```text
conf t
ntp timezone utc+3
end
write memory
show ntp timezone
```

Это только отображение местного времени, не синхронизация часов (Chrony — модуль 2).

<a id="fw"></a>
## 5. BR-FW — Ideco NGFW

**Где:** браузер BR-CLI, после настройки его сети. Адрес: `https://10.20.30.1:8443`. В DOCX логин `Admin`, пароль `IdecoP@ssw0rd` (учебный стенд). Прими самоподписанный сертификат только если уверен, что это твой локальный FW.

На консоли FW (если доступна): `hostname`, `ip a`, `timedatectl`. В исходнике команда имени `hostnamectl set-hostname br-fw.au-team.irpo`; если в твоей версии Ideco имя настраивается только веб-интерфейсом, используй его.

IP должны быть: Leth2 `10.20.10.2/30`, Leth3 `10.20.20.1/28`, Leth4 `10.20.30.1/29`. Проверь соответствие интерфейсов физическим сетям; в GUI имена могут отличаться.

**OSPF по скриншотам DOCX, последние страницы:**

1. Меню → **Маршрутизация → OSPF**.
2. Включи OSPF. Router ID на примере `10.20.30.1`.
3. Аутентификация соседей → MD5 → Key ID `1`, пароль `P@ssw0rd` → Сохранить.
4. Локальные интерфейсы → Добавить. В примере указан `oif0` (проверить, что это интерфейс к BR-RTR, сеть `10.20.10.0/30`), Area `0`, тип `Normal`, стоимость `1` → Добавить.
5. Убедись, что локальные сети `10.20.20.0/28` и `10.20.30.0/29` анонсируются в OSPF (пассивно, если доступно; точный экран настройки анонсов в DOCX не показан).
6. Для выхода в Интернет у FW нужен маршрут по умолчанию через `10.20.10.1`, если он не был получен автоматически. Проверь правила FW: трафик HQ ↔ BR, DNS, SSH, ICMP и сервисы экзамена должны быть разрешены по заданию; не включай лишний NAT между офисами.

Проверка после OSPF на BR-RTR: `show ip ospf neighbor`, `show ip route ospf` → сосед FW и сети BR за ним. С BR-SRV `ping -c 3 10.20.20.1`, затем `ping -c 3 10.10.100.2`.

<a id="routing"></a>
## 6. GRE, OSPF, NAT, DHCP — самое важное

### 6.1 GRE — виртуальный кабель между офисами

Сначала WAN и default route должны работать. HQ-RTR должен пинговать `172.16.2.2`, BR-RTR — `172.16.1.2`.

HQ-RTR:

```text
conf t
interface tunnel.0
ip address 10.10.10.1/30
ip tunnel 172.16.1.2 172.16.2.2 mode gre
end
write memory
```

BR-RTR:

```text
conf t
interface tunnel.0
ip address 10.10.10.2/30
ip tunnel 172.16.2.2 172.16.1.2 mode gre
end
write memory
```

Запомни: `ip tunnel СВОЙ_WAN ЧУЖОЙ_WAN mode gre`. Адрес внутри туннеля — отдельная сеть. GRE инкапсулирует пакеты, **не шифрует** их.

Проверка: `show interface tunnel.0` → up, правильные source/destination; HQ: `ping 10.10.10.2`, BR: `ping 10.10.10.1`.

### 6.2 OSPF — роутеры автоматически узнают сети друг друга

HQ-RTR (из DOCX):

```text
conf t
router ospf 0
network 10.10.100.0/27 area 0
network 10.10.200.0/28 area 0
network 10.10.30.0/29 area 0
network 10.10.10.0/30 area 0
passive-interface default
no passive-interface tunnel.0
area 0 authentication
exit
interface tunnel.0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
end
write memory
```

BR-RTR (из DOCX, с FW):

```text
conf t
router ospf 0
network 10.20.10.0/30 area 0
network 10.10.10.0/30 area 0
passive-interface default
no passive-interface tunnel.0
no passive-interface fw
area 0 authentication
exit
interface tunnel.0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
exit
interface fw
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
end
write memory
```

- `router ospf 0` — процесс OSPF. `network` — локальные сети, которые нужно объявить.
- `area 0` — основная область; `passive-interface default` — не формировать соседей на всех интерфейсах, но объявлять подключенные сети.
- `no passive-interface tunnel.0` — разрешить соседство только в туннеле; `fw` — дополнительное соседство с Ideco на этом варианте стенда.
- MD5: одинаковый Key ID 1, пароль и метод на обоих концах каждого линка. Это защита обмена маршрутами, не шифрование пользовательского трафика.

Проверка на обоих:

```text
show ip ospf neighbor
show ip route ospf
show ip route
```

Ожидай состояние FULL у соседей и маршруты с `O`. На HQ должны появиться BR-сети; на BR — HQ-сети. Если FW нет в варианте задания, вместо `fw` анонсируй свою непосредственно подключенную BR LAN и не включай лишнее соседство.

### 6.3 NAT/PAT на HQ-RTR и BR-RTR

**Зачем:** внутренние IP офиса не видны в Интернете; подменяются WAN-IP маршрутизатора. `overload` позволяет множеству клиентов использовать один IP через разные порты. GRE не помечаем NAT outside, чтобы трафик между офисами не транслировался.

HQ-RTR (как в DOCX):

```text
conf t
interface isp
ip nat outside
exit
interface vl100
ip nat inside
exit
interface vl200
ip nat inside
exit
interface vl999
ip nat inside
exit
ip nat pool HQ 10.10.0.1-10.10.200.254
ip nat source dynamic inside-to-outside pool HQ overload interface isp
end
write memory
```

BR-RTR:

```text
conf t
interface isp
ip nat outside
exit
interface fw
ip nat inside
exit
ip nat pool BR 10.0.0.1-10.254.254.254
ip nat source dynamic inside-to-outside pool BR overload interface isp
end
write memory
```

Пулы здесь дословно из разбора (широкие диапазоны исходных адресов). Если на экзамене требуют ограничить NAT конкретными подсетями, настрой пул/правила по актуальному заданию и синтаксису версии EcoRouter.

**Проверка:** с Linux-клиента `ping -c 5 77.88.8.8`; пока идёт трафик, на RTR `show ip nat translations`. PAT должен показывать трансляции. Пустая таблица без активного трафика сама по себе не доказывает ошибку.

### 6.4 DHCP на HQ-RTR

В DOCX DHCP уже настроен. Проверка:

```text
show dhcp-server 1 detailed
show dhcp-server clients vl200
```

Пул `VLAN200`, gateway `10.10.200.1`, DNS `10.10.100.2`, domain `au-team.irpo`, mask `255.255.255.240`.

Если нет — пример с нуля, адаптирован из практикума:

```text
conf t
ip pool VLAN200 10.10.200.2-10.10.200.14
dhcp-server 1
pool VLAN200 1
mask 255.255.255.240
gateway 10.10.200.1
dns 10.10.100.2
domain-name au-team.irpo
exit
exit
interface vl200
dhcp-server 1
end
write memory
```

IP шлюза исключен из раздачи, .15 — broadcast. `pool` — привязывает диапазон, `mask/gateway/dns/domain-name` — параметры для клиента. Последний `dhcp-server 1` — слушать DHCP на VLAN200.

Проверка на HQ-CLI: переподключить сеть, `ip a`, `ip r`, `cat /etc/resolv.conf`, `ping -c 3 10.10.200.1`. Для DNS A/PTR HQ-CLI узнай реально выданный IP (в разборе .2).

<a id="ssh"></a>
## 7. Пользователи и SSH

### На HQ-RTR и BR-RTR: net_admin

```text
show users localdb
```

Если нет пользователя или роль неверная:

```text
conf t
username net_admin
password P@ssw0rd
role admin
end
write memory
show users localdb
```

Роль admin = максимальные привилегии. Не путай `net_admin` с `net-admin`: в основном требовании и DOCX — нижнее подчеркивание.

### На HQ-SRV и BR-SRV: sshuser

```bash
id sshuser
getent group wheel
# если пользователя еще нет и UID свободен:
useradd -m -u 1010 sshuser
passwd sshuser
# ввести дважды: P@ssw0rd
usermod -aG wheel sshuser
visudo
```

В sudoers либо раскомментировать предусмотренную в Альт строку для `WHEEL_USERS` с `NOPASSWD: ALL` (как в практикуме), либо добавить отдельную строку для sshuser:

```sudoers
sshuser ALL=(ALL:ALL) NOPASSWD: ALL
```

Отдельная строка не даёт всем остальным членам wheel дополнительных прав. Не надо без проверки менять «строку 123»: номера строк зависят от версии. `visudo` проверяет синтаксис перед сохранением. `-u 1010` — UID, `-m` — домашняя папка, `-aG` — добавить в группу, не выкидывая из других групп.

Проверка:

```bash
visudo -c
id sshuser
su - sshuser
sudo -n id
exit
```

Должно быть `uid=1010(sshuser)` и `sudo -n id` показывает `uid=0(root)` без запроса пароля.

### SSH: порт 2024, только sshuser, 2 попытки, баннер

На обоих SRV. Сделай резервную копию и отредактируй файл:

```bash
cp -a /etc/openssh/sshd_config /etc/openssh/sshd_config.bak
vim /etc/openssh/sshd_config
```

Найди или добавь в глобальной части (до блоков `Match`), избегая конфликтующих значений:

```sshconfig
Port 2024
AllowUsers sshuser
MaxAuthTries 2
PasswordAuthentication yes
Banner /etc/openssh/banner
```

```bash
printf 'Authorized access only\n' > /etc/openssh/banner
sshd -t
systemctl enable --now sshd
systemctl restart sshd
ss -lntp | grep ':2024'
```

`Port` — куда подключаться; `AllowUsers` — кого пускать; `MaxAuthTries` — сколько попыток на соединение; `Banner` — сообщение до входа. На клиенте:

```bash
ssh -p 2024 sshuser@10.10.100.2
ssh -p 2024 sshuser@10.20.20.2
```

Пароль `P@ssw0rd`. Проверь также, что другой пользователь не допускается. Если `Connection refused` — проверить службу и порт; если timeout — проверить маршруты и FW. Не закрывай текущую рабочую консоль до успешной проверки.

<a id="dns"></a>
## 8. DNS на HQ-SRV — имена вместо IP

DNS A: имя → IPv4. PTR: IPv4 → имя. CNAME: второе имя для уже существующей записи. В разборе A-запись `hq-rtr` указывает на WAN `172.16.1.2`, но PTR `10.10.100.1` указывает на hq-rtr. Ниже сохраняем эту схему и добавляем PTR WAN через отдельную зону при необходимости; для задания с обратным соответствием локальной сети можно согласованно поменять A на `10.10.100.1`, если этого требует выданная таблица.

На HQ-SRV:

```bash
apt-get update
apt-get install -y bind bind-utils
ls -ld /etc/bind /var/lib/bind/etc
```

В Альт `/etc/bind` обычно связан с `/var/lib/bind/etc`; проверь действительный путь, не создавай две независимые конфигурации. Сделай копии файлов перед изменениями.

### 8.1 Настройки сервера

Открой `/etc/bind/options.conf`. В существующем блоке `options` выстави параметры (не создавай второй блок options):

```bind
listen-on { 127.0.0.1; 10.10.100.2; };
listen-on-v6 { none; };
forwarders { 77.88.8.8; };
allow-query { any; };
recursion yes;
allow-recursion { 127.0.0.1; 10.10.0.0/16; 10.20.0.0/16; 172.16.1.0/28; 172.16.2.0/28; };
```

`listen-on` — на каких адресах слушать DNS; `forwarders` — пересылать запросы о внешних доменах; `allow-query` — кто может спрашивать; `allow-recursion` — кому разрешено рекурсивное разрешение. В учебной сети `allow-query { any; };` из DOCX допустимо, в публичной сети лучше ограничить.

### 8.2 Объявить зоны

В `/etc/bind/rfc1912.conf` добавить, только если таких блоков ещё нет (файлы из DOCX):

```bind
zone "au-team.irpo" {
    type master;
    file "au-team.irpo.zone";
    allow-update { none; };
};
zone "10.10.in-addr.arpa" {
    type master;
    file "10.10.in-addr.arpa";
    allow-update { none; };
};
```

Относительные имена файлов работают, если `directory` в options указывает на каталог зон, как в исходнике. Проверь `named-checkconf -p` и существующие примеры; при другой структуре адаптируй `file` к каталогу, доступному BIND внутри chroot.

### 8.3 Прямая зона `/etc/bind/zone/au-team.irpo.zone`

```bind
$TTL 86400
@ IN SOA hq-srv.au-team.irpo. root.au-team.irpo. (
    2026121701 ; serial — увеличивать при каждом изменении
    3600       ; refresh
    1800       ; retry
    604800     ; expire
    86400      ; negative TTL
)
@       IN NS    hq-srv.au-team.irpo.
@       IN A     10.10.100.2
hq-rtr  IN A     172.16.1.2
br-rtr  IN A     172.16.2.2
hq-srv  IN A     10.10.100.2
hq-cli  IN A     10.10.200.2
br-srv  IN A     10.20.20.2
br-cli  IN A     10.20.30.2
br-fw   IN A     10.20.10.2
web     IN A     172.16.1.1
docker  IN A     172.16.2.1
moodle  IN CNAME hq-rtr.au-team.irpo.
wiki    IN CNAME hq-rtr.au-team.irpo.
```

`web/docker` — дополнительные записи DOCX, CNAME `moodle/wiki` — обязательные в практикуме, но отсутствовали в скриншоте DOCX; добавлены для выполнения требования практикума. IP HQ-CLI должен совпадать с его реальным DHCP-адресом. Точки в конце полных имен важны: без точки BIND допишет имя зоны повторно. `@` — сама зона, `SOA` — её служебные параметры, `NS` — авторитетный сервер.

### 8.4 Обратная зона `/etc/bind/zone/10.10.in-addr.arpa`

```bind
$TTL 86400
@ IN SOA hq-srv.au-team.irpo. root.au-team.irpo. (
    2026121701 3600 1800 604800 86400
)
@       IN NS  hq-srv.au-team.irpo.
1.100   IN PTR hq-rtr.au-team.irpo.
2.100   IN PTR hq-srv.au-team.irpo.
2.200   IN PTR hq-cli.au-team.irpo.
```

Как запомнить PTR: `10.10.100.2` → `2.100.10.10.in-addr.arpa.`. Последние два октета переворачиваются, потому что сама зона уже содержит `10.10.in-addr.arpa`. Если нужен PTR WAN HQ-RTR (`172.16.1.2`), добавь отдельную зону `1.16.172.in-addr.arpa` с записью `2 IN PTR hq-rtr.au-team.irpo.` и аналогичными SOA/NS; не пытайся записывать WAN в зону 10.10.

### 8.5 Проверка и запуск

```bash
chgrp named /etc/bind/zone/au-team.irpo.zone /etc/bind/zone/10.10.in-addr.arpa
named-checkconf
named-checkconf -z
named-checkzone au-team.irpo /etc/bind/zone/au-team.irpo.zone
named-checkzone 10.10.in-addr.arpa /etc/bind/zone/10.10.in-addr.arpa
systemctl enable --now bind
systemctl restart bind
systemctl status bind
```

Если проверка ругается на права/пути, проверь chroot, группу `named` и существующий rndc.key. Практикум (стр. 61–62) предлагает сгенерировать rndc.key; не перезаписывай работающий ключ. При ошибках сначала `journalctl -u bind -n 50`.

После успешного запуска на HQ-SRV:

```bash
printf 'search au-team.irpo\nnameserver 127.0.0.1\n' > /etc/net/ifaces/ens3/resolv.conf
systemctl restart network
```

На клиенте (и можно на сервере) проверь запросы явно к HQ-SRV:

```bash
host hq-srv.au-team.irpo 10.10.100.2
host br-srv.au-team.irpo 10.10.100.2
host 10.10.100.2 10.10.100.2
host 10.10.100.1 10.10.100.2
host -t CNAME wiki.au-team.irpo 10.10.100.2
host ya.ru 10.10.100.2
ping -c 3 br-srv.au-team.irpo
```

Ожидай правильные адреса, PTR, CNAME и ответы по Интернету. Если `host` не установлен, используй `nslookup` или установи `bind-utils`. `ss -lunp | grep ':53'` покажет UDP-порт DNS.

<a id="check1"></a>
## 9. Чек-лист модуля 1

- [ ] Имена соответствуют заданию, FQDN на Linux и домен на RTR.
- [ ] IP, маски и шлюзы на всех машинах, адреса внесены в отчет.
- [ ] ISP forwarding=1, MASQUERADE, есть Интернет.
- [ ] HQ VLAN100/200/999, access/trunk и шлюзы проверены.
- [ ] RTR default route, GRE up, пинг туннеля в обе стороны.
- [ ] OSPF FULL, маршруты между HQ/BR, пароль MD5 на туннеле и FW (для стенда DOCX).
- [ ] NAT офисов, с клиентов пинг внешнего IP и внешнего имени.
- [ ] DHCP HQ-CLI получает IP, маску, gateway, DNS и суффикс.
- [ ] sshuser UID 1010, sudo без пароля; net_admin admin.
- [ ] SSH 2024 только sshuser, баннер, две попытки.
- [ ] DNS A/PTR/CNAME и пересылка наружу.
- [ ] Часовой пояс на всех устройствах, конфиги сохранены, отчеты на рабочем месте.

<a id="module2"></a>
## 10. Модуль 2 — серверные службы

Дальше — по PDF, печатные страницы 67–91 (страницы файла 68–92). DOCX покрывает только первый модуль. Адреса ниже адаптированы к твоему стенду; не переносить вслепую на другой вариант задания. В самом PDF есть расхождения между перечнем требований и примерами (см. раздел 12).

### 10.1 RAID5 и NFS — HQ-SRV + HQ-CLI

RAID5 объединяет три диска, выдерживает отказ одного диска. Из трёх по 1 ГБ полезный объём около 2 ГБ. NFS позволяет HQ-CLI видеть папку сервера как локальную.

**На HQ-SRV, root. ВНИМАНИЕ: `mdadm --create`, `mkfs` уничтожают существующие данные.** Использовать только пустые дополнительные диски, не системный диск, и только если массив ещё не создан.

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
cat /proc/mdstat
apt-get install -y mdadm
# Только если именно sdb/sdc/sdd — три пустых диска по 1 ГБ:
mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd
cat /proc/mdstat
mdadm --detail /dev/md0
```

Практикум форматирует весь `/dev/md0`. Если в твоем задании явно сказано создать раздел — после сборки используй `fdisk /dev/md0` (`n`, значения по умолчанию, `w`, предварительно убедись, что массив пустой), затем форматируй `/dev/md0p1`, а не `/dev/md0`. Ниже пример практикума без отдельного раздела:

```bash
mkfs.ext4 /dev/md0
mkdir -p /raid5
# сохранить конфигурацию, если файл пустой/новый:
printf 'DEVICE partitions\n' > /etc/mdadm.conf
mdadm --detail --scan >> /etc/mdadm.conf
blkid /dev/md0
```

Если существует другой массив, не перезаписывай его конфиг — добавь только новую ARRAY-строку без дублей. Путь `/etc/mdadm.conf` указан в задании; пример PDF использует `/etc/mdadm/mdadm.conf`. Проверь путь конфигурации твоей версии `mdadm` и при необходимости используй его, сохранив требуемый отчетный файл.

В `/etc/fstab` добавь одну строку (подставить UUID из `blkid`, для варианта с разделом взять UUID `/dev/md0p1`):

```fstab
UUID=<UUID_EXT4> /raid5 ext4 defaults 0 2
```

```bash
mount -a
findmnt /raid5
df -h /raid5
```

Только после проверки, что `/raid5` смонтирован с RAID, подними NFS:

```bash
apt-get install -y nfs-server nfs-utils
mkdir -p /raid5/nfs
chmod 777 /raid5/nfs
vim /etc/exports
```

Добавь:

```exports
/raid5/nfs 10.10.200.0/28(rw,sync,no_subtree_check,no_root_squash)
```

`rw` — чтение и запись; `sync` — подтверждать после записи; `no_root_squash` — сохранять права удаленного root, в методичке так, но это небезопасно вне изолированного учебного стенда; обычный NFS лучше использовать с `root_squash` и нормальными владельцами вместо 777.

```bash
systemctl enable --now nfs-server
exportfs -rav
exportfs -v
```

На HQ-CLI:

```bash
su -
apt-get update && apt-get install -y nfs-utils
mkdir -p /mnt/nfs
vim /etc/fstab
```

Добавить:

```fstab
10.10.100.2:/raid5/nfs /mnt/nfs nfs defaults,_netdev,nofail 0 0
```

```bash
mount -a
findmnt /mnt/nfs
showmount -e 10.10.100.2
touch /mnt/nfs/test.txt
ls -l /mnt/nfs
```

На HQ-SRV `ls -l /raid5/nfs` должен показать test.txt. В отчёт: `lsblk`, `cat /proc/mdstat`, `mdadm --detail`, `df -h`, `exportfs -v`, `findmnt`.

### 10.2 Chrony — время

**В практическом примере PDF сервером выступает ISP, stratum 5.** В общем задании на стр. 69 файла указан HQ-RTR, что конфликтует с примером. EcoRouter не является обычным Linux для установки chrony. Ниже именно рабочая схема из примера с ISP; при требовании HQ-RTR уточни доступные функции NTP-сервера конкретной версии и не выдавай ISP за HQ-RTR.

На ISP:

```bash
apt-get install -y chrony
vim /etc/chrony.conf
```

Параметры в конфиге (существующие внешние источники можно оставить, если задание не требует автономного сервера):

```conf
local stratum 5
allow 172.16.1.0/28
allow 172.16.2.0/28
allow 10.10.0.0/16
allow 10.20.0.0/16
```

```bash
systemctl enable --now chronyd
systemctl restart chronyd
chronyc tracking
chronyc clients
```

`local stratum 5` — использовать локальные часы как источник stratum 5 при отсутствии более точных источников. Если нужен именно stratum 5 в автономной сети, убери активные внешние `server/pool`, иначе реальный stratum зависит от источника.

На HQ-SRV и HQ-CLI, а также BR-SRV (при необходимости BR-CLI), установи chrony и в `/etc/chrony.conf` укажи для HQ:

```conf
server 172.16.1.1 iburst
```

Для BR:

```conf
server 172.16.2.1 iburst
```

Если по заданию нужен единственный источник, закомментируй остальные server/pool. `iburst` — быстрая начальная синхронизация.

```bash
systemctl enable --now chronyd
systemctl restart chronyd
chronyc sources -v
chronyc tracking
```

HQ-RTR:

```text
conf t
ntp server 172.16.1.1
end
write memory
```

BR-RTR — `ntp server 172.16.2.1` аналогично. Проверять NTP командами `show ntp ?` (доступные show-команды зависят от версии). В Linux ищи источник `^*`; если нет, проверь доступность UDP 123, маршруты, allow и NAT. Часы не синхронизируются мгновенно.

### 10.3 Ansible на BR-SRV

Ansible управляет машинами по SSH, инвентарь — список устройств. `ansible -m ping` проверяет SSH и выполнение Python, не ICMP.

**Сначала** на HQ-CLI нужен рабочий SSH-пользователь и служба SSH, если клиент еще не принимает SSH; это доп. настройка, в модуле 1 SSH требовался только на серверах. Пример: на HQ-CLI создать пользователя `sshuser`, установить пароль по заданию и настроить порт 2024 так же, как в разделе 7, если это разрешено. Проверь Python 3 на управляемых Linux.

На BR-SRV:

```bash
apt-get update && apt-get install -y ansible sshpass
mkdir -p /etc/ansible
ssh -p 2024 sshuser@10.10.100.2
# выйти из SSH: exit
ssh -p 2024 sshuser@10.10.200.2
# выйти: exit
```

В `/etc/ansible/hosts` (пример для двух Linux-машин из подробного раздела PDF; адрес HQ-CLI заменить фактическим):

```ini
[hq_linux]
hq-srv ansible_host=10.10.100.2
hq-cli ansible_host=10.10.200.2

[hq_linux:vars]
ansible_user=sshuser
ansible_port=2024
ansible_python_interpreter=/usr/bin/python3
```

В `/etc/ansible/ansible.cfg`:

```ini
[defaults]
inventory = /etc/ansible/hosts
interpreter_python = auto_silent
```

```bash
cd /etc/ansible
ansible all -m ping --ask-pass
```

Ввести пароль пользователя, ожидаемый результат: `SUCCESS` и `"ping": "pong"`. Если надо без пароля, можно сгенерировать учебный SSH-ключ на BR-SRV (`ssh-keygen -t ed25519`) и скопировать через `ssh-copy-id -p 2024 sshuser@10.10.100.2`, затем аналогично HQ-CLI. После этого `ansible all -m ping`. Не выключай проверку host key глобально, если можно заранее проверить и принять ключи серверов.

В общем задании также указаны HQ-RTR и BR-RTR, но стандартный Ansible `ping` требует Python на целевой Linux-машине и обычно неприменим к CLI EcoRouter. Для управления роутерами нужен поддерживаемый SSH/network_cli-плагин и его модуль проверки; рабочий пример в PDF не приведен. Не добавляй роутеры в Linux-группу и не обещай `pong`, пока не проверишь возможности версии. В отчёте покажи фактический результат.

### 10.4 Docker + MediaWiki на BR-SRV

Контейнер wiki — веб-приложение на 80 внутри, 8080 снаружи; mariadb — база данных на 3306 внутри общей Docker-сети. БД не нужно публиковать на всех интерфейсах.

```bash
apt-get install -y docker-engine docker-compose
systemctl enable --now docker
cd /root
vim wiki.yml
```

Содержимое `/root/wiki.yml` (адаптация примера PDF: явные имена контейнеров, постоянный том БД, корректный YAML):

```yaml
services:
  mariadb:
    image: mariadb:latest
    container_name: mariadb
    environment:
      MYSQL_ROOT_PASSWORD: toor
      MYSQL_DATABASE: mediawiki
      MYSQL_USER: wiki
      MYSQL_PASSWORD: WikiP@ssw0rd
    volumes:
      - mariadb_data:/var/lib/mysql
  wiki:
    image: mediawiki:latest
    container_name: wiki
    ports:
      - "8080:80"
    depends_on:
      - mariadb
    volumes:
      - wiki_images:/var/www/html/images
      # Раскомментировать после сохранения LocalSettings.php:
      # - /root/LocalSettings.php:/var/www/html/LocalSettings.php:ro
volumes:
  mariadb_data:
  wiki_images:
```

`environment` для MariaDB создает базу и пользователя при первом запуске пустого тома. `ports: "8080:80"` — порт хоста : порт контейнера. `depends_on` задаёт порядок запуска, но не гарантирует готовность базы. В YAML важны пробелы, Tab не использовать.

```bash
cd /root
docker compose -f wiki.yml config
docker compose -f wiki.yml up -d
docker compose -f wiki.yml ps
```

Если `docker compose` не распознан, в версии из репозитория может быть отдельная команда `docker-compose`; используй тот же набор аргументов с ней.

На HQ-CLI открыть `http://10.20.20.2:8080` (если FW разрешает доступ). В установщике MediaWiki выбрать MySQL/MariaDB, сервер БД `mariadb`, база `mediawiki`, пользователь `wiki`, пароль `WikiP@ssw0rd`. Администратора wiki создать с именем `wiki` и паролем по заданию. Скачать `LocalSettings.php` и передать его на BR-SRV (например, scp):

```bash
# с HQ-CLI, из папки с файлом:
scp -P 2024 LocalSettings.php sshuser@10.20.20.2:/home/sshuser/
```

На BR-SRV:

```bash
cp /home/sshuser/LocalSettings.php /root/LocalSettings.php
```

В `wiki.yml` раскомментировать строку монтирования LocalSettings.php. Убедись, что это файл, а не каталог. Если Wiki будет работать через `wiki.au-team.irpo`, настрой `$wgServer` в LocalSettings.php на требуемый внешний URL при необходимости. Проверить права чтения файла внутри контейнера; не делать парольный конфиг общедоступным без нужды.

```bash
cd /root
docker compose -f wiki.yml up -d
docker compose -f wiki.yml ps
docker logs wiki --tail 30
curl -I http://127.0.0.1:8080
```

Проверка из браузера: открывается Wiki без повторного установщика. Не используй `docker compose down -v`, если не хочешь удалить данные БД. `latest` — как в источнике, для повторяемости лабораторной работы лучше фиксировать совместимые версии образов, которые доступны на стенде.

### 10.5 Статический NAT — проброс портов на RTR

Вход на WAN:порт переходит на внутренний IP:порт. Формат EcoRouter из PDF: `ip nat source static tcp ВНУТРЕННИЙ_IP ВНУТРЕННИЙ_ПОРТ ВНЕШНИЙ_IP ВНЕШНИЙ_ПОРТ`.

HQ-RTR:

```text
conf t
ip nat source static tcp 10.10.100.2 2024 172.16.1.2 2024
end
write memory
```

BR-RTR:

```text
conf t
ip nat source static tcp 10.20.20.2 2024 172.16.2.2 2024
ip nat source static tcp 10.20.20.2 8080 172.16.2.2 80
end
write memory
```

Вторая строка на BR — если требуется входной 80 → внутренний 8080 для Wiki. В примере PDF порты переставлены местами относительно собственного описания; здесь порядок исправлен согласно формату команды и требуемому направлению. Проверь `ip nat source static tcp ?` на своем EcoRouter. На FW должен быть разрешен вход к BR-SRV по этим портам, иначе NAT не поможет.

Проверка с ISP или другого узла на внешней стороне маршрутизатора:

```bash
ssh -p 2024 sshuser@172.16.1.2
ssh -p 2024 sshuser@172.16.2.2
curl -I http://172.16.2.2/
```

На RTR `show ip nat translations`. Не проверяй проброс только из внутренней сети (hairpin NAT может не поддерживаться).

### 10.6 Moodle на HQ-SRV

Apache — веб-сервер; PHP — выполнение кода Moodle; MariaDB — хранение пользователей и курсов; moodledata — данные вне публичного web-root.

По PDF используется PHP 8.2 и Moodle 4.5. Версии пакетов и доступ к репозиториям должны соответствовать стенду.

```bash
apt-get update
apt-get install -y apache2 php8.2 apache2-mods apache2-mod_php8.2 php8.2-libs mariadb-server php8.2-opcache php8.2-curl php8.2-gd php8.2-intl php8.2-mysqlnd-mysqli php8.2-xmlrpc php8.2-zip php8.2-soap php8.2-mbstring php8.2-xmlreader php8.2-fileinfo php8.2-sodium
systemctl enable --now httpd2 mariadb
mariadb -u root
```

В консоли MariaDB (SQL, не bash):

```sql
CREATE DATABASE moodledb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'moodle'@'localhost' IDENTIFIED BY 'P@ssw0rd';
GRANT ALL PRIVILEGES ON moodledb.* TO 'moodle'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

PDF в примере называет базу `moodle`, но в задании — `moodledb`; используй `moodledb` последовательно в SQL и установщике. Если БД или пользователь уже существуют, проверь их, не удаляй данные.

```bash
cd /tmp
wget https://download.moodle.org/download.php/direct/stable405/moodle-latest-405.tgz
tar -xf moodle-latest-405.tgz
mv moodle /var/www/html/
mkdir -p /var/www/moodledata
chown -R apache2:apache2 /var/www/html/moodle /var/www/moodledata
```

Проверь, что каталог `/var/www/html/moodle` действительно содержит `install.php`, а пользователь Apache действительно `apache2`. Если на экзамене архив уже предоставлен — используй его вместо загрузки.

В `/etc/httpd2/conf/sites-available/default.conf` изменить DocumentRoot и соответствующий Directory на каталог Moodle (не удалять остальные необходимые директивы):

```apache
DocumentRoot /var/www/html/moodle
<Directory /var/www/html/moodle>
    Require all granted
    AllowOverride All
</Directory>
```

В `/etc/php/8.2/apache2-mod_php/php.ini`:

```ini
max_input_vars = 5000
```

```bash
systemctl restart httpd2
systemctl status httpd2 mariadb
curl -I http://127.0.0.1/
```

Из HQ-CLI открыть `http://10.10.100.2/install.php`. Указать:

- Каталог данных `/var/www/moodledata`.
- Тип MariaDB (если инсталлятор требует, `$CFG->dbtype = 'mariadb';` в config.php).
- Host `localhost`, DB `moodledb`, user `moodle`, пароль `P@ssw0rd`.
- Пользователь Moodle `admin`, пароль `P@ssw0rd`.
- Название/краткое название сайта — номер рабочего места согласно заданию, без лишних подписей.

Для работы через обратный прокси нужно выставить `$CFG->wwwroot` в итоговый URL `http://moodle.au-team.irpo` и при необходимости `$CFG->reverseproxy = true;` после настройки nginx. Проверить вход администратора и главную страницу. Если Moodle не разрешает доступ, смотри `/var/log/httpd2/`, `journalctl -u httpd2`, версию PHP и расширения.

### 10.7 nginx — обратный прокси

Два домена приходят на один адрес, nginx смотрит HTTP Host и отправляет запрос на нужный backend. Moodle — HQ-SRV:80, Wiki — BR-SRV:8080.

**В задании PDF nginx должен быть на HQ-RTR, а в разборе HQ-RTR — EcoRouter.** Подробный пример PDF указывает HQ-SRV, где уже работает Apache на 80, поэтому одновременно слушать тот же IP:80 нельзя. Ниже конфиг для отдельного Linux-узла/среды на HQ-RTR, если она предусмотрена, или для отдельного proxy IP, на котором не слушает Apache. Место размещения согласуй с выданной схемой. Если доступен только HQ-SRV, возможна адаптация: nginx слушает отдельный порт (например, 8081), а HQ-RTR пробрасывает внешний 80 на него. Это обходной вариант, не доказанное выполнение требования «nginx на HQ-RTR».

На Linux-узле прокси:

```bash
apt-get install -y nginx
vim /etc/nginx/nginx.conf
```

Добавить внутрь уже существующего `http { ... }` два server-блока (или отдельный файл в подключаемом каталоге):

```nginx
server {
    listen 80;
    server_name moodle.au-team.irpo;
    location / {
        proxy_pass http://10.10.100.2:80;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
server {
    listen 80;
    server_name wiki.au-team.irpo;
    location / {
        proxy_pass http://10.20.20.2:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Если выбран обходной вариант на HQ-SRV с Apache: в обоих server-блоках `listen 8081;`, `proxy_pass` Moodle оставить на 80, проверить, что нет других nginx server на конфликтующем порту 80, и на HQ-RTR добавить:

```text
conf t
ip nat source static tcp 10.10.100.2 8081 172.16.1.2 80
end
write memory
```

Внутренним клиентам для доступа к WAN HQ-RTR в этом варианте может потребоваться поддержка hairpin NAT. Если она отсутствует, потребуется другое согласованное размещение или отдельный IP прокси и DNS-записи согласно заданию; не меняй обязательные CNAME просто ради красивой проверки.

```bash
nginx -t
systemctl enable --now nginx
systemctl restart nginx
```

На HQ-CLI/BR-CLI:

```bash
host moodle.au-team.irpo
host wiki.au-team.irpo
curl -I http://moodle.au-team.irpo/
curl -I http://wiki.au-team.irpo/
```

`proxy_pass` — адрес реального сервиса; `server_name` — по какому имени выбирать блок; `proxy_set_header Host` сохраняет имя, чтобы приложение генерировало корректные ссылки. `502 Bad Gateway` — nginx жив, backend недоступен/не слушает; `Address already in use` — порт занят.

### 10.8 Samba AD — пункт задания, которого нет в подробном разборе PDF

**В PDF (страница файла 69) требование есть, пошаговой инструкции нет.** Ниже ориентир для самостоятельной практики (добавлено как справочный шаблон, не готовая проверенная конфигурация конкретного Альт). Не разворачивай вслепую в домене `au-team.irpo`: HQ-SRV уже авторитетный DNS этой зоны. Домен AD, DNS-интеграцию и пароли пользователей нужно взять из экзаменационного задания. Для отдельной тренировки можно выбрать отдельный поддомен AD и настроить conditional forwarding на HQ-SRV.

Что требуется: BR-SRV — Samba AD DC; 5 пользователей user1hq…user5hq; группа hq; HQ-CLI — член домена; группа может входить на ПК и выполнять через sudo только cat, grep, id; импорт `/opt/users.csv`.

На выделенном чистом BR-SRV (справочные команды, проверить установленный пакет Samba AD DC, названия сервисов и локальные инструкции Альт):

```bash
samba-tool domain provision --interactive
# В диалоге: Realm/Domain из задания, Server Role dc, подходящий DNS backend.
# Далее запустить подходящую службу Samba AD DC (имя зависит от сборки ОС).
samba-tool domain info 127.0.0.1
samba-tool group add hq
samba-tool user create user1hq
samba-tool user create user2hq
samba-tool user create user3hq
samba-tool user create user4hq
samba-tool user create user5hq
samba-tool group addmembers hq user1hq,user2hq,user3hq,user4hq,user5hq
samba-tool group listmembers hq
```

`domain provision` создает контроллер с каталогом пользователей и Kerberos; не запускай повторно на уже существующем DC. `user create` запрашивает пароль, использовать значения задания с учетом политики домена. Перед вступлением HQ-CLI в домен DNS должен разрешать SRV-записи контроллера, часы должны быть синхронизированы. В Альт обычно используется штатный инструмент вступления в домен (графический центр управления / соответствующая утилита версии), затем проверить `getent passwd`, `id` доменного пользователя и вход в сеанс.

Для sudo на клиенте — **не добавляй всю группу hq в wheel**. С помощью `visudo` создай правило для фактического имени доменной группы, которое видно в `id`. Шаблон (если группа действительно называется `hq`, а пути совпадают с `command -v cat grep id`):

```sudoers
%hq ALL=(ALL) /bin/cat, /bin/grep, /usr/bin/id
```

Проверь `sudo -l` под доменным пользователем: разрешены только нужные команды, другие не разрешены. Имена доменных групп могут содержать домен, обратную косую черту или другие символы — адаптируй синтаксис sudoers под вывод `id`. Вне экзамена даже произвольный `sudo cat` дает чтение секретных файлов, ограничивай аргументы.

Импорт CSV: сначала `head -n 5 /opt/users.csv`, выясни разделитель, заголовки и поля. Формат файла не предоставлен, поэтому нельзя надежно написать готовый скрипт импорта. Для каждой строки создать пользователя через `samba-tool user create` с нужными полями, добавить в группы согласно заданию; при массовом импорте использовать Python `csv.DictReader` и `subprocess.run([...], check=True)` вместо разбора через пробелы. Проверка: `samba-tool user list`, `samba-tool group listmembers hq`, вход импортированного пользователя. Не выводи пароли CSV в отчет.

### 10.9 Яндекс Браузер на HQ-CLI

```bash
su -
apt-get update
apt-get install -y yandex-browser-stable
```

В практикуме (стр. 91) указан этот пакет, но общее задание требует версию для организаций. Если пакет другой редакции дан в экзаменационных материалах, используй его. Запусти браузер из обычного пользователя и отметь установку в отчете.

<a id="debug"></a>
## 11. Если не работает — ищи ошибку по порядку

| Симптом | Что проверить |
|---|---|
| Нет IP | `ip a`, имя интерфейса, etcnet options или DHCP, статус линка |
| Не пингуется свой шлюз | маска, VLAN access/trunk, service-instance, кабель/сеть VM |
| RTR не видит другой WAN | default route, ISP IP forwarding, физические сети |
| WAN доступен, GRE нет | перепутаны source/destination, адреса туннеля, GRE проходит через ISP |
| GRE работает, OSPF нет | одинаковая area, пароль/Key ID, passive-interface, `show ip ospf neighbor` |
| Сосед FULL, а сети нет | `network` объявления, FW анонсы, обратный маршрут |
| Пинг между офисами не работает | маршрут туда и обратно, FW, маска и gateway на конечных машинах |
| Офис видит ISP, но не Интернет | NAT обоих RTR и ISP, default route, `iptables -t nat -L -nv`, forwarding |
| Внешний IP пингуется, имя нет | DNS, порт 53, forwarders, `/etc/resolv.conf` |
| DNS не стартует | `named-checkconf -z`, права и пути зон, `journalctl -u bind` |
| SSH timeout | маршруты, FW, NAT; refused — служба/порт; denied — пользователь/пароль |
| Ansible UNREACHABLE | SSH вручную, правильный порт, host key, пользователь |
| Ansible FAILED | Python, interpreter, права |
| NFS не монтируется | exportfs, адрес клиентской сети, порт, сервер, RAID смонтирован |
| MediaWiki не видит БД | имя mariadb, пароль, DB, контейнеры, Docker-сеть, логи |
| Moodle не открывается | httpd2, MariaDB, DocumentRoot, PHP, moodledata |
| nginx 502 | backend, порт, FW, маршрут, логи |

### Мини-набор команд, которые реально стоит выучить

```bash
# Linux
hostname
ip a
ip r
ping -c 3 10.10.100.1
cat /etc/resolv.conf
ss -lntup
systemctl status sshd
journalctl -u sshd -n 50
host hq-srv.au-team.irpo
```

```text
! EcoRouter, из режима #
show ip interface brief
show port brief
show ip route
show ip ospf neighbor
show ip route ospf
show ip nat translations
show running-config
write memory
```

### Как объяснить эксперту своими словами

| Технология | Одно предложение |
|---|---|
| VLAN | Разделяет одну физическую сеть на отдельные логические сети. |
| GRE | Создает виртуальный туннель между маршрутизаторами поверх IP. |
| OSPF | Автоматически обменивается маршрутами и вычисляет пути до других сетей. |
| NAT/PAT | Подменяет внутренние IP внешним адресом, PAT различает подключения по портам. |
| DHCP | Автоматически выдает IP, маску, шлюз и DNS. |
| DNS | Преобразует имена в IP и обратно. |
| SSH | Зашифрованное удаленное управление сервером. |
| RAID5 | Хранилище с распределенной четностью, переносит отказ одного диска. |
| NFS | Сетевая папка, монтируемая как файловая система. |
| Chrony | Синхронизация системного времени через NTP. |
| Ansible | Автоматизированное управление несколькими машинами через SSH. |
| Docker Compose | Описывает и запускает несколько связанных контейнеров из YAML. |
| Reverse proxy | Принимает веб-запросы и передает их нужному внутреннему серверу. |
| Samba AD | Централизованный каталог пользователей, групп и доменная аутентификация. |

<a id="sources"></a>
## 12. Расхождения в исходниках и отчет

### Не перепутай разные варианты

| Вопрос | DOCX / практический пример | Что делать |
|---|---|---|
| WAN и LAN | DOCX 172.16.1/2, 10.10/10.20; PDF 172.16.4/5, 192.168 | В README выбрана адресация DOCX. Приоритет у выданного задания. |
| ISP hostname | DOCX FQDN, PDF исключает ISP из FQDN | Смотреть требование своего варианта. |
| BR-FW | DOCX Ideco с OSPF, основной пример PDF без этой схемы | Не удалять FW и не копировать BR-конфиг без учета его сетей. |
| OSPF | DOCX MD5 и сосед FW, PDF базовый пример только GRE | Использовать фактическую топологию и общий метод аутентификации. |
| DNS | DOCX A WAN HQ-RTR, PTR LAN; PDF требует A/PTR и CNAME | Проверить соответствие таблице задания; CNAME добавлены. |
| RAID | PDF требует раздел, но форматирует md0 целиком; два пути mdadm.conf | Выбрать по требованию и версии ОС. |
| NTP | Общий список HQ-RTR, практический пример ISP | Здесь пример ISP; HQ-RTR как сервер требует проверки платформы. |
| Ansible | Общий список 4 узла, подробный пример 2 Linux | Здесь рабочий шаблон 2 Linux, для EcoRouter нужен отдельный способ. |
| Samba AD | В PDF задание есть, реализации нет | Только справочный шаблон; CSV и имя AD-домена не предоставлены. |
| Moodle | Требуется moodledb, пример moodle | Используется moodledb. |
| Wiki NAT | Описание вход 80 → 8080, пример с обратным порядком | Адаптирован под заявленное направление. |
| nginx | Задание HQ-RTR, пример HQ-SRV (Apache уже на 80) | Конфликт размещения отмечен, дан вариант для отдельного прокси и условный обход. |

Дополнения в README, отсутствующие в исходных командах: проверка перед записью, безопасное сохранение iptables, диагностика, согласованная DNS-конфигурация, шаблоны Samba, исправленный Docker YAML и адаптация IP модулей. Команды не прогонялись на реальных VM; используй `?`, `--help`, проверки сервисов и фактическое задание.

### Что класть в отчет

Сразу после настройки сохраняй скриншоты или выводы команд с именем машины, не оставляй на последний момент. По практикуму предусмотрены отчеты с таблицами и схемами, точный формат и количество — из задания. Минимальный шаблон каждого пункта:

```text
Пункт задания: _______________________
Машина: ______________________________
Что настроено: _______________________
Файл или команды: ____________________
Проверка (вывод / скриншот): __________
Результат: ___________________________
```

Сохрани таблицу IP с адресами сети, масками, шлюзами и назначением интерфейсов; схему VLAN/GRE; подтверждения OSPF/NAT/DHCP/SSH/DNS; для второго модуля — RAID/NFS, NTP, Ansible pong, контейнеры, страницы веб-сервисов и браузер. Не публикуй учебные пароли в открытом репозитории.

### Где искать в оригиналах

- `Разбор ДЭ 1 модуль.docx`, страницы 1–45: ISP, HQ-RTR, BR-RTR, HQ-SW, HQ-SRV, HQ-CLI, BR-CLI, BR-SRV, BR-FW; адреса и GUI Ideco извлечены в том числе из скриншотов.
- `Demo_Exam_090206_SysNet_Admin.pdf`, печатные стр. 12–66 (страницы файла 13–67): требования и настройка модуля 1. Базовые устройства 16–24, ISP 25–32, пользователи 33–37, VLAN 38–44, SSH 45–46, GRE 47–49, OSPF 50–52, NAT 53–54, DHCP 55–58, DNS 59–64, время 65–66.
- Там же, печатные стр. 67–91 (страницы файла 68–92): модуль 2. Требования 68–70, RAID/NFS 71–75, Chrony 76–77, Ansible 78–79, Docker 80–82, NAT 83, Moodle 84–87, nginx 88–90, браузер 91.
- Остальная часть PDF (с печатной стр. 92) посвящена подготовке инфраструктуры, гипервизорам и приложениям; это не пошаговые задания двух модулей на уже выданном стенде, поэтому не включена полностью.

**Порядок тренировки:** один раз собрать стенд с нуля по README; второй раз выполнить только по таблице адресов и заголовкам; третий раз проверять себя командами `show`, `ip`, `ping`, `host` и `systemctl`, не подсматривая каждый шаг. Цель — понимать, почему пакет дошел или не дошел, а не заучить все команды подряд.
