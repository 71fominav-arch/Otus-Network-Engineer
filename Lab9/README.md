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
















