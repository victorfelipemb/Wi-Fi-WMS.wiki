# LAN Wireless WMS PCZ
***  
### Red
> **172.16.20.0/25** - *VLAN 20*


##### Mask  
> _255.255.255.128_

##### Gateway
> ___172.16.20.126___

#### Switch`s
> #### 172.16.20.___121___  ➜  172.16.20.___125___

| IP SW | Descripción | Modelo |
|:------|:------------|:-------|
|.20.121|SW 1|SG300-10PP 10-Port Gigabit PoE+ Managed Switch Cisco|
|.20.122|SW 2|SG300-10PP 10-Port Gigabit PoE+ Managed Switch Cisco|
|.20.125|Controller AP`s|Ruckus Zone Director 1200|

#### AP`s
> #### 172.16.20.___111___  ➜  172.16.20.___120___

|: IP SW :|MAC Address|  Modelo |
|:------|:----------|:-------|
|.20.111|d4:c1:9e:3a:26:e0|T300 AP Ruckus (01)|
|.20.112|d4:c1:9e:39:ee:e0|T300 AP Ruckus (02)|
|.20.113|--:--:--:--:--:--|T300 AP Ruckus (03)|
|.20.114|--:--:--:--:--:--|T300 AP Ruckus (04)|
|.20.115|--:--:--:--:--:--|T300 AP Ruckus (05)|
|.20.116|--:--:--:--:--:--|T300 AP Ruckus (06)|
|.20.117|--:--:--:--:--:--|T300 AP Ruckus (07)|
|.20.118|--:--:--:--:--:--|T300 AP Ruckus (08)|
|.20.119|--:--:--:--:--:--|T300 AP Ruckus (09)|

#### Hosts Clients
> #### 172.16.20.___001___  ➜  172.16.20.___110___