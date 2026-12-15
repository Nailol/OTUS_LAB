## Проектирование адресного пространства
## Цель:

собрать схему CLOS и распределить адресное пространство.

Описание/Пошаговая инструкция выполнения домашнего задания:  
В этой самостоятельной работе мы ожидаем, что вы самостоятельно:

- [x] Соберете топологию CLOS, как на схеме:  
    ![f1f8ff933f9ddec76d5236e7763f16ea.png](./_resources/f1f8ff933f9ddec76d5236e7763f16ea.png)
- [x] распределите адресное пространство для Underlay сети;
- [x] зафиксируете в документации план работ, адресное пространство, схему сети, настройки (если перенесли на оборудование).

* * *

## План работ

### 1\. Сборка топология CLOS в containerlab

1.  Прописан yml файл для структуры CLOS, узлы Spine и Leaf основаны на ceos:4.30.5M:
    
    ```yml
    name: otus-clos
    topology:
      nodes:
        spine1:
          kind: arista_ceos
          image: ceos:4.30.5M
        spine2:
          kind: arista_ceos
          image: ceos:4.30.5M
        leaf1:
          kind: arista_ceos
          image: ceos:4.30.5M
        leaf2:
          kind: arista_ceos
          image: ceos:4.30.5M
        leaf3:
          kind: arista_ceos
          image: ceos:4.30.5M
      links:
        - endpoints: [ "spine1:eth1", "leaf1:eth1" ]
        - endpoints: [ "spine1:eth2", "leaf2:eth1" ]
        - endpoints: [ "spine1:eth3", "leaf3:eth1" ]
        - endpoints: [ "spine2:eth1", "leaf1:eth2" ]
        - endpoints: [ "spine2:eth2", "leaf2:eth2" ]
        - endpoints: [ "spine2:eth3", "leaf3:eth2" ]
    ```
    

## 2\. Определенно адресного пространства

### Подсеть loopback - 10.0.0.0/23

##### 1\. loopback0 /32 - 10.0.0.0/24

| ip        | name   |
| --------- | ------ |
| 10.0.0.0  | spine1 |
| 10.0.0.1  | spine2 |
| 10.0.0.10 | leaf1  |
| 10.0.0.11 | leaf2  |
| 10.0.0.12 | leaf3  |

##### 2\. loopback1 /32 - 10.0.1.0/24 

| ip        | name   |
| --------- | ------ |
| 10.0.1.0  | spine1 |
| 10.0.1.1  | spine2 |
| 10.0.1.10 | leaf1  |
| 10.0.1.11 | leaf2  |
| 10.0.1.12 | leaf3  |

### Подсеть p2p - 10.0.2.0/23

##### 1\. p2p /31 - 10.0.2.0/24 

| ip1       | name spine | ip2       | name leaf |
| --------- | ---------- | --------- | --------- |
| 10.0.2.0  | spine1     | 10.0.2.1  | leaf1     |
| 10.0.2.2  | spine1     | 10.0.2.3  | leaf2     |
| 10.0.2.4  | spine1     | 10.0.2.5  | leaf3     |
| 10.0.2.10 | spine2     | 10.0.2.11 | leaf1     |
| 10.0.2.12 | spine2     | 10.0.2.13 | leaf2     |
| 10.0.2.14 | spine2     | 10.0.2.15 | leaf3     |

##### 2\. p2p резерв - 10.0.3.0/24


## 5\. Схема сети

![Схема.png](./_resources/Схема.png)

## 6\. Настройки

##### 1\. spine1

```ceos
!
interface Ethernet1
   no switchport
   ip address 10.0.2.0/31
!
interface Ethernet2
   no switchport
   ip address 10.0.2.2/31
!
interface Ethernet3
   no switchport
   ip address 10.0.2.4/31
!
interface Loopback0
   ip address 10.0.0.0/32
!
interface Loopback1
   ip address 10.0.1.0/32
!
```

##### 2\. spine2

```ceos
!
interface Ethernet1
   no switchport
   ip address 10.0.2.10/31
!
interface Ethernet2
   no switchport
   ip address 10.0.2.12/31
!
interface Ethernet3
   no switchport
   ip address 10.0.2.14/31
!
interface Loopback0
   ip address 10.0.0.1/32
!
interface Loopback1
   ip address 10.0.1.1/32
!
```

##### 3\. leaf1

```ceos
!
interface Ethernet1
   no switchport
   ip address 10.0.2.1/31
!
interface Ethernet2
   no switchport
   ip address 10.0.2.11/31
!
interface Loopback0
   ip address 10.0.0.10/32
!
interface Loopback1
   ip address 10.0.1.10/32
!
```

##### 4\. leaf2

```ceos
!
interface Ethernet1
   no switchport
   ip address 10.0.2.3/31
!
interface Ethernet2
   no switchport
   ip address 10.0.2.13/31
!
interface Loopback0
   ip address 10.0.0.11/32
!
interface Loopback1
   ip address 10.0.1.11/32
!
```

##### 5\. leaf3

```ceos
!
interface Ethernet1
   no switchport
   ip address 10.0.2.5/31
!
interface Ethernet2
   no switchport
   ip address 10.0.2.15/31
!
interface Loopback0
   ip address 10.0.0.12/32
!
interface Loopback1
   ip address 10.0.1.12/32
!
```

