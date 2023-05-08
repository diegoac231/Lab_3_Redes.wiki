#### Autores:
* Felipe Alejandro Mendoza N.
* Diego Avila C.
* Valentina Rodriguez

## Introducción
En esta Wiki se describira y explicara la Configuración y simulación de Lan basada en IPv4 con la topologia dada.

## Contrucción y configuración inicial
Lo primero a realizar fue colocar en nuestro modelo de cableado estructurado el router y los switches solicitados en el ejercicio, conectados entre si y con los respectivos PCs.

![image](https://user-images.githubusercontent.com/125577841/236708373-9969c5ec-eaab-4314-9c3b-ebbe6d8ba76c.png)

Ya con todo montado, se procedio a realizar las configuraciones. Como era indicado en las indicaciones, nuestra red disponible fue 128.14.0.0 . Y a partir de esta se realizo la tabla de las Vlans. 

![image](https://user-images.githubusercontent.com/125577841/236708531-091a6362-592a-4b3c-913f-f7535db3025f.png)

Para la construcción de esta, se uso la mascara de subred variables. Con un orden de los host de mayor a menor, donde se encontro que el numero mas cercano perteneciente a la Vlan 20, era la que utilizaba la nuestra red disponible. Con ella se procedio a revisar las mascara de subred, para organizar las Vlan por el numero de hosts que eran solicitados. 

![image](https://user-images.githubusercontent.com/125577841/236708822-326246ad-6f96-4c72-a849-2fe62313ff42.png)

Con nuestra mascara de subred inicial por la red dada, teniamos que por la canctidad de hosts que eran necesarios, de las primeras tres mascaras de subred serian el resultado de restar las 32 espacios disponibles con 10, para obtener un resultado de 22 "unos". Y para las dos ultimas mascaras se realizaria la resta de los 32 espacios con 8, para obtener 24 "unos".
Con las mascaras de subred definidas, para establer la suma de las redes. Teniamos que para las primeras tres mascaras debiamos restar 256 con 252 para obtener 4, que serian las sumas de las Ips. Y con las ultimas dos mascaras se realizaria el mismo proceso pero con 255, para obtener 1. Que serian las sumas de esas Ips. Con esto en cuenta se realiza la siguiente tabla:

![image](https://user-images.githubusercontent.com/125577841/236709329-3c001a33-037d-4395-a20f-c3178f0be9c9.png)

Posteriormente, ya en el software de cisco se establecieron las debidas configuraciones como en los laboratorios anteriores y se asignaron las IPs.

![image](https://user-images.githubusercontent.com/125577841/236713225-de7e8aff-9006-45e5-a0e1-031b3cd998bc.png)

Para configurar las vlans:  
* vlan 35
* name vlan35
* exit
* vlan 20
* name vlan20
* exit
* vlan 40
* name vlan40
* exit
* vlan 55
* name vlan55
* exit

* interface range fa0/2-6
* switchport mode trunk
* switchport access vlan 99
* exit


* interface range fa0/7-10
* switchport mode access
* switchport access vlan 35
* exit

* interface range fa0/11-15
* switchport mode access
* switchport access vlan 20
* exit

* interface range fa0/16-20
* switchport mode access
* switchport access vlan 40
* exit

* interface range fa0/21-24
* switchport mode access
* switchport access vlan 55
* exit


* interface range fa0/2-6
* switchport mode trunk
* exit

* do show vlan

![image](https://user-images.githubusercontent.com/125577841/236713313-b59f2c43-e4fc-469b-85f0-76c25ac0e69d.png)

Y en el router:
* interface fa0/1.20
* encapsulation dot1q 20
* ip ad 128.14.0.1 255.255.252.0
* no shutdown
* exit

* interface fa0/1.35
* encapsulation dot1q 35
* ip ad 128.14.4.1 255.255.252.0
* no shutdown
* exit

* interface fa0/1.40
* encapsulation dot1q 40
* ip ad 128.14.8.1 255.255.252.0
* no shutdown
* exit

* interface fa0/1.55
* encapsulation dot1q 55
* ip ad 128.14.12.1 255.255.255.0
* no shutdown
* exit

* interface fa0/1
* no shutdown

![image](https://user-images.githubusercontent.com/125577841/236715429-010ad997-13d2-400d-b64c-18e6972f43ee.png)

Finalmente se hizo la configuración telnet con los siguientes comandos en el router:
* enable
* configure terminal
* line vty 0 11
* password cisco
* login
* exit


Y terminar con el "telnet 128.14.12.1" en todos los pcs.

![image](https://user-images.githubusercontent.com/125577841/236716503-be0b2633-19c6-4462-b69b-859b79575ad7.png)

## Conclusiones 
Por medio de esta practica, logrando un funcionamiento esperado pudimos reforzar y poner en practica lo visto en clase acerca del subneteo. Adicionalmente, aparte de realizar los calculos para las subredes, se reforzo las configuraciones de los switches para su correcto funcionamiento y tener una aproximación acertada a una situación que nosotros como ingenieros podemos llegar a enfrenter en la vida profesional.

## Referencias
* Jimmy flores. (2021, December 10). 3 SWITCH Y 1 ROUTER CREACIÓN DE 3 VLAN - TRONCAL [Video]. YouTube. https://www.youtube.com/watch?v=9NXdnr_n0Qc
* Eliezer De León. (2017, May 29). SUBNETEO VLSM (Capítulo IV) [Subneteo Clase B | 18,874 Hosts | Enlaces]. [Video]. YouTube. https://www.youtube.com/watch?v=uqVS_68-iwg
* Configuración de troncal de conexión para puertas de enlace de VoIP. (2022, March 12). Cisco. https://www.cisco.com/c/es_mx/support/docs/voice/h323/12432-trunk-config.html
* Juan M. Aranda. Cisco Switch - Basic configuration. Slides. Disponible en OneNote.
* Jeremy D. Cioara. Subnetting Examples [En línea]. Disponible en: https://bit.ly/3v6crhZ
* Jeremy D. MicroNugget: How to Select Subnet Sizes for VLANs [En línea]. Disponible en: https://bit.ly/3BuXHe