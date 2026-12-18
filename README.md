# Демоэкзамен 09.02.06 — команды для копирования


## Как копировать

- Открывай README в Markdown-просмотрщике (например GitHub). В просмотрщиках с поддержкой копирования у каждого блока будет соответствующая кнопка.
- Копируй **один блок за раз**, дождись завершения и переходи к следующему.
- Блоки `bash` — в терминал Linux; команды EcoRouter — в консоль маршрутизатора; `sql` — в MariaDB; блоки с настройками — в указанный файл.
- Если блок открывает редактор, вставь содержимое следующего блока в редактор, сохрани и выйди. Не вставляй весь README в терминал.

## Содержание

**Модуль 1:** [ISP](#isp) · [HQ-RTR](#hq-rtr) · [BR-RTR](#br-rtr) · [HQ-SW](#hq-sw) · [HQ-SRV](#hq-srv) · [HQ-CLI](#hq-cli) · [BR-CLI](#br-cli) · [BR-FW](#br-fw) · [BR-SRV](#br-srv)

**Модуль 2:** [ISP](#isp2) · [HQ-RTR](#hq-rtr2) · [BR-RTR](#br-rtr2) · [HQ-SRV](#hq-srv2) · [HQ-CLI](#hq-cli2) · [BR-SRV](#br-srv2) · [nginx](#proxy)

## 0. Перед началом

**Порядок:** ISP → HQ-RTR → BR-RTR → HQ-SW → HQ-SRV → HQ-CLI → BR-CLI → BR-FW → BR-SRV → общая проверка → модуль 2.

- Linux: `su -`; EcoRouter: `en`.
- В vim: `i`, ввод, Esc, `:wq`. Блоки конфигураций вставляй в файлы.
- Уже настроенные пункты пропускай. Проверяй интерфейсы: `ip a` / `show port brief`.
- На BR-RTR: если интерфейс называется `fw`, замени `br` на `fw` во всех командах.
- Параметры и пароли — для учебного стенда.

| Устройство | Интерфейс | IP | Шлюз |
|---|---|---|---|
| ISP | ens3 | DHCP | DHCP |
| ISP | ens4 | 172.16.1.1/28 | — |
| ISP | ens5 | 172.16.2.1/28 | — |
| HQ-RTR | isp (ge0) | 172.16.1.2/28 | 172.16.1.1 |
| HQ-RTR | vl100 (ge1) | 10.10.100.1/27 | — |
| HQ-RTR | vl200 (ge1) | 10.10.200.1/28 | — |
| HQ-RTR | vl999 (ge1) | 10.10.30.1/29 | — |
| HQ-RTR | tunnel.0 | 10.10.10.1/30 | — |
| BR-RTR | isp (ge0) | 172.16.2.2/28 | 172.16.2.1 |
| BR-RTR | br (ge1) | 10.20.10.1/30 | — |
| BR-RTR | tunnel.0 | 10.10.10.2/30 | — |
| BR-FW | oif0 | 10.20.10.2/30 | 10.20.10.1 |
| BR-FW | iif0 | 10.20.20.1/28 | — |
| BR-FW | iif1 | 10.20.30.1/29 | — |
| HQ-SRV | ens3 | 10.10.100.2/27 | 10.10.100.1 |
| HQ-CLI | ens3 | DHCP (пример 10.10.200.2/28) | 10.10.200.1 |
| BR-SRV | ens3 | 10.20.20.2/28 | 10.20.20.1 |
| BR-CLI | ens3 | 10.20.30.2/29 | 10.20.30.1 |

DNS: `10.10.100.2`, домен `au-team.irpo`. Если IP в твоём задании отличаются — используй свои.

# МОДУЛЬ 1

<a id="isp"></a>
## 1. ISP

### 1.1 Имя и время

```bash
su -
```

После входа в root:

```bash
hostnamectl set-hostname isp.au-team.irpo
timedatectl set-timezone Europe/Moscow
ip a
```

### 1.2 ens3 — Интернет по DHCP

```bash
vim /etc/net/ifaces/ens3/options
```

Выставь (остальные нужные строки оставь):

```ini
TYPE=eth
BOOTPROTO=dhcp
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
```

### 1.3 ens4 и ens5 — в офисы

Если адресов ещё нет:

```bash
mkdir -p /etc/net/ifaces/ens4 /etc/net/ifaces/ens5
if [ -f /etc/net/ifaces/ens4/options ]; then cp -an /etc/net/ifaces/ens4/options /etc/net/ifaces/ens4/options.bak; fi
cat > /etc/net/ifaces/ens4/options <<'EOF'
TYPE=eth
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
EOF
```

```bash
cp /etc/net/ifaces/ens4/options /etc/net/ifaces/ens5/options
echo '172.16.1.1/28' > /etc/net/ifaces/ens4/ipv4address
echo '172.16.2.1/28' > /etc/net/ifaces/ens5/ipv4address
systemctl restart network
ip a
ip r
```

### 1.4 IP forwarding и NAT

```bash
vim /etc/net/sysctl.conf
```

Найди и установи:

```ini
net.ipv4.ip_forward = 1
```

```bash
sysctl -w net.ipv4.ip_forward=1
apt-get update
apt-get install -y iptables
iptables -t nat -C POSTROUTING -o ens3 -j MASQUERADE || iptables -t nat -A POSTROUTING -o ens3 -j MASQUERADE
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables
```

### 1.5 Проверка

```bash
hostname
ip a
ip r
sysctl net.ipv4.ip_forward
iptables -t nat -L -nv
ping -c 3 77.88.8.8
```

Должны быть адреса ens4/ens5, внешний default route, forwarding=1 и MASQUERADE.

<a id="hq-rtr"></a>
## 2. HQ-RTR

### 2.1 Имя, домен, время

```text
en
conf t
hostname HQ-RTR
ip domain-name au-team.irpo
ntp timezone utc+3
end
write memory
show ip interface brief
```

### 2.2 IP (если ещё не настроено)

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

### 2.3 Привязка портов

```text
conf t
port ge0
service-instance isp/ge0
encapsulation untagged
connect ip interface isp
exit
exit
port ge1
service-instance vl100/ge1
encapsulation dot1q 100
rewrite pop 1
connect ip interface vl100
exit
service-instance vl200/ge1
encapsulation dot1q 200
rewrite pop 1
connect ip interface vl200
exit
service-instance vl999/ge1
encapsulation dot1q 999
rewrite pop 1
connect ip interface vl999
end
write memory
```

### 2.4 Шлюз

```text
conf t
ip route 0.0.0.0 0.0.0.0 172.16.1.1
end
write memory
ping 172.16.1.1
```

### 2.5 Пользователь (если отсутствует)

```text
conf t
username net_admin
password P@ssw0rd
role admin
end
write memory
```

### 2.6 GRE

```text
conf t
interface tunnel.0
ip address 10.10.10.1/30
ip tunnel 172.16.1.2 172.16.2.2 mode gre
end
write memory
```

### 2.7 OSPF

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

### 2.8 NAT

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

### 2.9 DHCP

Проверь `show dhcp-server 1 detailed`. Если уже есть рабочий пул, не создавай повторно.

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

### 2.10 Проверка

```text
show ip interface brief
show users localdb
show ip route
show interface tunnel.0
show ip ospf neighbor
show ip nat translations
show dhcp-server 1 detailed
```

GRE и OSPF заработают после настройки BR-RTR. DHCP проверяй после подключения HQ-CLI.

<a id="br-rtr"></a>
## 3. BR-RTR

### 3.1 Имя, домен, время

```text
en
conf t
hostname BR-RTR
ip domain-name au-team.irpo
ntp timezone utc+3
end
write memory
show ip interface brief
```

### 3.2 IP (если не настроено)

```text
conf t
interface isp
ip address 172.16.2.2/28
exit
interface br
ip address 10.20.10.1/30
end
write memory
```

### 3.3 Порты

```text
conf t
port ge0
service-instance isp/ge0
encapsulation untagged
connect ip interface isp
exit
exit
port ge1
service-instance br/ge1
encapsulation untagged
connect ip interface br
end
write memory
```

### 3.4 Шлюз

```text
conf t
ip route 0.0.0.0 0.0.0.0 172.16.2.1
end
write memory
ping 172.16.2.1
ping 172.16.1.2
```

### 3.5 Пользователь (если отсутствует)

```text
conf t
username net_admin
password P@ssw0rd
role admin
end
write memory
```

### 3.6 GRE

```text
conf t
interface tunnel.0
ip address 10.10.10.2/30
ip tunnel 172.16.2.2 172.16.1.2 mode gre
end
write memory
ping 10.10.10.1
```

### 3.7 OSPF

```text
conf t
router ospf 0
network 10.20.10.0/30 area 0
network 10.10.10.0/30 area 0
passive-interface default
no passive-interface tunnel.0
no passive-interface br
area 0 authentication
exit
interface tunnel.0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
exit
interface br
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
end
write memory
```

### 3.8 NAT

```text
conf t
interface isp
ip nat outside
exit
interface br
ip nat inside
exit
ip nat pool BR 10.0.0.1-10.254.254.254
ip nat source dynamic inside-to-outside pool BR overload interface isp
end
write memory
```

### 3.9 Проверка

```text
show ip interface brief
show users localdb
show ip route
show interface tunnel.0
show ip ospf neighbor
show ip route ospf
show ip nat translations
```

На двух RTR должен появиться сосед OSPF FULL по GRE. Сосед FW появится после его настройки.

<a id="hq-sw"></a>
## 4. HQ-SW

### 4.1 Имя и время

```bash
su -
```

После входа в root:

```bash
hostnamectl set-hostname hq-sw.au-team.irpo
timedatectl set-timezone Europe/Moscow
ovs-vsctl show
```

### 4.2 VLAN (если уже есть правильный мост — пропусти)

ens3 — к RTR, ens4 — к SRV, ens5 — к CLI.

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

Если мост имеет другое имя, используй его. IP на MGMT — по заданию.

<a id="hq-srv"></a>
## 5. HQ-SRV

### 5.1 Имя и IP

```bash
su -
```

После входа в root:

```bash
hostnamectl set-hostname hq-srv.au-team.irpo
timedatectl set-timezone Europe/Moscow
ip a
mkdir -p /etc/net/ifaces/ens3
if [ -f /etc/net/ifaces/ens3/options ]; then cp -an /etc/net/ifaces/ens3/options /etc/net/ifaces/ens3/options.bak; fi
cat > /etc/net/ifaces/ens3/options <<'EOF'
TYPE=eth
CONFIG_WIRELESS=no
BOOTPROTO=static
SYSTEMD_BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
EOF
```

```bash
echo '10.10.100.2/27' > /etc/net/ifaces/ens3/ipv4address
echo 'default via 10.10.100.1' > /etc/net/ifaces/ens3/ipv4route
printf 'search au-team.irpo\nnameserver 77.88.8.8\n' > /etc/net/ifaces/ens3/resolv.conf
systemctl restart network
ip a
ip r
ping -c 3 10.10.100.1
ping -c 3 77.88.8.8
```

### 5.2 Пользователь sshuser

```bash
id sshuser
```

Если нет:

```bash
useradd -m -u 1010 sshuser
passwd sshuser
```

Пароль дважды: `P@ssw0rd`.

```bash
usermod -aG wheel sshuser
visudo
```

Добавь одну строку:

```sudoers
sshuser ALL=(ALL:ALL) NOPASSWD: ALL
```

```bash
visudo -c
```

```bash
su - sshuser
```

Под пользователем sshuser:

```bash
sudo -n id
exit
```

### 5.3 SSH

```bash
vim /etc/openssh/sshd_config
```

Найди параметры и замени (не оставляй дубли):

```text
Port 2024
AllowUsers sshuser
MaxAuthTries 2
PasswordAuthentication yes
Banner /etc/openssh/banner
```

```bash
echo 'Authorized access only' > /etc/openssh/banner
sshd -t
systemctl enable --now sshd
systemctl restart sshd
ss -lntp | grep ':2024'
```

### 5.4 DNS (BIND)

```bash
apt-get update
apt-get install -y bind bind-utils
vim /etc/bind/options.conf
```

В существующем блоке options выставь:

```text
listen-on { 127.0.0.1; 10.10.100.2; };
listen-on-v6 { none; };
forwarders { 77.88.8.8; };
allow-query { any; };
recursion yes;
allow-recursion { 127.0.0.1; 10.10.0.0/16; 10.20.0.0/16; 172.16.1.0/28; 172.16.2.0/28; };
```

```bash
vim /etc/bind/rfc1912.conf
```

Добавь зоны (если уже есть, отредактируй их):

```text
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

```bash
if [ -f /etc/bind/zone/au-team.irpo.zone ]; then cp -an /etc/bind/zone/au-team.irpo.zone /etc/bind/zone/au-team.irpo.zone.bak; fi
cat > /etc/bind/zone/au-team.irpo.zone <<'EOF'
$TTL 86400
@ IN SOA hq-srv.au-team.irpo. root.au-team.irpo. (
    2026121801 3600 1800 604800 86400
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
EOF
```

```bash
if [ -f /etc/bind/zone/10.10.in-addr.arpa ]; then cp -an /etc/bind/zone/10.10.in-addr.arpa /etc/bind/zone/10.10.in-addr.arpa.bak; fi
cat > /etc/bind/zone/10.10.in-addr.arpa <<'EOF'
$TTL 86400
@ IN SOA hq-srv.au-team.irpo. root.au-team.irpo. (
    2026121801 3600 1800 604800 86400
)
@       IN NS  hq-srv.au-team.irpo.
1.100   IN PTR hq-rtr.au-team.irpo.
2.100   IN PTR hq-srv.au-team.irpo.
2.200   IN PTR hq-cli.au-team.irpo.
EOF
```

Если DHCP выдаст HQ-CLI другой адрес, исправь A и PTR, увеличь serial. Если нужен PTR WAN HQ-RTR, создай отдельную обратную зону `1.16.172.in-addr.arpa` с записью `2 IN PTR hq-rtr.au-team.irpo.`.

```bash
chgrp named /etc/bind/zone/au-team.irpo.zone /etc/bind/zone/10.10.in-addr.arpa
named-checkconf
named-checkconf -z
systemctl enable --now bind
systemctl restart bind
systemctl status bind
```

Только после успешного запуска:

```bash
printf 'search au-team.irpo\nnameserver 127.0.0.1\n' > /etc/net/ifaces/ens3/resolv.conf
systemctl restart network
host hq-srv.au-team.irpo
host 10.10.100.2
host ya.ru
```

<a id="hq-cli"></a>
## 6. HQ-CLI

### 6.1 Имя и время

```bash
su -
```

После входа в root:

```bash
hostnamectl set-hostname hq-cli.au-team.irpo
timedatectl set-timezone Europe/Moscow
ip a
ip r
cat /etc/resolv.conf
```

### 6.2 DHCP через графический интерфейс

1. ПКМ по значку сети → Параметры подключений.
2. Открой проводное подключение (ens3).
3. IPv4 → «Автоматически (DHCP)».
4. Сохранить, переподключить сеть.

### 6.3 Проверка

```bash
ip a
ip r
cat /etc/resolv.conf
ping -c 3 10.10.200.1
ping -c 3 10.10.100.2
ping -c 3 77.88.8.8
ping -c 3 ya.ru
ssh -p 2024 sshuser@10.10.100.2
```

IP должен быть 10.10.200.2–14, DNS 10.10.100.2. Пароль SSH: `P@ssw0rd`; после проверки `exit`.

<a id="br-cli"></a>
## 7. BR-CLI

### 7.1 Имя и время

```bash
su -
```

После входа в root:

```bash
hostnamectl set-hostname br-cli.au-team.irpo
timedatectl set-timezone Europe/Moscow
```

### 7.2 IP через графический интерфейс

1. ПКМ по значку сети → Параметры подключений.
2. Проводное подключение → Ethernet → ens3.
3. IPv4 → «Вручную» → Добавить.
4. IP: `10.20.30.2`.
5. Маска: `29` (255.255.255.248).
6. Шлюз: `10.20.30.1`.
7. DNS: `10.10.100.2`.
8. Сохранить, переподключиться.

### 7.3 Проверка

```bash
ip a
ip r
ping -c 3 10.20.30.1
```

Теперь в браузере открой `https://10.20.30.1:8443` — настройка FW ниже.

<a id="br-fw"></a>
## 8. BR-FW (Ideco)

### 8.1 Вход и адреса

На BR-CLI в браузере: `https://10.20.30.1:8443`.

Логин `Admin`, пароль `IdecoP@ssw0rd` (если не изменены). Принять самоподписанный сертификат учебного FW.

Проверь интерфейсы:

- oif0 (Leth2) — 10.20.10.2/30
- iif0 (Leth3) — 10.20.20.1/28
- iif1 (Leth4) — 10.20.30.1/29

Шлюз: 10.20.10.1. Если доступна Linux-консоль FW:

```bash
hostnamectl set-hostname br-fw.au-team.irpo
timedatectl set-timezone Europe/Moscow
```

Иначе настрой имя и часовой пояс в Ideco.

### 8.2 OSPF

1. Маршрутизация → OSPF → включить.
2. Router ID: `10.20.30.1` (пример).
3. Аутентификация соседей → MD5.
4. Key ID: `1`, пароль `P@ssw0rd` → сохранить.
5. Локальные интерфейсы → Добавить.
6. Интерфейс oif0 (к BR-RTR), Area 0, Normal, стоимость 1.
7. Убедись, что в OSPF объявлены обе локальные сети 10.20.20.0/28 и 10.20.30.0/29. Если нужно, добавь их пассивно.
8. Проверь маршрут по умолчанию через 10.20.10.1 и разрешения FW для нужного трафика HQ ↔ BR и Интернета. Не включай лишний NAT между офисами.

### 8.3 Проверка

На BR-RTR:

```text
show ip ospf neighbor
show ip route ospf
```

На BR-CLI:

```bash
ping -c 3 10.20.10.1
ping -c 3 10.10.100.2
ping -c 3 ya.ru
```

<a id="br-srv"></a>
## 9. BR-SRV

### 9.1 Имя и IP

```bash
su -
```

После входа в root:

```bash
hostnamectl set-hostname br-srv.au-team.irpo
timedatectl set-timezone Europe/Moscow
ip a
mkdir -p /etc/net/ifaces/ens3
if [ -f /etc/net/ifaces/ens3/options ]; then cp -an /etc/net/ifaces/ens3/options /etc/net/ifaces/ens3/options.bak; fi
cat > /etc/net/ifaces/ens3/options <<'EOF'
TYPE=eth
CONFIG_WIRELESS=no
BOOTPROTO=static
SYSTEMD_BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
EOF
```

```bash
echo '10.20.20.2/28' > /etc/net/ifaces/ens3/ipv4address
echo 'default via 10.20.20.1' > /etc/net/ifaces/ens3/ipv4route
printf 'search au-team.irpo\nnameserver 10.10.100.2\n' > /etc/net/ifaces/ens3/resolv.conf
systemctl restart network
ip a
ip r
ping -c 3 10.20.20.1
ping -c 3 10.10.100.2
```

### 9.2 Пользователь sshuser

```bash
id sshuser
```

Если нет:

```bash
useradd -m -u 1010 sshuser
passwd sshuser
```

Пароль дважды: `P@ssw0rd`.

```bash
usermod -aG wheel sshuser
visudo
```

Добавить:

```sudoers
sshuser ALL=(ALL:ALL) NOPASSWD: ALL
```

```bash
visudo -c
```

```bash
su - sshuser
```

Под пользователем sshuser:

```bash
sudo -n id
exit
```

### 9.3 SSH

```bash
vim /etc/openssh/sshd_config
```

Выставить:

```text
Port 2024
AllowUsers sshuser
MaxAuthTries 2
PasswordAuthentication yes
Banner /etc/openssh/banner
```

```bash
echo 'Authorized access only' > /etc/openssh/banner
sshd -t
systemctl enable --now sshd
systemctl restart sshd
ss -lntp | grep ':2024'
```

### 9.4 Проверка

```bash
ping -c 3 10.10.100.2
ping -c 3 hq-srv.au-team.irpo
ping -c 3 ya.ru
```

## 10. Проверка модуля 1

На HQ-CLI:

```bash
ping -c 3 10.20.20.2
ping -c 3 br-srv.au-team.irpo
ssh -p 2024 sshuser@10.20.20.2
```

На обоих RTR:

```text
show ip ospf neighbor
show ip route ospf
show ip nat translations
write memory
```

Сохрани для отчёта скриншоты IP, DHCP, VLAN, GRE/OSPF, NAT, SSH и DNS. Если что-то не работает, сначала пингуй свой шлюз, потом другой роутер, потом удалённый сервер, только затем доменное имя.

# МОДУЛЬ 2

Выполняй только после рабочей сети модуля 1. В PDF требования и примеры местами отличаются: спорные пункты помечены отдельно.

<a id="isp2"></a>
## 11. ISP — сервер времени

В подробном примере PDF сервер времени — ISP, в формулировке задания — HQ-RTR. Если требуют именно HQ-RTR, проверь поддержку NTP-сервера в EcoRouter; chrony на его CLI не устанавливается.

### 11.1 ISP

```bash
su -
```

После входа в root:

```bash
apt-get install -y chrony
vim /etc/chrony.conf
```

Добавить:

```text
local stratum 5
allow 172.16.1.0/28
allow 172.16.2.0/28
allow 10.10.0.0/16
allow 10.20.0.0/16
```

Для автономного сервера stratum 5 закомментировать внешние server/pool.

```bash
systemctl enable --now chronyd
systemctl restart chronyd
chronyc tracking
```

<a id="hq-rtr2"></a>
## 12. HQ-RTR — NTP и проброс SSH

```text
en
conf t
ntp server 172.16.1.1
ip nat source static tcp 10.10.100.2 2024 172.16.1.2 2024
end
write memory
show ip nat translations
```

<a id="br-rtr2"></a>
## 13. BR-RTR — NTP и проброс SSH/Wiki

```text
en
conf t
ntp server 172.16.2.1
ip nat source static tcp 10.20.20.2 2024 172.16.2.2 2024
ip nat source static tcp 10.20.20.2 8080 172.16.2.2 80
end
write memory
show ip nat translations
```

Последняя строка NAT — если требуется проброс внешнего порта 80 на внутренний 8080. Проверь разрешения FW. Wiki заработает после Docker.

<a id="hq-srv2"></a>
## 14. HQ-SRV — NTP, RAID5, NFS, Moodle

### 14.1 NTP

```bash
su -
```

После входа в root:

```bash
apt-get install -y chrony
vim /etc/chrony.conf
```

Указать источник (если нужен один — закомментировать остальные server/pool):

```text
server 172.16.1.1 iburst
```

```bash
systemctl enable --now chronyd
systemctl restart chronyd
chronyc sources -v
```

### 14.2 RAID5

**Внимание: команды создания RAID и форматирования стирают данные. Сначала убедись, что sdb, sdc, sdd — именно три пустых дополнительных диска по 1 ГБ. Не трогай системный диск. Если массив уже есть — не создавай заново.**

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
cat /proc/mdstat
apt-get install -y mdadm
mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd
mdadm --detail /dev/md0
```

Если заданием требуется раздел, создай его:

```bash
fdisk /dev/md0
```

Введи `n`, прими параметры по умолчанию, затем `w`. Форматируй **только** созданный раздел:

```bash
mkfs.ext4 /dev/md0p1
blkid /dev/md0p1
```

Если отдельный раздел не требуется, вместо этих команд используй `mkfs.ext4 /dev/md0` и `blkid /dev/md0`.

```bash
mkdir -p /raid5
vim /etc/mdadm.conf
```

Добавить при отсутствии:

```text
DEVICE partitions
```

```bash
mdadm --detail --scan
```

Скопируй строку ARRAY в /etc/mdadm.conf (без дублей). Если версия ОС использует /etc/mdadm/mdadm.conf, проверь и этот путь.

```bash
vim /etc/fstab
```

Добавь, подставив UUID из blkid:

```fstab
UUID=<UUID_ИЗ_BLKID> /raid5 ext4 defaults 0 2
```

```bash
mount -a
findmnt /raid5
df -h /raid5
```

### 14.3 NFS

Только после успешного монтирования RAID:

```bash
apt-get install -y nfs-server nfs-utils
mkdir -p /raid5/nfs
chmod 777 /raid5/nfs
vim /etc/exports
```

Добавить:

```text
/raid5/nfs 10.10.200.0/28(rw,sync,no_subtree_check,no_root_squash)
```

777 и no_root_squash — только для изолированного учебного стенда.

```bash
systemctl enable --now nfs-server
exportfs -rav
exportfs -v
```

### 14.4 Moodle: установка пакетов

```bash
apt-get update
apt-get install -y apache2 php8.2 apache2-mods apache2-mod_php8.2 php8.2-libs mariadb-server php8.2-opcache php8.2-curl php8.2-gd php8.2-intl php8.2-mysqlnd-mysqli php8.2-xmlrpc php8.2-zip php8.2-soap php8.2-mbstring php8.2-xmlreader php8.2-fileinfo php8.2-sodium
systemctl enable --now httpd2 mariadb
mariadb -u root
```

В консоли MariaDB:

```sql
CREATE DATABASE moodledb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'moodle'@'localhost' IDENTIFIED BY 'P@ssw0rd';
GRANT ALL PRIVILEGES ON moodledb.* TO 'moodle'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 14.5 Moodle: файлы и Apache

```bash
cd /tmp
wget https://download.moodle.org/download.php/direct/stable405/moodle-latest-405.tgz
tar -xf moodle-latest-405.tgz
mv moodle /var/www/html/
mkdir -p /var/www/moodledata
chown -R apache2:apache2 /var/www/html/moodle /var/www/moodledata
vim /etc/httpd2/conf/sites-available/default.conf
```

Выставь DocumentRoot и соответствующий Directory (остальное сохрани):

```apache
DocumentRoot /var/www/html/moodle
<Directory /var/www/html/moodle>
    Require all granted
    AllowOverride All
</Directory>
```

```bash
vim /etc/php/8.2/apache2-mod_php/php.ini
```

Установить:

```ini
max_input_vars = 5000
```

```bash
systemctl restart httpd2
systemctl status httpd2 mariadb
curl -I http://127.0.0.1/
```

На HQ-CLI открыть `http://10.10.100.2/install.php`.

1. Каталог данных: /var/www/moodledata.
2. База: MariaDB, localhost, moodledb.
3. Пользователь: moodle; пароль: P@ssw0rd.
4. Администратор Moodle: admin; пароль: P@ssw0rd.
5. Имя сайта — номер рабочего места.

Если инсталлятор требует, в config.php выстави `$CFG->dbtype = 'mariadb';`.

<a id="hq-cli2"></a>
## 15. HQ-CLI — NTP, NFS, браузер и SSH для Ansible

### 15.1 NTP

```bash
su -
```

После входа в root:

```bash
apt-get install -y chrony
vim /etc/chrony.conf
```

Указать:

```text
server 172.16.1.1 iburst
```

```bash
systemctl enable --now chronyd
systemctl restart chronyd
chronyc sources -v
```

### 15.2 NFS

```bash
apt-get install -y nfs-utils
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
touch /mnt/nfs/test.txt
ls -l /mnt/nfs
```

На HQ-SRV:

```bash
ls -l /raid5/nfs
```

### 15.3 Браузер

```bash
apt-get install -y yandex-browser-stable
```

В задании может требоваться корпоративная редакция — используй предоставленный пакет, если он отличается.

### 15.4 SSH для Ansible (если ещё отсутствует)

Ansible должен иметь возможность войти на HQ-CLI. Если в задании нет другого пользователя, создай sshuser:

```bash
id sshuser
```

Если нет:

```bash
useradd -m -u 1010 sshuser
passwd sshuser
```

Пароль: P@ssw0rd.

```bash
vim /etc/openssh/sshd_config
```

Выставить:

```text
Port 2024
AllowUsers sshuser
PasswordAuthentication yes
```

```bash
sshd -t
systemctl enable --now sshd
systemctl restart sshd
python3 --version
```

<a id="br-srv2"></a>
## 16. BR-SRV — NTP, Ansible, Docker, Samba

### 16.1 NTP

```bash
su -
```

После входа в root:

```bash
apt-get install -y chrony
vim /etc/chrony.conf
```

Указать:

```text
server 172.16.2.1 iburst
```

```bash
systemctl enable --now chronyd
systemctl restart chronyd
chronyc sources -v
```

### 16.2 Ansible

```bash
apt-get update
apt-get install -y ansible sshpass
mkdir -p /etc/ansible
ssh -p 2024 sshuser@10.10.100.2
```

Прими проверенный ключ сервера, введи пароль и выйди командой exit. Повтори для HQ-CLI:

```bash
ssh -p 2024 sshuser@10.10.200.2
```

После выхода:

```bash
if [ -f /etc/ansible/hosts ]; then cp -an /etc/ansible/hosts /etc/ansible/hosts.bak; fi
cat > /etc/ansible/hosts <<'EOF'
[hq_linux]
hq-srv ansible_host=10.10.100.2
hq-cli ansible_host=10.10.200.2

[hq_linux:vars]
ansible_user=sshuser
ansible_port=2024
ansible_python_interpreter=/usr/bin/python3
EOF
```

```bash
if [ -f /etc/ansible/ansible.cfg ]; then cp -an /etc/ansible/ansible.cfg /etc/ansible/ansible.cfg.bak; fi
cat > /etc/ansible/ansible.cfg <<'EOF'
[defaults]
inventory = /etc/ansible/hosts
interpreter_python = auto_silent
EOF
```

```bash
cd /etc/ansible
ansible all -m ping --ask-pass
```

Ожидается pong. Если нужен вход без пароля, на BR-SRV:

```bash
ssh-keygen -t ed25519
ssh-copy-id -p 2024 sshuser@10.10.100.2
ssh-copy-id -p 2024 sshuser@10.10.200.2
ansible all -m ping
```

Для EcoRouter нужен отдельный сетевой модуль, в исходниках он не указан.

### 16.3 Docker и Wiki

```bash
apt-get install -y docker-engine docker-compose
systemctl enable --now docker
cd /root
if [ -f /root/wiki.yml ]; then cp -an /root/wiki.yml /root/wiki.yml.bak; fi
cat > /root/wiki.yml <<'EOF'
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
      # - /root/LocalSettings.php:/var/www/html/LocalSettings.php:ro
volumes:
  mariadb_data:
  wiki_images:
EOF
```

```bash
docker compose -f wiki.yml config
docker compose -f wiki.yml up -d
docker compose -f wiki.yml ps
```

Если команда docker compose не найдена, используй docker-compose.

На HQ-CLI открыть `http://10.20.20.2:8080`.

1. Тип MySQL/MariaDB.
2. Сервер БД: mariadb.
3. База: mediawiki.
4. Пользователь: wiki.
5. Пароль: WikiP@ssw0rd.
6. Заверши установку и скачай LocalSettings.php.
7. Из каталога загрузок HQ-CLI передай файл:

```bash
scp -P 2024 LocalSettings.php sshuser@10.20.20.2:/home/sshuser/
```

На BR-SRV:

```bash
cp /home/sshuser/LocalSettings.php /root/LocalSettings.php
cd /root
vim wiki.yml
```

Убери # в строке с LocalSettings.php, чтобы она выглядела так (отступ как у wiki_images):

```yaml
      - /root/LocalSettings.php:/var/www/html/LocalSettings.php:ro
```

```bash
docker compose -f wiki.yml up -d
docker compose -f wiki.yml ps
curl -I http://127.0.0.1:8080/
```

Проверь Wiki в браузере.

### 16.4 Samba AD — дополнительный пункт (неполный разбор в PDF)

Этот пункт в PDF указан без готовой инструкции. До настройки уточни AD-домен, пароли, формат users.csv, пакеты Samba и способ вступления клиента в домен на стенде. Не разворачивай DC повторно поверх существующего и не создавай конфликт DNS с HQ-SRV.

Шаблон на BR-SRV после установки пакета Samba AD DC:

```bash
samba-tool domain provision --interactive
```

Ввести параметры из задания, роль dc. Запустить службу AD DC своей версии Альт. После успешного запуска:

```bash
samba-tool group add hq
samba-tool user create user1hq
samba-tool user create user2hq
samba-tool user create user3hq
samba-tool user create user4hq
samba-tool user create user5hq
samba-tool group addmembers hq user1hq,user2hq,user3hq,user4hq,user5hq
samba-tool group listmembers hq
```

На HQ-CLI: настроить DNS для AD, синхронизировать время, выполнить вступление в домен штатным центром управления Альт, проверить вход доменного пользователя.

На HQ-CLI через visudo дать группе только указанные команды (имя группы и пути уточнить через id и command -v):

```sudoers
%hq ALL=(ALL) /bin/cat, /bin/grep, /usr/bin/id
```

Проверить sudo -l из-под пользователя группы. Не добавлять группу в wheel. Импорт /opt/users.csv — сначала выяснить столбцы файла; создать пользователей по полям через samba-tool user create. Файл CSV не предоставлен, поэтому универсальной команды импорта нет.

<a id="proxy"></a>
## 17. Обратный прокси nginx

В общем задании nginx требуется на HQ-RTR, но в примере он установлен на Linux. На EcoRouter обычные команды установки Linux не работают; определись с предусмотренным в задании Linux-узлом прокси.

### 17.1 Если есть отдельный Linux-прокси

```bash
apt-get install -y nginx
vim /etc/nginx/nginx.conf
```

Добавить два блока внутрь существующего http:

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

### 17.2 Если разрешено использовать HQ-SRV вместо HQ-RTR

Apache уже слушает 80. Для обоих блоков nginx поставь listen 8081; отключи другие nginx-блоки на 80, если они мешают Apache. На HQ-RTR:

```text
en
conf t
ip nat source static tcp 10.10.100.2 8081 172.16.1.2 80
end
write memory
```

Это условный обход, не полное выполнение требования nginx на HQ-RTR. Для внутренних клиентов может потребоваться hairpin NAT или другое согласованное размещение прокси.

### 17.3 Запуск и проверка

На Linux-прокси:

```bash
nginx -t
systemctl enable --now nginx
systemctl restart nginx
```

На HQ-SRV:

```bash
vim /var/www/html/moodle/config.php
```

Выставь (reverseproxy — если требуется для работы через прокси):

```php
$CFG->wwwroot = 'http://moodle.au-team.irpo';
$CFG->reverseproxy = true;
```

На BR-SRV:

```bash
vim /root/LocalSettings.php
```

Проверь значение:

```php
$wgServer = "http://wiki.au-team.irpo";
```

На HQ-CLI:

```bash
host moodle.au-team.irpo
host wiki.au-team.irpo
curl -I http://moodle.au-team.irpo/
curl -I http://wiki.au-team.irpo/
```

Открой оба сайта в браузере.

## 18. Финальная проверка

- [ ] Модуль 1: все IP, имена, VLAN, GRE/OSPF, NAT, DHCP, SSH, DNS, часовой пояс.
- [ ] Модуль 2: RAID и NFS после перезагрузки, NTP, Ansible pong, Wiki, Moodle, пробросы портов, nginx, браузер, Samba по заданию.
- [ ] На всех маршрутизаторах write memory.
- [ ] Скриншоты и отчёты сохранены.

**Источники:** два DOCX и практикум PDF (стр. 13–92 файла). Команды не тестировались на реальных ВМ. Samba, Ansible для EcoRouter и размещение nginx требуют уточнения по выданному заданию.
