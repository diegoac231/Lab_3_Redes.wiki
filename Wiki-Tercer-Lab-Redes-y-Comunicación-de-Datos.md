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