# Сетевой стек

# Задание 1. Анализ состояний TCP-соединений
Запускаем сервер
```bash
root@hiplet-48656:~# python3 -m http.server 8080
Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
```

Посмотрим на все сокеты через `ss`:
```bash
root@hiplet-48656:~# ss -tanp | grep 8080
LISTEN     0      5            0.0.0.0:8080        0.0.0.0:*     users:(("python3",pid=312878,fd=3))                                                     
```

И ещё раз после `curl`'а:
```bash
root@hiplet-48656:~# ss -tanp | grep 8080
LISTEN    0      5            0.0.0.0:8080        0.0.0.0:*     users:(("python3",pid=312878,fd=3))                    
TIME-WAIT 0      0          127.0.0.1:8080      127.0.0.1:36110                                                  
```

Здесь появился клиентский сокет `curl`'а. После закрытия соединения сокет ещё какое-то время (обычно 60-120 сек.) существует в состоянии TIME-WAIT, его мы тут и видим. Это нужно, чтобы дошёл последний ACK-пакет, а также чтобы не возникло путаницы, если вдруг появился бы новый сокет на таком же порту (задержавшиеся пакеты могли бы уйти на него).

При большом числе TIME-WAIT сокетов, в теории, может исчерпываться лимит портов (~64к), также они потребляют память, хоть и небольшую. 

Можно выставить параметр `net.ipv4.tcp_tw_reuse = 1`, тогда при исчерпании свободных портов будут переиспользоваться TIME-WAIT сокеты. При большом числе исходящих соединений это может повысить производительность.

# Задание 2. Динамическая маршрутизация с BIRD

Создаём dummy-интерфейс
```bash
root@hiplet-48656:~# ip link add service_0 type dummy
root@hiplet-48656:~# ip link set service_0 up
root@hiplet-48656:~# ip addr add 192.168.14.88/32 dev service_0
root@hiplet-48656:~# ip addr show service_0
3: service_0: <BROADCAST,NOARP,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 9a:7f:97:49:d1:7b brd ff:ff:ff:ff:ff:ff
    inet 192.168.14.88/32 scope global service_0
       valid_lft forever preferred_lft forever
    inet6 fe80::987f:97ff:fe49:d17b/64 scope link 
       valid_lft forever preferred_lft forever
root@hiplet-48656:~# 
```

Настроим bird конфиг (для интерфесов с именем `service_*` и маской `/32`):
```nginx
log syslog all;
debug protocols all;

router id 46.20.106.186;

protocol kernel {
    scan time 20;
    ipv4 {
        import all;
        export all;
    };
}

protocol device {
    scan time 10;
}

protocol direct {
    ipv4;
    interface "service_*";
}

filter rip_export {
    if net ~ 192.168.14.0/24 && net.len = 32 then {
        if source = RTS_DEVICE then accept;
    }
    reject;
}

protocol rip {
    ipv4 {
        import all;
        export filter rip_export;
    };
    
    interface "ens3" {
        version 2;
        authentication none;
    };
}
```

Создадим ещё 3 интерфейса
```bash
root@hiplet-48656:~# sudo ip link add service_1 type dummy
root@hiplet-48656:~# sudo ip addr add 192.168.14.1/30 dev service_1
root@hiplet-48656:~# sudo ip link set service_1 up

root@hiplet-48656:~# sudo ip link add service_2 type dummy
root@hiplet-48656:~# sudo ip addr add 192.168.10.4/32 dev service_2
root@hiplet-48656:~# sudo ip link set service_2 up

root@hiplet-48656:~# udo ip link add srv_1 type dummy
root@hiplet-48656:~# sudo ip addr add 192.168.14.4/32 dev srv_1
root@hiplet-48656:~# sudo ip link set srv_1 up
```

```bash
root@hiplet-48656:~# ip addr show | grep -A 2 "service_\|srv_"
3: service_0: <BROADCAST,NOARP,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 9a:7f:97:49:d1:7b brd ff:ff:ff:ff:ff:ff
    inet 192.168.14.88/32 scope global service_0
       valid_lft forever preferred_lft forever
    inet6 fe80::987f:97ff:fe49:d17b/64 scope link 
--
7: service_1: <BROADCAST,NOARP,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 72:65:62:8b:85:c2 brd ff:ff:ff:ff:ff:ff
    inet 192.168.14.1/30 scope global service_1
       valid_lft forever preferred_lft forever
    inet6 fe80::7065:62ff:fe8b:85c2/64 scope link 
--
8: service_2: <BROADCAST,NOARP,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 76:19:66:51:92:ec brd ff:ff:ff:ff:ff:ff
    inet 192.168.10.4/32 scope global service_2
       valid_lft forever preferred_lft forever
    inet6 fe80::7419:66ff:fe51:92ec/64 scope link 
--
9: srv_1: <BROADCAST,NOARP,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether fe:5e:ed:cf:12:14 brd ff:ff:ff:ff:ff:ff
    inet 192.168.14.4/32 scope global srv_1
       valid_lft forever preferred_lft forever
    inet6 fe80::fc5e:edff:fecf:1214/64 scope link 
root@hiplet-48656:~# 
```

Запустим bird:
```bash
root@hiplet-48656:~# systemctl restart bird
root@hiplet-48656:~# systemctl status bird
● bird.service - BIRD Internet Routing Daemon
     Loaded: loaded (/usr/lib/systemd/system/bird.service; enabled; preset: enabled)
     Active: active (running) since Thu 2025-10-16 12:09:46 UTC; 3s ago
    Process: 314026 ExecStartPre=/usr/lib/bird/prepare-environment (code=exited, status=0/SUCCESS)
    Process: 314033 ExecStartPre=/usr/sbin/bird -p (code=exited, status=0/SUCCESS)
   Main PID: 314035 (bird)
      Tasks: 1 (limit: 1113)
     Memory: 1.0M (peak: 1.3M)
        CPU: 60ms
     CGroup: /system.slice/bird.service
             └─314035 /usr/sbin/bird -f -u bird -g bird

Oct 16 12:09:46 hiplet-48656 bird[314035]: kernel1: 46.20.106.0/24: ignored
Oct 16 12:09:46 hiplet-48656 bird[314035]: ...
Oct 16 12:09:46 hiplet-48656 bird[314035]: kernel1: 192.168.14.0/30: ignored
Oct 16 12:09:46 hiplet-48656 bird[314035]: kernel1: Pruning table master4
Oct 16 12:09:46 hiplet-48656 bird[314035]: kernel1: 192.168.14.0/30: installing
Oct 16 12:09:46 hiplet-48656 bird[314035]: kernel1: 192.168.14.88/32: installing
Oct 16 12:09:46 hiplet-48656 bird[314035]: kernel1: 192.168.10.4/32: installing
Oct 16 12:09:46 hiplet-48656 bird[314035]: rip1: Starting interface ens3
Oct 16 12:09:46 hiplet-48656 bird[314035]: rip1: Sending request via ens3
Oct 16 12:09:46 hiplet-48656 bird[314035]: rip1: Sending response via ens3
root@hiplet-48656:~# 
```

Посмотрим на экспортируемые маршруты:
```bash
root@hiplet-48656:~# birdc show route export rip1
BIRD 2.14 ready.
Table master4:
192.168.14.88/32     unicast [direct1 12:09:46.744] * (240)
        dev service_0
root@hiplet-48656:~# 
```

Через tcpdump увидим, что ожидаемо анонсируется только адрес `service_0`:
```bash
root@hiplet-48656:~# tcpdump -i ens3 -vvv -n udp port 520 -X
tcpdump: listening on ens3, link-type EN10MB (Ethernet), snapshot length 262144 bytes
12:11:04.529763 IP (tos 0xc0, ttl 1, id 63364, offset 0, flags [none], proto UDP (17), length 52)
    46.20.106.186.520 > 224.0.0.9.520: [bad udp cksum 0x7909 -> 0xb1c0!] 
        RIPv2, Response, length: 24, routes: 1 or less
          AFI IPv4,   192.168.14.88/32, tag 0x0000, metric: 1, next-hop: self
        0x0000:  0202 0000 0002 0000 c0a8 0e58 ffff ffff
        0x0010:  0000 0000 0000 0001
        0x0000:  45c0 0034 f784 0000 0111 489d 2e14 6aba  E..4......H...j.
        0x0010:  e000 0009 0208 0208 0020 7909 0202 0000  ..........y.....
        0x0020:  0002 0000 c0a8 0e58 ffff ffff 0000 0000  .......X........
        0x0030:  0000 0001                                ....

```

# Задание 3. Настройка фаервола/ Host Firewalling

Пропишем правило для iptables:
```bash
root@hiplet-48656:~# iptables -A INPUT -p tcp --dport 8080 -j DROP
```

Попробуем сделать `curl` (не работает):
```bash
root@hiplet-48656:~# curl http://localhost:8080
```

`tcpdump` в то же время выводит:
```bash
root@hiplet-48656:~# tcpdump -i lo -n tcp port 8080 -v
tcpdump: listening on lo, link-type EN10MB (Ethernet), snapshot length 262144 bytes
12:18:28.118606 IP6 (flowlabel 0x95aae, hlim 64, next-header TCP (6) payload length: 40) ::1.34146 > ::1.8080: Flags [S], cksum 0x0030 (incorrect -> 0x6482), seq 4120931640, win 33280, options [mss 65476,sackOK,TS val 2690957114 ecr 0,nop,wscale 7], length 0
12:18:28.118621 IP6 (flowlabel 0x2a7ec, hlim 64, next-header TCP (6) payload length: 20) ::1.8080 > ::1.34146: Flags [R.], cksum 0x001c (incorrect -> 0xa802), seq 0, ack 4120931641, win 0, length 0
12:18:28.118757 IP (tos 0x0, ttl 64, id 24802, offset 0, flags [DF], proto TCP (6), length 60)
    127.0.0.1.52580 > 127.0.0.1.8080: Flags [S], cksum 0xfe30 (incorrect -> 0xac0b), seq 2279962648, win 33280, options [mss 65495,sackOK,TS val 316744186 ecr 0,nop,wscale 7], length 0
12:18:29.160196 IP (tos 0x0, ttl 64, id 24803, offset 0, flags [DF], proto TCP (6), length 60)
    127.0.0.1.52580 > 127.0.0.1.8080: Flags [S], cksum 0xfe30 (incorrect -> 0xa7fa), seq 2279962648, win 33280, options [mss 65495,sackOK,TS val 316745227 ecr 0,nop,wscale 7], length 0
12:18:30.180790 IP (tos 0x0, ttl 64, id 24804, offset 0, flags [DF], proto TCP (6), length 60)
    127.0.0.1.52580 > 127.0.0.1.8080: Flags [S], cksum 0xfe30 (incorrect -> 0xa3fd), seq 2279962648, win 33280, options [mss 65495,sackOK,TS val 316746248 ecr 0,nop,wscale 7], length 0
12:18:31.204763 IP (tos 0x0, ttl 64, id 24805, offset 0, flags [DF], proto TCP (6), length 60)
    127.0.0.1.52580 > 127.0.0.1.8080: Flags [S], cksum 0xfe30 (incorrect -> 0x9ffd), seq 2279962648, win 33280, options [mss 65495,sackOK,TS val 316747272 ecr 0,nop,wscale 7], length 0
12:18:32.228764 IP (tos 0x0, ttl 64, id 24806, offset 0, flags [DF], proto TCP (6), length 60)
    127.0.0.1.52580 > 127.0.0.1.8080: Flags [S], cksum 0xfe30 (incorrect -> 0x9bfd), seq 2279962648, win 33280, options [mss 65495,sackOK,TS val 316748296 ecr 0,nop,wscale 7], length 0
12:18:33.254010 IP (tos 0x0, ttl 64, id 24807, offset 0, flags [DF], proto TCP (6), length 60)
    127.0.0.1.52580 > 127.0.0.1.8080: Flags [S], cksum 0xfe30 (incorrect -> 0x97fc), seq 2279962648, win 33280, options [mss 65495,sackOK,TS val 316749321 ecr 0,nop,wscale 7], length 0
12:18:35.300869 IP (tos 0x0, ttl 64, id 24808, offset 0, flags [DF], proto TCP (6), length 60)
    127.0.0.1.52580 > 127.0.0.1.8080: Flags [S], cksum 0xfe30 (incorrect -> 0x8ffd), seq 2279962648, win 33280, options [mss 65495,sackOK,TS val 316751368 ecr 0,nop,wscale 7], length 0
12:18:39.332803 IP (tos 0x0, ttl 64, id 24809, offset 0, flags [DF], proto TCP (6), length 60)
    127.0.0.1.52580 > 127.0.0.1.8080: Flags [S], cksum 0xfe30 (incorrect -> 0x803d), seq 2279962648, win 33280, options [mss 65495,sackOK,TS val 316755400 ecr 0,nop,wscale 7], length 0
12:18:47.652909 IP (tos 0x0, ttl 64, id 24810, offset 0, flags [DF], proto TCP (6), length 60)
    127.0.0.1.52580 > 127.0.0.1.8080: Flags [S], cksum 0xfe30 (incorrect -> 0x5fbd), seq 2279962648, win 33280, options [mss 65495,sackOK,TS val 316763720 ecr 0,nop,wscale 7], length 0
12:19:04.036839 IP (tos 0x0, ttl 64, id 24811, offset 0, flags [DF], proto TCP (6), length 60)
    127.0.0.1.52580 > 127.0.0.1.8080: Flags [S], cksum 0xfe30 (incorrect -> 0x1fbd), seq 2279962648, win 33280, options [mss 65495,sackOK,TS val 316780104 ecr 0,nop,wscale 7], length 0
12:19:36.292727 IP (tos 0x0, ttl 64, id 24812, offset 0, flags [DF], proto TCP (6), length 60)
    127.0.0.1.52580 > 127.0.0.1.8080: Flags [S], cksum 0xfe30 (incorrect -> 0xa1bc), seq 2279962648, win 33280, options [mss 65495,sackOK,TS val 316812360 ecr 0,nop,wscale 7], length 0
```

Клиент отправляет SYN пакеты (попытки установить соединение). От сервера нет ответа (пакеты отброшены firewall'ом). Клиент повторяет попытки (retransmission), пока `curl` в итоге выдаёт таймаут:

```bash
root@hiplet-48656:~# curl http://localhost:8080
curl: (28) Failed to connect to localhost port 8080 after 134222 ms: Couldn't connect to server
root@hiplet-48656:~# 
```

# Задание 4. Аппаратное ускорение сетевого трафика

Смотрим информацию об интерфейсе и драйвере:
```bash
root@hiplet-48656:~# ethtool ens3
Settings for ens3:
        Supported ports: [  ]
        Supported link modes:   Not reported
        Supported pause frame use: No
        Supports auto-negotiation: No
        Supported FEC modes: Not reported
        Advertised link modes:  Not reported
        Advertised pause frame use: No
        Advertised auto-negotiation: No
        Advertised FEC modes: Not reported
        Speed: Unknown!
        Duplex: Unknown! (255)
        Auto-negotiation: off
        Port: Other
        PHYAD: 0
        Transceiver: internal
        Link detected: yes
root@hiplet-48656:~# ethtool -i ens3
driver: virtio_net
version: 1.0.0
firmware-version: 
expansion-rom-version: 
bus-info: 0000:00:03.0
supports-statistics: yes
supports-test: no
supports-eeprom-access: no
supports-register-dump: no
supports-priv-flags: no
root@hiplet-48656:~# 
```

Смотрим включенные фичи:
```bash
root@hiplet-48656:~# ethtool -k ens3
Features for ens3:
rx-checksumming: on [fixed]
tx-checksumming: on
        tx-checksum-ipv4: off [fixed]
        tx-checksum-ip-generic: on
        tx-checksum-ipv6: off [fixed]
        tx-checksum-fcoe-crc: off [fixed]
        tx-checksum-sctp: off [fixed]
scatter-gather: on
        tx-scatter-gather: on
        tx-scatter-gather-fraglist: off [fixed]
tcp-segmentation-offload: on
        tx-tcp-segmentation: on
        tx-tcp-ecn-segmentation: on
        tx-tcp-mangleid-segmentation: off
        tx-tcp6-segmentation: on
generic-segmentation-offload: on
generic-receive-offload: on
large-receive-offload: off [fixed]
rx-vlan-offload: off [fixed]
tx-vlan-offload: off [fixed]
ntuple-filters: off [fixed]
receive-hashing: off [fixed]
highdma: on [fixed]
rx-vlan-filter: on [fixed]
vlan-challenged: off [fixed]
tx-lockless: off [fixed]
netns-local: off [fixed]
tx-gso-robust: on [fixed]
tx-fcoe-segmentation: off [fixed]
tx-gre-segmentation: off [fixed]
tx-gre-csum-segmentation: off [fixed]
tx-ipxip4-segmentation: off [fixed]
tx-ipxip6-segmentation: off [fixed]
tx-udp_tnl-segmentation: off [fixed]
tx-udp_tnl-csum-segmentation: off [fixed]
tx-gso-partial: off [fixed]
tx-tunnel-remcsum-segmentation: off [fixed]
tx-sctp-segmentation: off [fixed]
tx-esp-segmentation: off [fixed]
tx-udp-segmentation: off [fixed]
tx-gso-list: off [fixed]
fcoe-mtu: off [fixed]
tx-nocache-copy: off
loopback: off [fixed]
rx-fcs: off [fixed]
rx-all: off [fixed]
tx-vlan-stag-hw-insert: off [fixed]
rx-vlan-stag-hw-parse: off [fixed]
rx-vlan-stag-filter: off [fixed]
l2-fwd-offload: off [fixed]
hw-tc-offload: off [fixed]
esp-hw-offload: off [fixed]
esp-tx-csum-hw-offload: off [fixed]
rx-udp_tunnel-port-offload: off [fixed]
tls-hw-tx-offload: off [fixed]
tls-hw-rx-offload: off [fixed]
rx-gro-hw: on
tls-hw-record: off [fixed]
rx-gro-list: off
macsec-hw-offload: off [fixed]
rx-udp-gro-forwarding: off
hsr-tag-ins-offload: off [fixed]
hsr-tag-rm-offload: off [fixed]
hsr-fwd-offload: off [fixed]
hsr-dup-offload: off [fixed]
root@hiplet-48656:~# 
```

Только включённые:
```bash
root@hiplet-48656:~# ethtool -k ens3 | grep ": on"
rx-checksumming: on [fixed]
tx-checksumming: on
        tx-checksum-ip-generic: on
scatter-gather: on
        tx-scatter-gather: on
tcp-segmentation-offload: on
        tx-tcp-segmentation: on
        tx-tcp-ecn-segmentation: on
        tx-tcp6-segmentation: on
generic-segmentation-offload: on
generic-receive-offload: on
highdma: on [fixed]
rx-vlan-filter: on [fixed]
tx-gso-robust: on [fixed]
rx-gro-hw: on
root@hiplet-48656:~# 
```

Здесь видно, что `tcp-segmentation-offload` включён.

**TCP Segmentation Offload** — это технология аппаратного ускорения, которая перекладывает задачу разделения больших TCP-пакетов на сегменты с CPU на сетевую карту.

Процессор готовит один псевдо-сегмент, который приходит затем на сетевую карту и делится уже на более мелкие в соответствии с MTU. Без TSO разделение происходит на процессоре, что тратит его ресурсы на вычисление чексумм, создание заголовков и т.д.
