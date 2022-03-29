## Construcción de la topología lógica a través de la topología física:  

Con el fin de realizar la topología lógica pedida en la guía a través de la topología física, es necesario identificar los equipos necesarios los cuales con los PCs 1,2,3,4,5,6, los switches 1,2 y 3 el router 1, además en necesario agregar un rack el cual debe contener un power distribution device, un panel de interconexión, un Switch CISCO Serie 2960 (Switch 3) y un Router Cisco 2811.  


Una vez identificados los dispositivos en necesario realizar el cableado correctamente, primero conectaremos todos los PCs mencionados anteriormente a su Jack 2 correspondiente, luego conectamos el PunchDown 2 de cada uno hacia el PunchDown de igual número en el patch panel B, despues para los PCs 1,2 y 4 se debe conectar desde el Jack de igual número del patch panel B hacia la interfaz de fast ethernet del switch 1, ahora para los PCs 3,5 y 6 se debe conectar desde el Jack de igual número del patch panel B hacia el panel de interconexión para así llegar al rack 3 y luego conectar hacia la interfaz de fast ethernet del switch 3. Ahora para conectar los switches 1 y 3 al switch 2 conectamos desde la interfaz de fast ethernet hacia el panel de interconexiones y desde ahí nos conectamos a la interfaz de fast ethernet del switch 2. Por ultimo para conectar del switch 2 al router 1 utilizamos la interfaz de fast ethernet para conectarlo al panel de interconexión y conectarlo a la interfaz de fast ethernet del switch 2. 

 

## Configuración de los dispositivos: 

### PCs: 

Para configurar los PCs abrimos la pestaña del PC dándole click a este, nos dirigimos a la pestaña “Desktop” y abrimos la pestaña de “IP Configuration”, en esta pestaña en la sección “IPV4 Configuration” colocamos el IP Address, Subnet Mask y Default Gateway correspondientes según la tabla. Podemos destacar que la máscara de subred y el default Gateway y la sección de red de la direccion IP son las mismas para todos los PC.  

 

### Switchs: 

Para configurar los switches es necesario conectar una laptop a la interfaz de consola del equipo, abrimos la pestaña de la laptop dándole click a esta, nos dirigimos a la pestaña “Desktop” y abrimos la pestaña de “Terminal”, en esta esta utilizamos el comando enable para entrar al modo EXEC privilegiado el cual nos permitirá utilizar comandos de control, configuración y administración del dispositivo, a partir de aquí utilizamos el comando configure terminal, ya dentro de la configuración utilizamos el comando hostname seguido del nombre de nuestra elección, luego utilizaremos el comando enable secrete seguido de una contraseña para asegurar el modo EXEC privilegiado, para asegurar el modo EXEC usamos los comandos line console 0, paswword seguido de una contraseña y login, de igual manera para asegurar el Telnet remoto usamos los comandos comandos line vty 0 15, paswword seguido de una contraseña y login, luego para salir de la configuración de las líneas usamos el comando exit y para asegurar todas las contraseñas en el archivo config usamos el comando  service password-encryption y para mostrar notificaciones usamos el comando banner motd seguido de los dos mensajes deseados y ya por ultimo guardmos todas las configuraciones con el comando copy running-config startup-config.[1][2]

 

### Router: 
Para configurar nuestro router primero es necesario conectar una laptop a la interfaz de consola del equipo, abrimos la pestaña de la laptop dándole click a esta, nos dirigimos a la pestaña “Desktop” y abrimos la pestaña de “Terminal”, en esta utilizamos el comando enable para entrar al modo EXEC privilegiado el cual nos permitirá utilizar comandos de control, configuración y administración del dispositivo, a partir de aquí utilizamos el comando configure terminal, ya dentro de la configuración utilizamos el comando hostname seguido de el nombre de nuestra elección, luego utilizando el comando interface seguido de la interfaz que se desea configurar, luego escribimos el comando ip address seguido de la IP del router y su mascara de subred, para finalizar utilizamos el comando no shutdown para habilitar la interfaz que recién configuraos (Todas las interfaces en cisco están deshabilitada por defecto).[4][3]

 
Para configurar la interfaz de software loopback seguimos de los pasos anteriormente mencionados. 