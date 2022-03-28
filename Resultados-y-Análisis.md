## Verifique que se haya asignado correctamente las direcciones IP a cada una de las interfaces NIC de los PCs. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada y documente lo encontrado. 

El comando TCP/IP utilizado fue el de IPCONFIG en cual me permite revisar las direcciones IP y también el resto de los datos registrados. Por lo tanto, se aplicó este comando en la command prompt de cada pc para verificar esta información como se observa en las siguientes imágenes: 

### PC 1 
>La tarjeta NIC FastEthernet0 tomo correctamente la IP 10.3.15.7 para el PC 1
![image](https://user-images.githubusercontent.com/78450717/160223979-4ba336a4-d1c7-4b08-a8ef-98c067d09455.png)

### PC 2 
>La tarjeta NIC FastEthernet0 tomo correctamente la IP 10.3.15.11 para el PC 2
![image](https://user-images.githubusercontent.com/78450717/160224180-516746fc-94e3-474c-a8ec-bcddf372d949.png)

### PC 3 
>La tarjeta NIC FastEthernet0 tomo correctamente la IP 10.3.15.16 para el PC 3

![image](https://user-images.githubusercontent.com/78450717/160224226-c74460a2-0e99-4fae-9c09-3658db0674ed.png)

### PC 4 
>La tarjeta NIC FastEthernet0 tomo correctamente la IP 10.3.15.12 para el PC 4
![image](https://user-images.githubusercontent.com/78450717/160224213-fa88d827-4a1c-4da5-ba46-3a6e3c9322fe.png)

### PC 5 
>La tarjeta NIC FastEthernet0 tomo correctamente la IP 10.3.15.24 para el PC 5

![image](https://user-images.githubusercontent.com/78450717/160224231-c12ea31a-32f0-4443-a123-98f6d8dec9f6.png)

### PC 6 
>La tarjeta NIC FastEthernet0 tomo correctamente la IP 10.3.15.17 para el PC 6

![image](https://user-images.githubusercontent.com/78450717/160224238-93d7f4c4-e66d-4d8b-a33f-b7dfd3f09abd.png)

Todos los pc cumplen con la IP asignada y cada uno de ellos también tienen correctamente asignada la mascara de subred 255.255.255.0 y el default Gateway 10.3.15.1

## Verifique que se haya asignado correctamente las direcciones IP y que estén activas cada una de las interfaces del router R1. ¿Qué comando CISCO debe utilizar? Capture la verificación realizada y documente lo encontrado

Para verificar las interfaces de FastEthernet0/1 y LoopBack0 que se configuraron en el router mediante el comando de cisco show IP inter br, nos muestra las interfaces activas y con la IP asignada correspondiente y que estén en funcionamiento mediante la información de la IP, el status actual y si el protocolo esta activo.

![image](https://user-images.githubusercontent.com/78450717/160224395-38743602-74f8-4319-b6e9-13d5348743a5.png)

Como se observa todos los datos cumplen los requisitos de la tabla de datos de IP asignada.

![image](https://user-images.githubusercontent.com/78450717/160326059-a75488f6-4256-4832-be5e-552c877e82ae.png)

## Verifique que haya conectividad entre las PCs pertenecientes a la red LAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? Capture la verificación realizada y documente lo encontrado. 

### Se utilizo el comando PING para verificar la conexión entre los pc, y para probar todos los casos posibles se realizó un ping dentro de dos pc conectados por el mismo switch y otro conectado a un pc de diferentes switches.

> Caso 1: PC4 a PC1
<br>

![image](https://user-images.githubusercontent.com/78450717/160224478-3b31a3a2-4ee2-4447-93a7-239c4ec006c7.png)

> Caso 2: PC4 a PC PC 6
<br>

![image](https://user-images.githubusercontent.com/78450717/160326704-593a793b-e614-4e36-95c0-b8b31ecfad93.png)

> Caso 3: PC6 a PC5
<br>

![image](https://user-images.githubusercontent.com/78450717/160224487-420a11b2-c9b4-4472-b0b5-a744d8628ac3.png)

> Caso 4: PC2 a puerta de enlace
<br>

![image](https://user-images.githubusercontent.com/78450717/160326466-de962772-6be7-459c-9aad-ff613301dc48.png)

Como se observa en la imagen los pc si tienen conexión a su puerta de enlace y esto es debido a que las puertas de enlace son las que se encarga de comunicar las redes traduciendo la direcciones IP por los tanto para que un pc pueda transmitir un paquete este debe pasar por la puerta de enlace, por lo tanto, todos los pc se les asigno su puerta de enlace mientras que tengan el mismo identifacor de red estaran conectados es esta.[1]



## Analice el tráfico generado en la LAN al verificar la conectividad de un PC a otro y de un PC al gateway. Justifique su análisis utilizando capturas con el simulador de Cisco Packet Tracer.

La simulación en Cisco Packet Tracer se realizo utilizando los pc 5 al pc 6.

![image](https://user-images.githubusercontent.com/78450717/160438387-6838ffcf-38be-48fb-8e5d-6451c675c408.png)

![image](https://user-images.githubusercontent.com/78450717/160448547-4e99233b-6252-4a34-ac5d-6e9bda2d1040.png)
![image](https://user-images.githubusercontent.com/78450717/160448810-85ae23a1-ada7-4475-af1f-85bc2b595436.png)
![image](https://user-images.githubusercontent.com/78450717/160453705-33cde4ef-22cd-49dd-b415-0ffdca460321.png)

Como se observa en los resultados dados por el simulador, el envió de paquetes hacia el pc 6 se realizó de forma exitosa.

![image](https://user-images.githubusercontent.com/78450717/160452550-815b1417-ddcf-44a5-8a0a-395ac000e606.png)

Para realizar un análisis más específico sobre el trafico de la red mediante el comando tracert nos genera un análisis del trafico de rutas que el paquete realizo para llegar hasta el pc 6, ya que verifica que el paquete se pueda enviar correctamente sin ningún fallo en el proceso.[2]

Por otra parte, se puede observar como el proceso se realiza de forma correcta al verificar el tráfico hacia el Gateway.

 
