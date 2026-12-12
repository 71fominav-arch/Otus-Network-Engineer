# Лабораторная работа №9

## Задание.

1. Настроите eBGP IPv6 unicast между офисом Москва и двумя провайдерами - Киторн и Ламас.
2. Настроите eBGP IPv6 unicast между провайдерами Киторн и Ламас.
3. Настроите eBGP IPv6 unicast между Ламас и Триада.
4. Настроите eBGP IPv6 unicast между офисом С.-Петербург и провайдером Триада.
5. Организуете IPv6 unicast связность между пограничными роутерами офисов Москва и С.-Петербург.
6. Настроите iBGP IPv6 unicast в офисе Москва между маршрутизаторами R14 и R15.
7. Настроите iBGP IPv6 unicast в провайдере Триада, с использованием RR.
8. Все сети IPv6 в лабораторной работе должны иметь связность между собой.

![Схема сети](./IPv6.png)

### 1. Настроите eBGP IPv6 unicast между офисом Москва и двумя провайдерами - Киторн и Ламас.                         
Москва (AS 1001). R14 e0/2 ------------------- e0/0 R22 Киторн (AS 101)                        
Согласно схеме сеть между интерфейсами fd00::1600/124              
R14 e0/2 ipv6 address fd00::1602/124                 
R22 e0/0 ipv6 address fd00::1601/124                
На R14 анонсируем сеть от Lo0 network fd00::ff00:000e/128              
На R22 анонсируем сеть от Lo0 network fd00::ff02:0016/128                         
Москва (AS 1001). R15 e0/2 ------------------- e0/0 R21 Ламас (AS 301)                        
Согласно схеме сеть между интерфейсами fd00::1500/124              
R15 e0/2 ipv6 address fd00::1502/124                 
R21 e0/0 ipv6 address fd00::1501/124                
На R15 анонсируем сеть от Lo0 network fd00::ff00:000f/128              
На R21 анонсируем сеть от Lo0 network fd00::ff03:0015/128                         

/ ************************************** конфигурация R14 ********************* /                      
interface Loopback0              
 no shutdown             
 ip address 10.250.14.250 255.255.255.255            
 ip ospf 10 area 0              
 ipv6 address FD00::FF00:E/128               
 ipv6 ospf 30 area 0               
!                 
interface Ethernet0/2              
 no shutdown               
 description to_R22               
 ip address 10.0.16.1 255.255.255.252              
 ipv6 address FE80::E link-local                 
 ipv6 address FD00::1602/124           
!                       
router bgp 1001                        
 bgp router-id 10.250.14.250                   
 bgp log-neighbor-changes                     
 neighbor FD00::1601 remote-as 101                    
 !                               
 address-family ipv4                     
  no neighbor FD00::1601 activate                                 
 exit-address-family                       
 !                            
 address-family ipv6                       
  network FD00::FF00:E/128                 
  neighbor FD00::1601 activate                          
  neighbor FD00::1601 soft-reconfiguration inbound                      
 exit-address-family                     
!                   
/ ********************************** end конфигурация R14 ********************* /                        
/ ************************************** конфигурация R22 ********************* /                      
interface Loopback0                    
 no shutdown                 
 ip address 10.250.22.250 255.255.255.255              
 ipv6 address FD00::FF02:16/128               
!                 
interface Ethernet0/0                
 no shutdown                      
 ip address 10.0.16.2 255.255.255.252                 
 ipv6 address FE80::16 link-local                 
 ipv6 address FD00::1601/124               
!                
router bgp 101                     
 bgp router-id 10.250.22.250                
 bgp log-neighbor-changes                 
 neighbor FD00::1602 remote-as 1001                
 !                    
 address-family ipv4                      
  no neighbor FD00::1602 activate                        
 exit-address-family                     
 !                              
 address-family ipv6                         
  network FD00::FF02:16/128                         
  neighbor FD00::1602 activate                          
  neighbor FD00::1602 soft-reconfiguration inbound                     
 exit-address-family                      
!                  
/ ********************************** end конфигурация R22 ********************* /                
/ ************************************** конфигурация R15 ********************* /                      
interface Loopback0                
 no shutdown                
 ip address 10.250.15.250 255.255.255.255              
 ip ospf 10 area 0               
 ipv6 address FD00::FF00:F/128                
 ipv6 ospf 30 area 0                    
!               
interface Ethernet0/2           
 no shutdown               
 description to_R21               
 ip address 10.0.18.1 255.255.255.252               
 ipv6 address FE80::F link-local                   
 ipv6 address FD00::1502/124                  
!                      
router bgp 1001               
 bgp router-id 10.250.15.250               
 bgp log-neighbor-changes                  
 neighbor FD00::1501 remote-as 301                        
 !                        
 address-family ipv4           
  no neighbor FD00::1501 activate                 
 exit-address-family                   
 !                     
 address-family ipv6                
  network FD00::FF00:F/128                             
  neighbor FD00::1501 activate                 
  neighbor FD00::1501 soft-reconfiguration inbound                 
 exit-address-family                 
!                  
/ ********************************** end конфигурация R15 ********************* /                        
/ ************************************** конфигурация R21 ********************* /                      
!               
interface Loopback0               
 no shutdown              
 ip address 10.250.21.250 255.255.255.255            
 ipv6 address FD00::FF03:15/128           
!               
interface Ethernet0/0             
 no shutdown            
 ip address 10.0.18.2 255.255.255.252             
 ipv6 address FE80::15 link-local               
 ipv6 address FD00::1501/124             
!                 
router bgp 301
 bgp router-id 10.250.21.250            
 bgp log-neighbor-changes            
 neighbor FD00::1502 remote-as 1001                
 !                    
 address-family ipv4                               
  network 10.250.21.250 mask 255.255.255.255                
  no neighbor FD00::1502 activate                 
 exit-address-family               
 !                   
 address-family ipv6                   
  network FD00::FF03:15/128                     
  neighbor FD00::1502 activate              
  neighbor FD00::1502 soft-reconfiguration inbound              
 exit-address-family                       
!                   
/ ********************************** end конфигурация R21 ********************* /                
##### Результат: Соединения установлены. Сети передаются.                 
                                    
### 2.  Настроите eBGP IPv6 unicast между провайдерами Киторн и Ламас.                       

Киторн. R22 e0/1  ------------ e0/1 R21 Ламас               
Согласно схеме сеть между интерфейсами fd00::1610/124              
R22 e0/1 ipv6 address fd00::1611/124            
R21 e0/1 ipv6 address fd00::1612/124                  
На R22 анонсируем сеть от Lo0 network fd00::ff02:0016/128              
На R21 анонсируем сеть от Lo0 network fd00::ff03:0015/128                
                      
/ ************************************** конфигурация R21 ********************* /                      
interface Loopback0                        
 no shutdown                     
 ip address 10.250.21.250 255.255.255.255                         
 ipv6 address FD00::FF03:15/128                              
!
interface Ethernet0/1                           
 no shutdown                      
 ip address 10.0.18.5 255.255.255.252                       
 ipv6 address FE80::15 link-local                  
 ipv6 address FD00::1612/124             
 !                    
 !                
router bgp 301               
 bgp router-id 10.250.21.250               
 bgp log-neighbor-changes                 
 neighbor FD00::1611 remote-as 101              
 !                 
 address-family ipv4                
  no neighbor FD00::1611 activate             
 exit-address-family              
 !                
 address-family ipv6            
  network FD00::FF03:15/128                
  neighbor FD00::1611 activate               
  neighbor FD00::1611 soft-reconfiguration inbound             
 exit-address-family               
!

/ ********************************** end конфигурация R21 ********************* /                    
/ ************************************** конфигурация R22 ********************* /                      
interface Loopback0               
 no shutdown           
 ip address 10.250.22.250 255.255.255.255         
 ipv6 address FD00::FF02:16/128           
!          
interface Ethernet0/1         
 no shutdown          
 ip address 10.0.18.6 255.255.255.252            
 ipv6 address FE80::16 link-local          
 ipv6 address FD00::1611/124              
!                  
router bgp 101           
 bgp router-id 10.250.22.250             
 bgp log-neighbor-changes           
 neighbor FD00::1612 remote-as 301                  
 !                
 address-family ipv4                 
  no neighbor FD00::1612 activate                
 exit-address-family                     
 !                    
 address-family ipv6                  
  network FD00::FF02:16/128                   
  neighbor FD00::1612 activate                      
  neighbor FD00::1612 soft-reconfiguration inbound                    
 exit-address-family                      
!                 
/ ********************************** end конфигурация R22 ********************* /                
##### Результат: Соединения установлены. Сети передаются.                      

### 3.  Настроите eBGP IPv6 unicast между Ламас и Триада. Настроите eBGP IPv6 unicast между Киторн и Триада.                 
#### Ламас и Триада                   
AS 301 Ламас. R21 e0/2  ------------ e0/0 R24 Триада AS 520              
Согласно схеме сеть между интерфейсами fd00::1520/124              
R21 e0/2 ipv6 address fd00::1521/124            
R24 e0/0 ipv6 address fd00::1522/124                  
На R21 анонсируем сеть от Lo0 network fd00::ff03:0015/128              
На R24 анонсируем сеть от Lo0 network fd00::ff04:0018/128                

/ ************************************** конфигурация R21 Ламас ********************* /                      
interface Loopback0                        
 no shutdown                     
 ip address 10.250.21.250 255.255.255.255                         
 ipv6 address FD00::FF03:15/128                              
!                        
interface Ethernet0/2                     
 no shutdown                            
 ip address 10.0.18.9 255.255.255.252                     
 ipv6 address FE80::15 link-local                    
 ipv6 address FD00::1521/124                    
 !                
router bgp 301               
 bgp router-id 10.250.21.250               
 bgp log-neighbor-changes                 
 neighbor FD00::1522 remote-as 520              
 !                 
 address-family ipv4                
  no neighbor FD00::1522 activate             
 exit-address-family              
 !                
 address-family ipv6            
  network FD00::FF03:15/128                
  neighbor FD00::1522 activate               
  neighbor FD00::1522 soft-reconfiguration inbound             
 exit-address-family               
!

/ ********************************** end конфигурация R21 ********************* /                    
/ ************************************** конфигурация R24 Триада ********************* /                      
!                        
interface Loopback0                     
 no shutdown                        
 ip address 10.250.24.250 255.255.255.255                     
 ipv6 address FD00::FF04:18/128                      
 ipv6 router isis 100                              
!                          
interface Ethernet0/0                               
 no shutdown                         
 ip address 10.0.18.10 255.255.255.252                     
 ipv6 address FE80::18 link-local                        
 ipv6 address FD00::1522/124                                  
!                  
router bgp 520                  
 bgp router-id 10.250.24.250                     
 bgp log-neighbor-changes                              
 neighbor FD00::1521 remote-as 301                                      
 !                   
 address-family ipv4                         
  no neighbor FD00::1521 activate                         
 exit-address-family                    
 !
 address-family ipv6                        
  network FD00::FF04:18/128                    
  neighbor FD00::1521 activate                      
  neighbor FD00::1521 soft-reconfiguration inbound                                             
 exit-address-family                                           
!                      
/ ********************************** end конфигурация R24 ********************* /        
#### Киторн Триада
AS 101 Киторн. R22 e0/2  ------------ e0/0 R23 Триада AS 520              
Согласно схеме сеть между интерфейсами fd00::1620/124              
R22 e0/2 ipv6 address fd00::1621/124            
R23 e0/0 ipv6 address fd00::1622/124                  
На R22 анонсируем сеть от Lo0 network fd00::ff02:0016/128              
На R23 анонсируем сеть от Lo0 network fd00::ff04:0017/128                
/ ************************************** конфигурация R22 Киторн ********************* /                      
interface Loopback0               
 no shutdown           
 ip address 10.250.22.250 255.255.255.255         
 ipv6 address FD00::FF02:16/128           
!          
interface Ethernet0/2            
 no shutdown              
 ip address 10.0.16.5 255.255.255.252              
 ipv6 address FE80::16 link-local                
 ipv6 address FD00::1621/124                 
!                  
router bgp 101           
 bgp router-id 10.250.22.250             
 bgp log-neighbor-changes           
 neighbor FD00::1622 remote-as 520                  
 !                
 address-family ipv4                 
  no neighbor FD00::1622 activate                
 exit-address-family                     
 !                    
 address-family ipv6                  
  network FD00::FF02:16/128                   
  neighbor FD00::1622 activate                      
  neighbor FD00::1622 soft-reconfiguration inbound                    
 exit-address-family                      
!                 

/ ********************************** end конфигурация R22 ********************* /                    
/ ************************************** конфигурация R23 Триада ********************* /                      
interface Loopback0               
 no shutdown             
 ip address 10.250.23.250 255.255.255.255             
 ipv6 address FD00::FF04:17/128           
 ipv6 router isis 100            
!
interface Ethernet0/0            
 no shutdown            
 ip address 10.0.16.6 255.255.255.252             
 ipv6 address FE80::17 link-local             
 ipv6 address FD00::1622/124              
!                             
router bgp 520               
 bgp router-id 10.250.23.250              
 bgp cluster-id 10.250.250.250              
 bgp log-neighbor-changes                
 neighbor FD00::1621 remote-as 101                          
 !                     
 address-family ipv4                    
  no neighbor FD00::1621 activate                       
 exit-address-family                        
 !                           
 address-family ipv6                      
  network FD00::FF04:17/128                  
  neighbor FD00::1621 activate
  neighbor FD00::1621 soft-reconfiguration inbound                       
 exit-address-family                        
!                            
/ ********************************** end конфигурация R23 ********************* /                       
##### Результат: Соединения установлены. Сети передаются.                     


### 4.Настроите eBGP IPv6 unicast между офисом С.-Петербург и провайдером Триада.             
Согласно схеме между устройствами два соединения                                           
              
AS 2042 Ламас. R18 e0/2  ------------ e0/3 R24 Триада AS 520              
Согласно схеме сеть между интерфейсами fd00::1830/124              
R18 e0/2 ipv6 address fd00::1832/124            
R24 e0/3 ipv6 address fd00::1831/124                  
AS 2042 Ламас. R18 e0/2  ------------ e0/3 R26 Триада AS 520              
Согласно схеме сеть между интерфейсами fd00::1a30/124              
R18 e0/2 ipv6 address fd00::1a32/124            
R26 e0/3 ipv6 address fd00::1a31/124                  
На R18 анонсируем сеть от Lo0 network fd00::ff01:0012/128              
На R24 анонсируем сеть от Lo0 network fd00::ff04:0018/128                
На R26 анонсируем сеть от Lo0 network fd00::ff04:001a/128                

/ ************************************** конфигурация R18 С-Петербург ********************* /                      
interface Loopback0             
 no shutdown                
 ip address 10.250.18.250 255.255.255.255             
 ipv6 address FD00::FF01:12/128           
!             
interface Ethernet0/2           
 no shutdown              
 ip address 10.0.20.13 255.255.255.252              
 ipv6 address FE80::12 link-local               
 ipv6 address FD00::1832/124          
!              
interface Ethernet0/3             
 no shutdown               
 ip address 10.0.20.33 255.255.255.252              
 ipv6 address FE80::12 link-local            
 ipv6 address FD00::1A32/124              
!               
router bgp 2042              
 bgp router-id 10.250.18.250             
 bgp log-neighbor-changes                       
 neighbor FD00::1831 remote-as 520                  
 neighbor FD00::1A31 remote-as 520             
 !                
 address-family ipv4                
  no neighbor FD00::1831 activate               
  no neighbor FD00::1A31 activate              
 exit-address-family                   
 !               
 address-family ipv6            
  network FD00::FF01:12/128             
  neighbor FD00::1831 activate            
  neighbor FD00::1831 soft-reconfiguration inbound              
  neighbor FD00::1A31 activate            
  neighbor FD00::1A31 soft-reconfiguration inbound               
 exit-address-family                  
!                      
/ ********************************** end конфигурация R18 ********************* /                        

/ ************************************** конфигурация R24 Триада ********************* /                      
!                        
interface Loopback0                     
 no shutdown                        
 ip address 10.250.24.250 255.255.255.255                     
 ipv6 address FD00::FF04:18/128                      
 ipv6 router isis 100                              
!                          
interface Ethernet0/3              
 no shutdown                
 ip address 10.0.20.14 255.255.255.252             
 ipv6 address FE80::18 link-local               
 ipv6 address FD00::1831/124              
!                  
router bgp 520                  
 bgp router-id 10.250.24.250                     
 bgp log-neighbor-changes                              
 neighbor FD00::1831 remote-as 2042                                      
 !                   
 address-family ipv4                         
  no neighbor FD00::1831 activate                         
 exit-address-family                    
 !
 address-family ipv6                        
  network FD00::FF04:18/128                    
  neighbor FD00::1831 activate                      
  neighbor FD00::1831 soft-reconfiguration inbound                                             
 exit-address-family                                           
!                      
/ ********************************** end конфигурация R24 ********************* /        
/ ************************************** конфигурация R26 Триада ********************* /                      
!               
interface Loopback0          
 no shutdown              
 ip address 10.250.26.250 255.255.255.255               
 ipv6 address FD00::FF04:1A/128              
 ipv6 router isis 100            
!                
interface Ethernet0/3                
 no shutdown                
 ip address 10.0.20.34 255.255.255.252                   
 ipv6 address FE80::1A link-local                  
 ipv6 address FD00::1A31/124                 
!                         
router bgp 520                    
 bgp router-id 10.250.26.250                
 bgp log-neighbor-changes                
 neighbor FD00::1A32 remote-as 2042               
 !                 
 address-family ipv4                 
  no neighbor FD00::1A32 activate                                 
 exit-address-family                 
 !                   
 address-family ipv6                   
  network FD00::FF04:1A/128
  neighbor FD00::1A32 activate                   
  neighbor FD00::1A32 soft-reconfiguration inbound               
 exit-address-family               
!                      
/ ********************************** end конфигурация R26 ********************* /                           
##### Результат: Соединения установлены. Сети передаются.                     

### 5. Организуете IPv6 unicast связность между пограничными роутерами офисов Москва и С.-Петербург.                          

Поскольку связность между Москвой и С-Петербург уже организована через Москва---Китор---Триада---С.Петербург, Москва---Ламас----Триада---С.Питербург, что-то настраивать не нужно.               

### 6. Настроите iBGP IPv6 unicast в офисе Москва между маршрутизаторами R14 и R15.                         
AS 1001 Москва. R14 e0/1  ------------ e0/1 R15 Москва AS 1001                            
Согласно схеме сеть между интерфейсами fd00::0e10/124              
R14 e0/1 ipv6 address fd00::0e11/124            
R15 e0/1 ipv6 address fd00::0e12/124                    
Связность между маршрутизаторами организована с помощью протокола ospfv3, Lo0 уже анонсированы внутри автономной системы, поэтому соединение через Lo0         
R14 Lo0 ipv6 address fd00::ff00:e/124            
R15 Lo0 ipv6 address fd00::ff00:f/124                    
На R14 анонсируем сеть от Lo0 network fd00::ff01:0012/128              
На R15 анонсируем сеть от Lo0 network fd00::ff04:0018/128                
!                   
!                                       
/ ************************************** конфигурация R14 ********************* /                      
interface Loopback0              
 no shutdown             
 ip address 10.250.14.250 255.255.255.255            
 ip ospf 10 area 0              
 ipv6 address FD00::FF00:E/128               
 ipv6 ospf 30 area 0               
!                 
interface Ethernet0/1                
 no shutdown             
 description to_R15            
 ip address 10.0.0.45 255.255.255.252             
 ip ospf 10 area 0             
 ipv6 address FE80::E link-local              
 ipv6 address FD00::E11/124             
 ipv6 ospf 30 area 0             
!               
router bgp 1001                
 bgp router-id 10.250.14.250               
 bgp log-neighbor-changes               
 neighbor FD00::FF00:F remote-as 1001                 
 neighbor FD00::FF00:F update-source Loopback0              
 !             
 address-family ipv4                
  no neighbor FD00::FF00:F activate                  
 exit-address-family               
 !                
 address-family ipv6               
  network FD00::FF00:E/128                
  neighbor FD00::FF00:F activate                 
  neighbor FD00::FF00:F soft-reconfiguration inbound              
 exit-address-family                
!                     
/ ********************************** end конфигурация R14 ********************* /                             
/ ************************************** конфигурация R15 ********************* /                      
interface Loopback0                
 no shutdown                
 ip address 10.250.15.250 255.255.255.255              
 ip ospf 10 area 0               
 ipv6 address FD00::FF00:F/128                
 ipv6 ospf 30 area 0                    
!
interface Ethernet0/1              
 no shutdown               
 description to_R14            
 ip address 10.0.0.46 255.255.255.252             
 ip ospf 10 area 0              
 ipv6 address FE80::F link-local             
 ipv6 address FD00::E12/124                
 ipv6 ospf 30 area 0                    
!                         
router bgp 1001                 
 bgp router-id 10.250.15.250                         
 bgp log-neighbor-changes             
 neighbor FD00::FF00:E remote-as 1001                   
 neighbor FD00::FF00:E update-source Loopback0               
 !                
 address-family ipv4                               
  no neighbor FD00::FF00:E activate                         
 exit-address-family                         
 !                             
 address-family ipv6                     
  network FD00::FF00:F/128                  
  neighbor FD00::FF00:E activate                  
  neighbor FD00::FF00:E soft-reconfiguration inbound                  
 exit-address-family                
!                             
/ ********************************** end конфигурация R15 ********************* /                              
##### Результат: Соединения установлены. Сети передаются.                     

### 7. Настроите iBGP IPv6 unicast в провайдере Триада, с использованием RR.                      

В автономной системе AS520 4 роутера. R23 и R25 будут RR. R24 и R26 клиенты.
Параметры RR.
bgp cluster-id 10.250.250.250
Связность в автономной системе организована с помощью протокола ISIS. Анонсируются транзитные сети и Lo0.          
iBGP peer Lo0 роутеров. 

Настройки роутеров.                   

/ ************************************** конфигурация R23 Триада ********************* /                      
interface Loopback0               
 no shutdown             
 ip address 10.250.23.250 255.255.255.255             
 ipv6 address FD00::FF04:17/128           
 ipv6 router isis 100            
!             
router bgp 520           
 bgp router-id 10.250.23.250            
 bgp cluster-id 10.250.250.250                    
 bgp log-neighbor-changes             
 neighbor RR-CLIENTS-ipv6 peer-group            
 neighbor RR-CLIENTS-ipv6 remote-as 520                  
 neighbor RR-CLIENTS-ipv6 update-source Loopback0              
 neighbor FD00::FF04:18 peer-group RR-CLIENTS-ipv6             
 neighbor FD00::FF04:19 remote-as 520               
 neighbor FD00::FF04:19 update-source Loopback0            
 neighbor FD00::FF04:1A peer-group RR-CLIENTS-ipv6                 
 !                      
 address-family ipv6             
  network FD00::FF04:17/128               
  neighbor RR-CLIENTS-ipv6 route-reflector-client             
  neighbor RR-CLIENTS-ipv6 next-hop-self                            
  neighbor FD00::FF04:18 activate              
  neighbor FD00::FF04:19 activate             
  neighbor FD00::FF04:19 next-hop-self             
  neighbor FD00::FF04:1A activate                    
 exit-address-family                 
/ ********************************** end конфигурация R23 ********************* /                               
/ ************************************** конфигурация R25 Триада ********************* /                      
interface Loopback0                   
 no shutdown                
 ip address 10.250.25.250 255.255.255.255              
 ipv6 address FD00::FF04:19/128              
 ipv6 router isis 100             
!             
router bgp 520               
 bgp router-id 10.250.25.250             
 bgp cluster-id 10.250.250.250            
 bgp log-neighbor-changes          
 neighbor RR-CLIENTS-ipv6 peer-group                 
 neighbor RR-CLIENTS-ipv6 remote-as 520             
 neighbor RR-CLIENTS-ipv6 update-source Loopback0           
 neighbor FD00::FF04:17 remote-as 520            
 neighbor FD00::FF04:17 update-source Loopback0               
 neighbor FD00::FF04:18 peer-group RR-CLIENTS-ipv6              
 neighbor FD00::FF04:1A peer-group RR-CLIENTS-ipv6                
 !                  
 address-family ipv6               
  network FD00::FF04:19/128           
  neighbor RR-CLIENTS-ipv6 route-reflector-client            
  neighbor RR-CLIENTS-ipv6 next-hop-self            
  neighbor FD00::FF04:17 activate               
  neighbor FD00::FF04:17 next-hop-self            
  neighbor FD00::FF04:18 activate                 
  neighbor FD00::FF04:1A activate             
 exit-address-family                     
!                     
/ ********************************** end конфигурация R25 ********************* /                             
/ ************************************** конфигурация R24 Триада ********************* /                      
!                        
interface Loopback0                     
 no shutdown                        
 ip address 10.250.24.250 255.255.255.255                     
 ipv6 address FD00::FF04:18/128                      
 ipv6 router isis 100                              
!                  
router bgp 520
 bgp router-id 10.250.24.250                
 bgp log-neighbor-changes                      
 neighbor FD00::FF04:17 remote-as 520  / ***************** связь только с RR                   
 neighbor FD00::FF04:17 update-source Loopback0                   
 neighbor FD00::FF04:19 remote-as 520  / ***************** связь только с RR         
 neighbor FD00::FF04:19 update-source Loopback0                           
 !
 address-family ipv6                
  network FD00::FF04:18/128                    
  neighbor FD00::FF04:17 activate             
  neighbor FD00::FF04:17 next-hop-self           
  neighbor FD00::FF04:17 soft-reconfiguration inbound          
  neighbor FD00::FF04:19 activate         
  neighbor FD00::FF04:19 next-hop-self              
  neighbor FD00::FF04:19 soft-reconfiguration inbound            
 exit-address-family              
 !                       
/ ********************************** end конфигурация R24 ********************* /               
/ ************************************** конфигурация R26 Триада ********************* /                      
!               
interface Loopback0          
 no shutdown              
 ip address 10.250.26.250 255.255.255.255               
 ipv6 address FD00::FF04:1A/128              
 ipv6 router isis 100            
!                         
router bgp 520              
 bgp router-id 10.250.26.250           
 bgp log-neighbor-changes               
 neighbor FD00::FF04:17 remote-as 520             
 neighbor FD00::FF04:17 update-source Loopback0             
 neighbor FD00::FF04:19 remote-as 520             
 neighbor FD00::FF04:19 update-source Loopback0         
 !           
 address-family ipv6
  network FD00::FF04:1A/128                  
  neighbor FD00::FF04:17 activate            
  neighbor FD00::FF04:17 next-hop-self            
  neighbor FD00::FF04:17 soft-reconfiguration inbound             
  neighbor FD00::FF04:19 activate             
  neighbor FD00::FF04:19 next-hop-self              
  neighbor FD00::FF04:19 soft-reconfiguration inbound            
 exit-address-family                                   
/ ********************************** end конфигурация R26 ********************* /                     
##### Результат: Соединения установлены. Сети передаются.                     
                      
### 8. Все сети IPv6 в лабораторной работе должны иметь связность между собой.

В автономной системе Москва есть две пользовательские сети fd00::0600/120, fd00::0700.
Сети анонсированы на SW4 и SW5 с помощью ospfv3. Для того чтобы анонсировать сети наружу прописываем маршрут на R14 и R15
ipv6 route FD00::600/119 Null0   это суммарный маршрут двух сетей
router bgp 1001
address-family ipv6
  network FD00::600/119
exit-address-family
Прописали маршрут и анонсировали сеть. 
В таблице маршрутизации R14 и R15 будет 3 маршрута, любой пакет, который придет из вне будет отправлен по более точному маршруту.
SW4 и SW5 получают от R14 и R15 маршрут по умолчанию через ospfv3.
/ ******************************** R14 ***************************/                     

R14#show ipv6 route             
IPv6 Routing Table - default - 35 entries            
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route                  
       B - BGP, HA - Home Agent, MR - Mobile Router, R - RIP               
       H - NHRP, I1 - ISIS L1, I2 - ISIS L2, IA - ISIS interarea            
       IS - ISIS summary, D - EIGRP, EX - EIGRP external, NM - NEMO             
       ND - ND Default, NDp - ND Prefix, DCE - Destination, NDr - Redirect             
       O - OSPF Intra, OI - OSPF Inter, OE1 - OSPF ext 1, OE2 - OSPF ext 2              
       ON1 - OSPF NSSA ext 1, ON2 - OSPF NSSA ext 2, la - LISP alt               
       lr - LISP site-registrations, ld - LISP dyn-eid, a - Application              
S   FD00::600/119 [1/0]               
     via Null0, directly connected              
O   FD00::600/120 [110/21]            
     via FE80::C, Ethernet0/0                
O   FD00::700/120 [110/21]         
     via FE80::C, Ethernet0/0              
/ *********************************** end R14 *********************/

В автономной системе С.-Петербург есть две пользовательские сети fd00::0800/120, fd00::0900.
Сети анонсированы на SW9 и SW10 с помощью eigrp. Для того чтобы анонсировать сети наружу, настраиваем redistrubute.
                   
ipv6 prefix-list BGP-TO-EIGRP-V6 seq 10 permit FD00::600/119               
ipv6 prefix-list BGP-TO-EIGRP-V6 seq 20 permit FD00::FF00:E/128              
ipv6 prefix-list BGP-TO-EIGRP-V6 seq 30 permit FD00::FF00:F/128            
ipv6 prefix-list BGP-TO-EIGRP-V6 seq 40 permit FD00::FF02:16/128            
ipv6 prefix-list BGP-TO-EIGRP-V6 seq 50 permit FD00::FF03:15/128         
ipv6 prefix-list BGP-TO-EIGRP-V6 seq 60 permit FD00::FF04:17/128          
ipv6 prefix-list BGP-TO-EIGRP-V6 seq 70 permit FD00::FF04:18/128             
ipv6 prefix-list BGP-TO-EIGRP-V6 seq 80 permit FD00::FF04:19/128           
ipv6 prefix-list BGP-TO-EIGRP-V6 seq 90 permit FD00::FF04:1A/128               
!              
ipv6 prefix-list EIGRP-TO-BGP-V6 seq 10 permit FD00::800/119                                 
!                
route-map RM-BGP-TO-EIGRP-V6 permit 10             
 match ipv6 address prefix-list BGP-TO-EIGRP-V6            
!                  
route-map RM-EIGRP-TO-BGP-V6 permit 10           
 match ipv6 address prefix-list EIGRP-TO-BGP-V6              
!                          
router bgp 2042
address-family ipv6
redistribute eigrp 200 route-map RM-EIGRP-TO-BGP-V6  / * Выполняем редистриб из eigrp 
exit-address-family
end
router eigrp Piter
address-family ipv6 unicast autonomous-system 200
topology base
   redistribute bgp 2042 metric 10000 100 255 1 1500 route-map RM-BGP-TO-EIGRP-V6  / * Выполняем редистриб из bgp
  exit-af-topology
  eigrp router-id 10.250.18.250
 exit-address-family
end

##### Проверка 

/ ******************** R14 ******************************* /                                 
R14#show ipv6 route               
IPv6 Routing Table - default - 35 entries                   
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route               
       B - BGP, HA - Home Agent, MR - Mobile Router, R - RIP               
       H - NHRP, I1 - ISIS L1, I2 - ISIS L2, IA - ISIS interarea                
       IS - ISIS summary, D - EIGRP, EX - EIGRP external, NM - NEMO                
       ND - ND Default, NDp - ND Prefix, DCE - Destination, NDr - Redirect               
       O - OSPF Intra, OI - OSPF Inter, OE1 - OSPF ext 1, OE2 - OSPF ext 2               
       ON1 - OSPF NSSA ext 1, ON2 - OSPF NSSA ext 2, la - LISP alt                 
       lr - LISP site-registrations, ld - LISP dyn-eid, a - Application               
S   FD00::600/119 [1/0]              
     via Null0, directly connected              
O   FD00::600/120 [110/21]          
     via FE80::C, Ethernet0/0                  
O   FD00::700/120 [110/21]             
     via FE80::C, Ethernet0/0                 
B   FD00::800/119 [20/0]    / ****** пользовательская сеть С.Петербург           
     via FE80::16, Ethernet0/2              
O   FD00::C00/124 [110/20]               
     via FE80::C, Ethernet0/0             
O   FD00::C10/124 [110/20]           
     via FE80::C, Ethernet0/0            
O   FD00::C30/124 [110/20]             
     via FE80::C, Ethernet0/0            
O   FD00::D00/124 [110/21]                
     via FE80::C, Ethernet0/0                   
O   FD00::D10/124 [110/21]                 
     via FE80::C, Ethernet0/0
C   FD00::E00/124 [0/0]               
     via Ethernet0/0, directly connected            
L   FD00::E01/128 [0/0]                 
     via Ethernet0/0, receive              
C   FD00::E10/124 [0/0]                 
     via Ethernet0/1, directly connected           
L   FD00::E11/128 [0/0]             
     via Ethernet0/1, receive            
C   FD00::E30/124 [0/0]                
     via Ethernet0/3, directly connected            
L   FD00::E31/128 [0/0]              
     via Ethernet0/3, receive             
O   FD00::F00/124 [110/30]             
     via FE80::C, Ethernet0/0            
OI  FD00::F30/124 [110/20]                
     via FE80::F, Ethernet0/1             
C   FD00::1600/124 [0/0]               
     via Ethernet0/2, directly connected              
L   FD00::1602/128 [0/0]            
     via Ethernet0/2, receive               
O   FD00::FF00:4/128 [110/20]               
     via FE80::C, Ethernet0/0           
O   FD00::FF00:5/128 [110/20]          
     via FE80::C, Ethernet0/0            
O   FD00::FF00:C/128 [110/10]            
     via FE80::C, Ethernet0/0            
O   FD00::FF00:D/128 [110/20]           
     via FE80::C, Ethernet0/0            
LC  FD00::FF00:E/128 [0/0]              
     via Loopback0, receive              
O   FD00::FF00:F/128 [110/10]          
     via FE80::F, Ethernet0/1            
O   FD00::FF00:13/128 [110/10]            
     via FE80::13, Ethernet0/3             
OI  FD00::FF00:14/128 [110/20]             
     via FE80::F, Ethernet0/1               
B   FD00::FF01:12/128 [20/0]  / ** Lo0 R18                  
     via FE80::16, Ethernet0/2                   
B   FD00::FF02:16/128 [20/0]  / ** Lo0 R22                  
     via FE80::16, Ethernet0/2                   
B   FD00::FF03:15/128 [20/0]  / ** Lo0 R21                   
     via FE80::16, Ethernet0/2                          
B   FD00::FF04:17/128 [20/0]  / ** Lo0 R23             
     via FE80::16, Ethernet0/2                
B   FD00::FF04:18/128 [20/0]  / ** Lo0 R24                  
     via FE80::16, Ethernet0/2                 
B   FD00::FF04:19/128 [20/0]  / ** Lo0 R25
     via FE80::16, Ethernet0/2                              
B   FD00::FF04:1A/128 [20/0]  / ** Lo0 R26
     via FE80::16, Ethernet0/2                
L   FF00::/8 [0/0]                 
     via Null0, receive                  

/ ******************** end R14 *************************** /                          
                         
/ ******************** R18 ******************************* /                         
R18#show ipv6 route                    
IPv6 Routing Table - default - 22 entries             
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route              
       B - BGP, HA - Home Agent, MR - Mobile Router, R - RIP            
       H - NHRP, I1 - ISIS L1, I2 - ISIS L2, IA - ISIS interarea           
       IS - ISIS summary, D - EIGRP, EX - EIGRP external, NM - NEMO            
       ND - ND Default, NDp - ND Prefix, DCE - Destination, NDr - Redirect         
       O - OSPF Intra, OI - OSPF Inter, OE1 - OSPF ext 1, OE2 - OSPF ext 2           
       ON1 - OSPF NSSA ext 1, ON2 - OSPF NSSA ext 2, la - LISP alt            
       lr - LISP site-registrations, ld - LISP dyn-eid, a - Application           
B   FD00::600/119 [20/0]        / ** Пользовательские сети Москва      
     via FE80::18, Ethernet0/2            
D   FD00::800/119 [90/1541120]            
     via FE80::17, Ethernet0/1               
     via FE80::16, Ethernet0/0              
D   FD00::1000/119 [90/1536000]                    
     via FE80::16, Ethernet0/0               
     via FE80::17, Ethernet0/1             
C   FD00::1200/124 [0/0]              
     via Ethernet0/0, directly connected              
L   FD00::1201/128 [0/0]            
     via Ethernet0/0, receive           
C   FD00::1210/124 [0/0]                
     via Ethernet0/1, directly connected                   
L   FD00::1211/128 [0/0]                     
     via Ethernet0/1, receive             
C   FD00::1830/124 [0/0]                  
     via Ethernet0/2, directly connected          
L   FD00::1832/128 [0/0]              
     via Ethernet0/2, receive                 
C   FD00::1A30/124 [0/0]                  
     via Ethernet0/3, directly connected            
L   FD00::1A32/128 [0/0]                 
     via Ethernet0/3, receive             
B   FD00::FF00:E/128 [20/0]    / ** Lo0 R14          
     via FE80::18, Ethernet0/2               
B   FD00::FF00:F/128 [20/0]    / ** Lo0 R15             
     via FE80::18, Ethernet0/2              
D   FD00::FF01:0/120 [90/1024640]                 
     via FE80::16, Ethernet0/0               
     via FE80::17, Ethernet0/1                 
LC  FD00::FF01:12/128 [0/0]                       
     via Loopback0, receive                   
B   FD00::FF02:16/128 [20/0]   / ** Lo0 R22                     
     via FE80::18, Ethernet0/2              
B   FD00::FF03:15/128 [20/0]   / ** Lo0 R21                          
     via FE80::18, Ethernet0/2                      
B   FD00::FF04:17/128 [20/0]   / ** Lo0 R23               
     via FE80::18, Ethernet0/2                
B   FD00::FF04:18/128 [20/0]   / ** Lo0 R24                     
     via FE80::18, Ethernet0/2                   
B   FD00::FF04:19/128 [20/0]   / ** Lo0 R25                   
     via FE80::18, Ethernet0/2            
B   FD00::FF04:1A/128 [20/0]   / ** Lo0 R26           
     via FE80::1A, Ethernet0/3             
L   FF00::/8 [0/0]            
     via Null0, receive             
                          
/ **************** end R18 ******************************* /    

#####  Проверка доступности хостов 
/ **************** SW4 *********************************** /             
SW4#ping ipv6 fd00::0802 source fd00::0602    / ** Пользовательская сеть С.Петербург                       
Type escape sequence to abort.             
Sending 5, 100-byte ICMP Echos to FD00::802, timeout is 2 seconds:            
Packet sent with a source address of FD00::602             
!!!!!             
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/2/3 ms              
SW4#ping ipv6 fd00::0902 source fd00::0702    / ** Пользовательская сеть С.Петербург                       
Type escape sequence to abort.               
Sending 5, 100-byte ICMP Echos to FD00::902, timeout is 2 seconds:            
Packet sent with a source address of FD00::702              
!!!!!               
Success rate is 100 percent (5/5), round-trip min/avg/max = 2/2/3 ms        
SW4#             
SW4#ping ipv6 fd00::ff01:12 source fd00::0702  / ** R18               
Type escape sequence to abort.               
Sending 5, 100-byte ICMP Echos to FD00::FF01:12, timeout is 2 seconds:            
Packet sent with a source address of FD00::702            
!!!!!             
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/2 ms           
SW4#ping ipv6 fd00::ff04:17 source fd00::0702   / ** R23                        
Type escape sequence to abort.              
Sending 5, 100-byte ICMP Echos to FD00::FF04:17, timeout is 2 seconds:            
Packet sent with a source address of FD00::702             
!!!!!           
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/2 ms           
SW4#ping ipv6 fd00::ff04:18 source fd00::0702    / ** R24                          
Type escape sequence to abort.           
Sending 5, 100-byte ICMP Echos to FD00::FF04:18, timeout is 2 seconds:          
Packet sent with a source address of FD00::702            
!!!!!               
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/4 ms             
SW4#ping ipv6 fd00::ff04:19 source fd00::0702    / ** R25                       
Type escape sequence to abort.              
Sending 5, 100-byte ICMP Echos to FD00::FF04:19, timeout is 2 seconds:             
Packet sent with a source address of FD00::702             
!!!!!             
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/2 ms           
SW4#ping ipv6 fd00::ff04:1a source fd00::0702   / ** R26                            
Type escape sequence to abort.             
Sending 5, 100-byte ICMP Echos to FD00::FF04:1A, timeout is 2 seconds:             
Packet sent with a source address of FD00::702               
!.!!!            
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/1/3 ms         
SW4#ping ipv6 fd00::ff02:16 source fd00::0702   / ** R22                     
Type escape sequence to abort.           
Sending 5, 100-byte ICMP Echos to FD00::FF02:16, timeout is 2 seconds:            
Packet sent with a source address of FD00::702           
!!!!!            
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/2 ms           
SW4#ping ipv6 fd00::ff03:15 source fd00::0702   / ** R21                            
Type escape sequence to abort.              
Sending 5, 100-byte ICMP Echos to FD00::FF03:15, timeout is 2 seconds:         
Packet sent with a source address of FD00::702             
!!!!!              
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/2 ms                
                            
/ **************end SW4 ********************************** /          
                         
/ ***************** R14 ********************************** /                  
R14#show bgp ipv6 unicast neighbors fd00::1601 advertised-routes              
BGP table version is 13, local router ID is 10.250.14.250             
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,            
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter,          
              x best-external, a additional-path, c RIB-compressed,         
Origin codes: i - IGP, e - EGP, ? - incomplete            
RPKI validation codes: V valid, I invalid, N Not found          
                
     Network          Next Hop            Metric LocPrf Weight Path               
 *>  FD00::600/119    ::                       0         32768 i            
 *>  FD00::FF00:E/128 ::                       0         32768 i                 
 r>i FD00::FF00:F/128 FD00::FF00:F             0    100      0 i            
                   
Total number of prefixes 3            
                          
/ *************** end R14 ******************************** /               
/ ***************** R15 ********************************** /                        
R15#show bgp ipv6 unicast neighbors fd00::1501 advertised-routes                 
BGP table version is 12, local router ID is 10.250.15.250                 
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,             
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter,             
              x best-external, a additional-path, c RIB-compressed,           
Origin codes: i - IGP, e - EGP, ? - incomplete           
RPKI validation codes: V valid, I invalid, N Not found                 
                   
     Network          Next Hop            Metric LocPrf Weight Path              
 *>  FD00::600/119    ::                       0         32768 i               
 r>i FD00::FF00:E/128 FD00::FF00:E             0    100      0 i               
 *>  FD00::FF00:F/128 ::                       0         32768 i               
                    
Total number of prefixes 3                   
                        
/ *************** end R15 ******************************** /                      
/ ***************** R18 ********************************** /                     
R18#show bgp ipv6 unicast neighbors fd00::1831 advertised-routes                   
BGP table version is 12, local router ID is 10.250.18.250                   
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,                 
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter,              
              x best-external, a additional-path, c RIB-compressed,               
Origin codes: i - IGP, e - EGP, ? - incomplete               
RPKI validation codes: V valid, I invalid, N Not found                 
                
     Network          Next Hop            Metric LocPrf Weight Path                
 *>  FD00::800/119    FE80::17           1541120         32768 ?                  
 *>  FD00::FF01:12/128                  
                       ::                       0         32768 i               
                
Total number of prefixes 2                   
R18#show bgp ipv6 unicast neighbors fd00::1a31 advertised-routes                
BGP table version is 12, local router ID is 10.250.18.250                 
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,              
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter,               
              x best-external, a additional-path, c RIB-compressed,               
Origin codes: i - IGP, e - EGP, ? - incomplete                 
RPKI validation codes: V valid, I invalid, N Not found                
                   
     Network          Next Hop            Metric LocPrf Weight Path                   
 *>  FD00::800/119    FE80::17           1541120         32768 ?                
 *>  FD00::FF01:12/128                     
                       ::                       0         32768 i               
                   
Total number of prefixes 2                     
                           
/ *************** end R18 ******************************** /                       

##### Все сети доступны. Работа выполнена.                      


### Конфигурации устройств           
[Конфигурации](./Conf/README.md)


