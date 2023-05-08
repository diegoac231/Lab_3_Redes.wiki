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

![image](https://user-images.githubusercontent.com/125577841/236724424-cb5fd3e6-889d-4eb8-bd4b-fc74b77afcc4.png)
![image](https://user-images.githubusercontent.com/125577841/236723423-9a14aed1-0e25-4781-bce6-94cba5999676.png)
![image](https://user-images.githubusercontent.com/125577841/236723512-acd42c61-6b10-411b-95bf-f55766bcdbad.png)
![image](https://user-images.githubusercontent.com/125577841/236723570-37d66a64-b431-49e6-ab91-e92494f6e8b2.png)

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


Para verificar conectividad entre las PCs de pertenecientes a la misma VLAN, se realiza ping desde la PC_0 a la PC_4, como este obtiene respuesta, significa que si tienen conectividad. 

<img width="1387" alt="Screenshot 2023-05-07 at 9 19 32 PM" src="https://user-images.githubusercontent.com/78186138/236720855-3bc4713e-01b1-4f99-93dd-af23f04d3d7e.png">


Los PCs tienen conectividad con su puerta de enlace, la cual es las interVLANs del router, y esto se puede comprobar haciéndole ping a su puerta de enlace, y como se ve en la figura, si tiene. 

<img width="1176" alt="Screenshot 2023-05-07 at 9 20 12 PM" src="https://user-images.githubusercontent.com/78186138/236721055-e53f22bd-0b45-49b1-b165-35b3718d282c.png">

Si existe conectividad entre PCs con diferente VLAN gracias al InterVLAN del router, pues este permite esta conexión ya que los switches no los pueden conectar entre diferentes VLAN y se puede ver en la siguiente imagen. (PC_0 a PC_5) 

<img width="1245" alt="Screenshot 2023-05-07 at 9 21 34 PM" src="https://user-images.githubusercontent.com/78186138/236721091-f4903638-594f-4734-b06f-034a4c0825a6.png">

Primero realizaremos ping a el Gateway de PC_0 
Como se ve en las imágenes, el paquete pasa por los switches y llega al router, en donde este responde ya que es su puerta de enlace, y con el chulo verde del paquete final, sabemos que tienen conexión. 

<img width="1103" alt="Screenshot 2023-05-07 at 9 24 12 PM" src="https://user-images.githubusercontent.com/78186138/236721169-754abd85-ed88-450c-8e39-a91576c9b439.png">
.
<img width="800" alt="Screenshot 2023-05-07 at 9 24 21 PM" src="https://user-images.githubusercontent.com/78186138/236721201-81e5b363-3ae5-45fe-b2a5-20d8a51f99e3.png">
.
<img width="800" alt="Screenshot 2023-05-07 at 9 24 28 PM" src="https://user-images.githubusercontent.com/78186138/236721211-d18b389b-83f5-4d84-b464-65718da5995c.png">
.
<img width="800" alt="Screenshot 2023-05-07 at 9 24 33 PM" src="https://user-images.githubusercontent.com/78186138/236721226-ec44ffa0-9e49-4125-89e9-1c050396937f.png">
.
<img width="800" alt="Screenshot 2023-05-07 at 9 24 38 PM" src="https://user-images.githubusercontent.com/78186138/236721231-b8f59b51-e601-415b-a906-bbc3187e975a.png">
.
<img width="800" alt="Screenshot 2023-05-07 at 9 24 33 PM" src="https://user-images.githubusercontent.com/78186138/236721313-d9ec64c2-ea74-4dcb-b3e0-4952dc6a7996.png">
.
<img width="800" alt="Screenshot 2023-05-07 at 9 24 28 PM" src="https://user-images.githubusercontent.com/78186138/236721328-5809e11c-5a3f-4981-99ac-e03ce78eeb3b.png">
.
<img width="800" alt="Screenshot 2023-05-07 at 9 24 21 PM" src="https://user-images.githubusercontent.com/78186138/236721334-83d3c0e5-c167-45c4-88fd-051997982c08.png">

![Image 7-05-23 at 9 25 PM](https://user-images.githubusercontent.com/78186138/236722631-6626b7d3-c3c6-4b87-a595-14907ba35cf5.jpg)


Ahora el ping entre dos computadores de misma VLAN (PC_1 y PC_5) 

Como se puede ver en las imágenes, el paquete pasa del primer PC, por los switches, hasta el PC_5, luego este devuelve el paquete por la misma ruta hasta llegar a la fuente y confirmar conexión. 

<img width="1103" alt="Screenshot 2023-05-07 at 9 24 12 PM" src="https://user-images.githubusercontent.com/78186138/236722153-f865189b-00a5-4989-85f4-bc59a7db478b.png">

<img width="800" alt="Screenshot 2023-05-07 at 9 22 56 PM" src="https://user-images.githubusercontent.com/78186138/236721419-7446ed3b-f016-48f3-bd79-adc43a686517.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 23 10 PM" src="https://user-images.githubusercontent.com/78186138/236721429-58a316ed-a44a-4506-baa5-f83fda12f442.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 23 30 PM" src="https://user-images.githubusercontent.com/78186138/236721435-04ce75f6-66d0-42cb-bac7-dd1192ae375d.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 22 56 PM" src="https://user-images.githubusercontent.com/78186138/236721496-6b20b6e7-b27a-4fce-ba80-4e2179faf735.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 22 42 PM" src="https://user-images.githubusercontent.com/78186138/236721507-d99e2c12-f8eb-43cd-b789-5c5b16879927.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 23 30 PM" src="https://user-images.githubusercontent.com/78186138/236721518-4cfb623f-42af-4705-89c1-1242a3d173fd.png">


Finalmente, el ping entre computadores con diferente VLAN (PC_0 y PC_5). 
Como se puede ver en las imágenes, el paquete pasa del primer PC, por los switches, hasta llegar a el router, pues este al tener las InterVLAN dirige el paquete al PC de destino y después de pasar otra vez por los switches, llega a su destino en donde es este devuelve el paquete por la misma ruta hasta llegar a la fuente y confirmar conexión.

<img width="1142" alt="Screenshot 2023-05-07 at 9 25 39 PM" src="https://user-images.githubusercontent.com/78186138/236721552-cb229efc-7b4e-4b1f-99c8-e7bffecbaa5d.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 24 21 PM" src="https://user-images.githubusercontent.com/78186138/236721572-c8d52781-05d9-4e98-96eb-8fe305bc62c8.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 24 28 PM" src="https://user-images.githubusercontent.com/78186138/236721583-8541cbd3-428c-447d-8fda-47a994530e71.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 24 33 PM" src="https://user-images.githubusercontent.com/78186138/236721595-518b8284-3c5e-4b4e-b1ea-dd6e797f3f89.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 24 38 PM" src="https://user-images.githubusercontent.com/78186138/236721613-d5660487-d671-46ae-8781-55ab29d71167.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 24 33 PM" src="https://user-images.githubusercontent.com/78186138/236721627-643d20cd-a90e-4ce0-ad5c-78b852e43316.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 24 28 PM" src="https://user-images.githubusercontent.com/78186138/236721631-65a313c1-efce-46b8-aa7f-7809f16b100c.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 26 13 PM" src="https://user-images.githubusercontent.com/78186138/236721639-b57cbcd6-b1c2-4f25-ac76-3996f5687168.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 24 28 PM" src="https://user-images.githubusercontent.com/78186138/236721650-5b85b04a-c298-4353-bcff-c3133e557a7c.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 24 33 PM" src="https://user-images.githubusercontent.com/78186138/236721657-1721e0ce-9de2-4b42-a5a4-44aae18ec414.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 24 38 PM" src="https://user-images.githubusercontent.com/78186138/236721665-80512967-6064-42f0-90b3-aa6cc42cf685.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 24 33 PM" src="https://user-images.githubusercontent.com/78186138/236721672-bd41ed95-00d4-4d72-9074-50e4c796eafc.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 24 28 PM" src="https://user-images.githubusercontent.com/78186138/236721684-bf422383-08c9-4350-85f2-7b89762975a9.png">
<img width="800" alt="Screenshot 2023-05-07 at 9 24 21 PM" src="https://user-images.githubusercontent.com/78186138/236721702-73fcfe20-c4e6-4982-bf02-04312faa76a4.png">

![Image 7-05-23 at 9 25 PM](https://user-images.githubusercontent.com/78186138/236722605-0878a44e-691f-4c45-a740-f6d6ac695a95.jpg)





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

## Actas de Reunión

Fecha y hora de inicio de sesión: sábado 29 de abril 1:30 pm

### Asistentes: 

* Valentina Rodriguez 
* Diego Andrés Ávila
* Felipe Alejandro Mendoza

### Tema para abordar: 

División de tareas y roles para la actividad.

### Desarrollo: 

1.	Valentina Rodriguez: cableado estructurado.
2.	Diego Andrés Ávila: configuración de dispositivos.
3.	Felipe Alejandro Mendoza: creación de redes y Subneteo.

Fecha y hora de inicio de sesión: jueves 4 de mayo 8:00 pm

### Asistentes: 

* Valentina Rodriguez 
* Diego Andrés Ávila
* Felipe Alejandro Mendoza

### Tema para abordar: 

Revisión del trabajo y verificar que todo estuviera completo.

### Desarrollo: 

En esta reunión revisamos nuestro trabajo en conjunto, explicando con detalles el trabajo que cada miembro realizo. Al tener esto listo terminamos en conjunto la documentación requerida para el GitHub y pulir los entregables.

## Referencias
* Jimmy flores. (2021, December 10). 3 SWITCH Y 1 ROUTER CREACIÓN DE 3 VLAN - TRONCAL [Video]. YouTube. https://www.youtube.com/watch?v=9NXdnr_n0Qc
* Eliezer De León. (2017, May 29). SUBNETEO VLSM (Capítulo IV) [Subneteo Clase B | 18,874 Hosts | Enlaces]. [Video]. YouTube. https://www.youtube.com/watch?v=uqVS_68-iwg
* Configuración de troncal de conexión para puertas de enlace de VoIP. (2022, March 12). Cisco. https://www.cisco.com/c/es_mx/support/docs/voice/h323/12432-trunk-config.html
* Juan M. Aranda. Cisco Switch - Basic configuration. Slides. Disponible en OneNote.
* Jeremy D. Cioara. Subnetting Examples [En línea]. Disponible en: https://bit.ly/3v6crhZ
* Jeremy D. MicroNugget: How to Select Subnet Sizes for VLANs [En línea]. Disponible en: https://bit.ly/3BuXHe