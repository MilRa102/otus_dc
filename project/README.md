# Проектная работа: Проектирование сетевой фабрики на основе VxLAN EVPN

## 1. Цель работы

Реализация масштабируемой сетевой фабрики ЦОД с использованием технологии **Overlay VxLAN EVPN**. Проект демонстрирует обеспечение L2-связности между удаленными гипервизорами для обеспечения бесшовной миграции виртуальных машин в гетерогенной среде (разные версии Proxmox VE).

## 2. Архитектура решения

* **Underlay:** Маршрутизация на основе статических маршрутов/iBGP (через vSwitch).
* **Overlay:** VxLAN с использованием BGP EVPN (Type-2, Type-3 маршруты).
* **Плоскость управления (Control Plane):** FRR (Free Range Routing).
* **Отказоустойчивость:** Использование механизма EVPN Multihoming (ESI) как аналога технологии VPC для подключения конечных узлов.

### Схема стенда

* **Node a0 (PVE 8.3, FRR 10.2):** VTEP 1, Loopback: `10.10.0.1`
* **Node n0 (PVE 7.2, FRR 8.2):** VTEP 2, Loopback: `10.10.0.2`
* **VNI:** 10000 (L2 Segment)

## 3. Реализация Underlay и BGP Соседства

В качестве транспорта используется iBGP. Конфигурация обеспечивает обмен маршрутами между VTEP.

### Конфигурация узла a0 (a-pve0)

```bash
router bgp 65001
 bgp router-id 10.10.0.1
 neighbor 10.10.0.2 remote-as 65001
 neighbor 10.10.0.2 update-source 10.10.0.1
 !
 address-family l2vpn evpn
  neighbor 10.10.0.2 activate
  advertise-all-vni
 exit-address-family

```

### Конфигурация узла n0 (n-pve0)

```bash
router bgp 65001
 bgp router-id 10.10.0.2
 neighbor 10.10.0.1 remote-as 65001
 neighbor 10.10.0.1 update-source 10.10.0.2
 !
 address-family l2vpn evpn
  neighbor 10.10.0.1 activate
  advertise-all-vni
 exit-address-family

```

## 4. Реализация L2 Connectivity и VPC (ESI)

Для выполнения требования по "VPC-подключению" в Linux-стеке используется **ESI (Ethernet Segment Identifier)**. Это позволяет конечному хосту видеть два коммутатора (VTEP) как один логический агрегированный канал.

### Настройка интерфейсов (пример для a0)

В `/etc/network/interfaces` настраивается VXLAN интерфейс и Bridge:

```text
auto enp6s0.4000
iface enp6s0.4000 inet static
    address 10.10.0.1/24
    mtu 1400

auto vxlan1
iface vxlan1 inet manual
    vxlan-id 10000
    vxlan-local-tunnelip 10.10.0.1
    mtu 1350

auto br100
iface br100 inet manual
    bridge-ports vxlan1
    bridge-stp off
    bridge-fd 0

```

## 5. Верификация работы

### Проверка EVPN маршрутов

Вывод команды `show bgp l2vpn evpn route` подтверждает получение Type-2 маршрутов (MAC/IP) от удаленного соседа:

* Узел `10.10.3.2` доступен через VTEP `10.10.0.1`
* Узел `10.10.3.3` доступен через VTEP `10.10.0.2`

```text
Route Distinguisher: 10.10.0.1:2
 *>i [2]:[0]:[48]:[bc:24:11:bb:4d:44]:[32]:[10.10.3.2]
                    10.10.0.1                    100      0 i

Route Distinguisher: 10.10.0.2:2
 *>i [2]:[0]:[48]:[ee:b2:ad:11:de:7a]:[32]:[10.10.3.3]
                    10.10.0.2                     100      0 i

```

### Проверка сетевой связности (ICMP)

Тестирование проводилось между ВМ в сегменте 10.10.3.0/24:

* Node a0 (10.10.3.2) -> Node n0 (10.10.3.3): Успешно, avg RTT ~0.35ms.
* Проверка шлюза (10.10.3.1): Доступен с обоих узлов.

```text
# Результаты тестов с узла a0
PING 10.10.3.3 (10.10.3.3) 56(84) bytes of data.
64 bytes from 10.10.3.3: icmp_seq=1 ttl=64 time=0.339 ms
64 bytes from 10.10.3.3: icmp_seq=2 ttl=64 time=0.357 ms

```


### Проверка состояния VNI

Команда `show evpn vni` показывает активный статус L2 сегмента:

```text
VNI        Type VxLAN IF               # MACs   # ARPs   # Remote VTEPs
10000      L2   vxlan1                 2        3        1

```

## 7. Заключение

В ходе работы была спроектирована и внедрена сетевая фабрика на базе VxLAN EVPN. Решение позволило:

1. Объединить два независимых узла Proxmox в общую L2-сеть.
2. Подготовить инфраструктуру для живой миграции ВМ без потери сессий.
3. Реализовать масштабируемую схему маршрутизации через Anycast Gateway.