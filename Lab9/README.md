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

### 3.  Настроите eBGP IPv6 unicast между Ламас и Триада.                 




