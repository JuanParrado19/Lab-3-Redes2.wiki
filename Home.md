# PROCEDIMIENTO

## 1. Modificaciones
### a) SNPM
Para que solo los departamentos de tecnología y vicepresidencia tengan acceso a gestionar su respetivo router mediante SNMP, primeramente, se debe configurar el servicio SNMP en cada router de borde de sus intranets, los cuales son: “R1_BOG” y “R1_ESP”, al configurarlos se escribe los siguientes 2 comandos:

snmp-server community read RO

snmp-server community write RW

Aquí, como se puede observar se crea una comunidad con la palabra característica “read” la cual podrá solamente leer los datos del router, y aparte de eso se crea una comunidad con la palabra “write”, esta comunidad será capaz de leer y escribir los datos o configuraciones del router.

Después de crear estas comunidades SNMP en cada uno de los router se procedió a crear unos ACL para poder bloquear el tráfico de solicitudes por puerto (UDP), específicamente los puertos 161 y 162, como se mostrará en los siguientes comandos para la intranet ubicada en Bogotá:

ipv6 access-list BLOCK-SNMP

deny udp 2001:1200:A5:1::/64 any eq 161

deny udp 2001:1200:A5:1::/64 any eq 162

Como se observa se denegó el envió de informacion por medio de UDP para toda la porción de red 2001:1200:A5:1::/64 lo que corresponde a la vlan de ING para este caso de la intranet de Bogotá, y se permite el resto del tráfico con:

permit ipv6 any any

Después de crear este ACL, nos dirigimos a la interface fa0/1.50 la cual corresponde a la vlan de ING y se coloca este comando para asignar este ACL a la interface correspondiente de la vlan de ING:

ipv6 traffic-filter BLOCK-SNMP in

Para el caso de la intranet de España se realizará el mismo proceso pero realizando los cambios correspondientes a sus direcciones ipv6 como lo es 2001:1200:B5:1::/64 como la porción de red correspondiente a la vlan de tesorería.

### b) IPsec VPN
Inicialmente se deben configurar de las un tunel VPN que use del protocolo Ipsec, aunque para la configuración de este se deben configurar algunos servicios externos,  en este caso lo que estamos buscando es que los paquetes de datos se encapsulen en paquetes IPsec, que contienen encabezados y cargas útiles cifrados y autenticados. Esto garantiza que la información transmitida a través del túnel esté protegida contra el acceso no autorizado y la manipulación.

### IPSEC
IPsec es un protocolo de comunicación ampliamente utilizado para configurar conexiones seguras a través de una red. Este estándar establece las pautas y los mecanismos necesarios para asegurar que los paquetes de datos viajen de manera segura desde el origen hasta el destino. El objetivo principal de IPsec es garantizar la confidencialidad, la integridad y la autenticación de la información transmitida.

El funcionamiento de IPsec se basa en la codificación y descodificación de los datos en el origen y el destino, respectivamente. Cuando un paquete de datos sale del origen, es encapsulado y cifrado utilizando algoritmos criptográficos robustos. Esta codificación garantiza que los datos permanezcan confidenciales durante su tránsito por la red, de modo que solo el destinatario legítimo pueda acceder a ellos.

### VPN
Las VPN son un tunel privado virtual (Virtual Private Network), esta establece una conexión segura y encriptada entre dos puntos de una red, a través de una red pública no confiable, como en nuestro caso la red que simula el Internet.  
El túnel VPN IPsec garantiza la privacidad y la integridad de los datos transmitidos al crear una capa segura dentro de la red pública. Crea un canal de comunicación seguro entre los extremos del túnel basado en configuraciones que ya conocemos como los ACL, pero apoyándoos de otros servicios y componentes como:
* ### ISAKMP          
Este es un protocolo vital para el funcionamiento de la VPN, este se encarga de negociar los parametros de seguridad, autenticacion y cifrado entre los dispositivos, ademas de ofrecer una clave de cifrado. Este requiere una instalación especial en los routers ya que toca reiniciarlos una vez instalado. El comando del que nos apoyamos para esto fue
 
`license boot module c2900 technology-package securityk9`
 
* ### Transform Set 
Define los algoritmos de cifrado, autenticación e integridad utilizados para proteger los datos transmitidos a través de una conexión VPN.
 
* ###   Crypto Map
Un Crypto Map es una estructura de configuración que se aplica a una interfaz de red en un router. Lo usamos para especificar los Transform Sets a utilizar, el par con el que trabaja (el otro peer del túnel) con los que se va a establecer la conexión segura y las ACLs (Access Control Lists) que controlan qué tráfico se va a proteger.
 
* ### ACL
Las reglas que ya conocemos para determinar que paquetes pueden acceder basado en su destino, origen por normas preestablecidas.

La combinación de IPsec y el concepto de túnel VPN permite establecer conexiones seguras a través de redes no confiables, protegiendo la confidencialidad y la integridad de los datos transmitidos.

## 2 Servicios Adicionales

Como servicio adicional, solo se podria mencionar las rutas estáticas del laboratorio anterior, ya que los demás servicios eran necesarios para el funcionamiento correcto de la red como se solicitaba.

## 3 Validaciones SNMP
Para verificar la configuración de la creación correcta del servicio SNMP nos fijamos en la configuración antes mencionada, pero igual demostrada en la siguiente imagen:
 
![image](https://user-images.githubusercontent.com/63116950/236712045-7b8b0f07-0380-46af-9246-5b543519e533.png)

Esto como ejemplo en el router 1 de Bogotá se tienen las configuraciones de las comunidades del servicio SNMP. Ahora se adjuntarán pruebas de la conexión de un Pc de la vlan de tecnología hacia este router:

![image](https://user-images.githubusercontent.com/63116950/236712061-189fe1ef-2be2-4bbf-86b3-43a3e205e870.png)

 
Como se puede observar en la imagen se realiza la conexión hasta la direccion ipv6 de la vlan 99 del router, que es su default gateway. En este caso se hizo una operación tipo “get” del nombre del router, y la respuesta fue afirmativa. Ahora se realizará una operación del tipo “set”:

![image](https://user-images.githubusercontent.com/63116950/236712074-88ef3290-40b7-4fdc-8374-4307ab262ea5.png)
 

Como se puede observar el servicio de “set” fue correcto y se realizo un cambio al nombre del router que es tipo OctectString.

Como último ejemplo se mostrará un “get” desde un Pc en la intranet para su router de borde llamado “R1_ES”:

![image](https://user-images.githubusercontent.com/63116950/236712096-15b33cf2-5fc1-4dc7-b8c5-0f9da80a88fa.png)

Como se puede observar el servicio de “get” fue correcto.

## 4 Validaciones IPsec VPN

Para validar la configuración del tunel VPN con IPsec, debemos revisar como viaja el paquete y ver como se desarrolla por las capas del modelo OSI, por lo que enviamos un ping de Intranet Bogota a España, al cruzar por ISP debe usar del tunel protegido.  Para esto realizamos un PDU complejo y nos apoyamos del modo simulación.

<img width="726" alt="desconocido" src="https://github.com/JuanParrado19/Lab-3-Redes2/assets/88839008/0ef1fc49-9e82-4729-b8b9-a59fdd6a86df">

Inicialmente podemos observar como el paquete no se pierde y si logra hacer el ping, por lo que aun así al haber modificado el ya existente tunel la encriptación no genero ningún problema. 

<img width="489" alt="desconocido" src="https://github.com/JuanParrado19/Lab-3-Redes2/assets/88839008/14667635-0ccb-46b0-94d1-b2e548087c11">

Si vamos al router ISP_BOG podemos ver que cuando sale, define que usara Ipsec, lo encripta y lo manda por el serial que se configuro. Por lo que si funciona toda la configuración planteada y es segura en el Internet.

## 5 Conectividad Intranets

Access Control List (ACL)

Para la topología presentada podíamos usar de varios opciones de filtros de paquetes:
* Prefix-List: filtra a partir de una lista de prefijos basándose en un dirección de origen o destino.
* Route-Map: Permite filtrar flexiblemente para diferentes políticas de enrutamiento, las acciones mas destacadas son incluir permitir o denegar el tráfico, modificar rutas y establecer métricas de enrutamiento.
* Firewall: Un firewall es una herramienta de seguridad que se utiliza para proteger una red IPv6 al permitir o bloquear el tráfico en función de reglas predefinidas.

Y claramente las ACL para IPv6, que fue la seleccionada, ya que las anteriores mencionadas no cuentan con filtro por puerto, solamente route-map, pero esta es común para las políticas de enrutamiento. Además ya tenemos conocimientos previos de ACL, por lo que revisamos cuales son los cambio para hacer ACLs, pero en IPv6 donde cambiaba un poco el uso de los comando y las direcciones, pero en esencia funcionan muy parecido, por esto nos quedamos con este.
Diferencias que encontramos fue la aplicación, fue como se le asigna a cada interfaz, ya que no usamos del comando ‘access-group’ si no que usamos de ‘traffic-filter’ claramente este tiene antes un “prefijo” de ‘ipv6’ como en casi todos los comandos de esta versión. Además que requeríamos darle un nombre, a diferencia de IPv4 en donde al declararlo con nombre, requeríamos especificar si este iba a ser estándar o únicos, en este caso no requerimos específicas, se intuye que todos por defecto son extendidos por las funcionalidades que usamos de este. 
Al filtrar por protocolo HTTPs y el HTTP usamos el puerto por el que se accede a estos, en el caso del puerto 80, se usa HTTP, mientras que HTTPs el 443. 
Para la ubicación de los filtros los pusimos en los routers de cada país (R1_BOG, R1_ESP), tienen un vector para indicar si son de salida o de entrada en este caso los dos son de salida, además de la interfaz donde se ubica. 
Podemos observar esto en la siguiente figura: 

<img width="897" alt="image" src="https://user-images.githubusercontent.com/88839008/236710613-b05ef2c4-0bc0-46e7-a005-8f2a174b3742.png">

Para el R1 requerimos que solo unos paquetes de Ingeniería no lleguen al router si son por el puerto 80, por lo que se configura de la siguiente forma.
`ipv6 access-list ING_HTTP`

`ipv6 access-list ING_HTTP`

`deny tcp 2001:1200:A5:1::/64 any eq 80`

`permit ipv6 any any`

Se define el access-list con un nombre que sea sencillo de recordar, luego dentro de este configuramos inicialmente las limitaciones, ya que el orden en ACL es vital, se lee de arriba abajo, si permitimos primero todo el tráfico él nunca va a pasar de esta instrucción. En este se deniega por TCP (más adelante el puerto) y se pone el prefijo de de la subred en ipv6 con su respectiva longitud de prefijo, finalmente si se deniega a cualquier puerto igual al 80.
Finalmente se asigna a la interfaz fa0/0 se llama al ACL mediante el comando traffic-filter y se define que es de salida del router. 

`int fa0/0`

`ipv6 traffic-filter ING_HTTP out`

Repetimos este proceso para el R2_ESP Se deniega el acceso al mismo server por puerto 80 a los hosts de Tesorería, luego se bloquea el acceso de Vicepresidencia a todo el server, por lo que se bloquea toda la ipv6, no un puerto de ella, además se bloquea la ipv6 completa del server, no un prefijo. Luego los restantes pueden tener acceso.

`ipv6 access-list FILTRO_ESP`

`deny tcp 2001:1200:B5:1::/64 any eq www`

`deny ipv6 2001:1200:B5:2::/64 host 2001:1200:C5::2`

`permit ipv6 any any`

Por ultimo se asigna esta ACL al puerto se0/0/0 de salida.

`int se0/0/0`

`ipv6 traffic-filter FILTRO_ESP out`
## 6 Validaciones SNMP
Para validar el servicio de SNMP desde 2 diferentes computadores de diferentes vlans, en las 2 diferentes intranets, se tratarán de realizar la conexión con el servicio y se presentarán los resultados:
Intranet España, Pc 5:

![image](https://user-images.githubusercontent.com/63116950/236712330-e48f984e-dd01-40b4-b68c-94cda8b5edde.png)


Este Pc no debería tener acceso al servicio de SNMP, y como se puede observar en la imagen no tiene acceso a este servicio al no ser parte de la vlan a la cual le corresponde el manejo de esta intranet.

Intranet España, Pc 6:

![image](https://user-images.githubusercontent.com/63116950/236712347-55abcc4e-cc86-4438-a685-31deb3a894d1.png)

 
Este Pc al si pertenecer a la vlan de vicepresidencia si es capaz de acceder al servicio de SNMP del router de su intranet y realizar cambios si es necesario.

Intranet Bogota, Pc 1:

![image](https://user-images.githubusercontent.com/63116950/236712359-1ab5f8c0-63c6-4d01-b6fd-01bc965b2ad8.png)

 
Este pc, no hace parte de la vlan de tecnología la cual es la única con los permisos para realizar cambios en esta red, por lo cual no puede acceder a este servicio.

Intranet Bogotá, Pc 2:

![image](https://user-images.githubusercontent.com/63116950/236712374-295fcfea-6b2f-446e-90ec-f0ac3b89930a.png)

 
Este pc como si forma parte de la vlan de tecnología si puede acceder al servicio SNMP y realizar cambios a su red si es necesario.

## 7 Documentación Configuraciones


# RESULTADOS Y ANALISIS

## 1 Análisis para el correcto funcionamiento de la red empresarial

Para los servicios de enrutamiento necesarios para el funcionamiento de la red empresarial, se configuraron OSPFv2, OSPFv3, EIGRP ipv4 y EIGRP ipv6. Estos servicios se configuran a partir de las interfaces de los demás routers y de la subred a la cual estén asignados los puertos seriales de estos routers, y funcionan para poder enrutar los paquetes entrantes y salientes de las intranets o los servicios de la zona DMZ. De igual manera y para mantener el control de la red se implementó SNMP en los router borde de cada intranet. Podemos ver también que hay un protocolo de Tunneling el cual se configura en los router borde para poder tener una conexión entre ipv4 e ipv6. También tenemos una ACL la cual nos permite controlar el tráfico que entra a la intranet. También en el túnel creado se implementó IPsec para poder encriptar el envió de paquetes entre diferentes vlans. Por último, el servicio adicional que implementamos de las rutas estáticas para el correcto funcionamiento de los paquetes los cuales no tenían una ruta por donde ir y fueran correctamente direccionados.

## 2. Análisis bidireccional con el servidor web (Puertos 80 y 443)

Para el flujo bidireccional nos apoyamos de DPU complejos, en estos podíamos hacer un DPU hacia HTTP, o HTTPS dándonoslo la posibilidad de usar el modo simulación con DPUs en IPV6 con los puertos específicos, para esto debíamos especificar la dirección del servidor y la dirección del PC 1 o 2. 

### PC 2 ~ Puerto 80 (HTTP)

<img width="141" alt="image" src="https://user-images.githubusercontent.com/88839008/229963994-83e18945-bbd5-4150-ab37-8c2d5773702d.png">

Podemos ver como los paquetes viajan satisfactoriamente al R1, continúan al Switch para finalmente llegar al server, de acá salen devuelta al PC, dándole acceso a la Pagina web. Ya que se hicieron “pings” a la dirección IPV6, no vemos ninguna interacción con el DNS.

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229964024-4abb5c6b-59df-44c8-88e3-d04a1499cade.png">

<img width="89" alt="image" src="https://user-images.githubusercontent.com/88839008/229964033-e5d974f8-cfa6-45d7-addb-0869650ab1d8.png">

### PC 2 ~ Puerto 443 (HTTPS)

Vemos el mismo funcionamiento por HTTPS, ya que el PC2 hace parte de la VLAN Tecnología, donde tiene acceso por cualquiera de los puertos, por lo que el 443 también funciona. 

<img width="169" alt="image" src="https://user-images.githubusercontent.com/88839008/229964186-495b557c-7eab-49c7-8b6c-e179be3eb715.png">

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229964265-068b4a92-9da7-4cc2-9d6f-a91769c31978.png">

### PC 5 ~ Puerto 80 (HTTP)

<img width="212" alt="image" src="https://user-images.githubusercontent.com/88839008/229964370-1496da11-d1b9-4d18-9d3a-7f330a73cc15.png">

Creamos un PDU con las misma bases del anterior solo que desde el PC5, por lo que su dirección IPv6 cambia.

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229964395-062a472e-466c-4e2d-9a57-a25fa0d08012.png">

En este caso vemos que el paquete llega al Router de España, con intenciones de salir, pero la dirección del PC5 hace parte de la subred Tesoreria, por lo que esta no tiene acceso al servidor web por el puerto 80, solo por el puerto 443.

<img width="104" alt="image" src="https://user-images.githubusercontent.com/88839008/229964424-f2f2e205-08dc-43b8-8a58-c7d7a81b1fe2.png">

### PC 5 ~ Puerto 443 (HTTPS)

<img width="185" alt="image" src="https://user-images.githubusercontent.com/88839008/229964467-7cb7a5c2-19cb-4f91-bd1b-a3b8486d5c25.png">

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229964480-ac73db74-b53a-402f-8492-4875c3b3ff9b.png">

Podemos ver el DPU para este caso, y vemos como este ha sido el que ha generado más tráfico, ya que el paquete sale, llega al R1_ESP, donde este le permite seguir a ISP, en recuadro morado todo eso lo que ocurre detrás de ISP mediante IPv4 acá el proceso funciona por tunneling, ya que usa las dos versiones de IP al mismo tiempo, además dentro debe estar funcionando por protocolos de enrutamiento como EIGRP y OSPF redistribuidos, ya que toma el camino de Florida se intuye que es EIGRP, sale de ISP para llegar al router de Bogotá y finalmente al server, ahora repite todo el proceso devuelta, y llega al PC5 sin ninguna complicación.

<img width="83" alt="image" src="https://user-images.githubusercontent.com/88839008/229964500-9674bf6f-ca94-45f5-858c-8861a0d52dbb.png">


## 3. Análisis bidireccional con SNMP
Para el análisis bidireccional de los mensajes SNMP usaremos del PC1 (Ingeniería) y el PC6 (Tesorería), de los cuales el primero no cuenta con acceso a SNMP mientras que el segundo si, o sea Tesorería. 

### PC 1 Get y Set
Para la demostración usaremos el get, a este en su interfaz desde MIB Browser debemos de especificar la dirección del Router, por ser el PC1 es el Router 1 Bogota, luego buscamos algúna variable MIB de nuestro interés y la seleccionamos, en nuestro caso usaremos el nombre del dispositivo.

<img width="953" alt="Pasted Graphic 1" src="https://user-images.githubusercontent.com/88839008/236729713-a449e848-a766-431a-8d3d-29e6e8c51679.png">

<img width="725" alt="Pasted Graphic 3" src="https://user-images.githubusercontent.com/88839008/236729746-aef2b399-4ea8-4729-878e-174f36c6d0be.png">
<img width="125" alt="Pasted Graphic 5" src="https://user-images.githubusercontent.com/88839008/236729757-8a4c927c-cf7c-4bf5-8381-4c5df8d94506.png">

 
 Como podemos ver, en el momento en el que le damos get, el paquete viaja hasta el router, pero el Access List detecta que este no tiene acceso por ese puerto y lo devuelve sin ninguna información de la requerida. Si intentamos hacer un set cambiando cualquier valor obtendremos exactamente el mismo resultado. 

### PC 6 Get y Set
Se plantea el mismo esquema para el Get de esta Intranet, le damos la dirección del Router de España y nos basamos en la misma variable MIB del nombre, tal y como se ve en la figura. 

<img width="977" alt="Pasted Graphic 6" src="https://user-images.githubusercontent.com/88839008/236730082-1c57b762-5bbd-44d3-bea6-d86a2db68880.png">


En este caso vemos que durante todo el proceso que conlleva el tráfico de este, se mantiene como SNMP y en la entrada del ACL no hay ninguna interrupción ya que este si tiene acceso al Router.

<img width="837" alt="Pasted Graphic 7" src="https://user-images.githubusercontent.com/88839008/236730095-184ce6d3-1667-47d9-bd52-149b0a304c76.png">
<img width="136" alt="Pasted Graphic 9" src="https://user-images.githubusercontent.com/88839008/236730105-5c22d565-324a-4443-884d-28f67b6613ca.png">

Finalmente le devuelve el mismo paquete pero con la información requerida y una vez llega devuelta al PC6, este se la muestra en la interfaz grafica.

<img width="977" alt="Pasted Graphic 8" src="https://user-images.githubusercontent.com/88839008/236730190-8c1cdedb-c34f-4b15-bf32-0cf35b5a859e.png">


Ahora repitamos el proceso solo que con el get Con este al arreglar el Set le definimos que seguiremos manejando un String de Octeto y el valor lo cambiamos de R1_ESP a R1_ESP_PRUEBA como se muestra en la figura.

<img width="451" alt="Pasted Graphic 10" src="https://user-images.githubusercontent.com/88839008/236730216-0b88b512-5073-4a51-a159-7384c6549a83.png">

Ocurre el mismo trayecto que con el Get, y tambien lo acepta sin problema alguno, y al llegar vemos como el value cambio, pero la forma como comprobamos es yendo a la CLI del router y dando enter, desde aca vemos los cambios realizados al Router.
 

<img width="839" alt="Pasted Graphic 11" src="https://user-images.githubusercontent.com/88839008/236729880-ce35fa8f-3b4a-4728-b2ba-c8bc8b08ab00.png">

<img width="812" alt="desconocido" src="https://user-images.githubusercontent.com/88839008/236730356-68dcaafb-a608-4fab-88e3-9c29dec129a9.png">



# CONCLUSIONES
Para concluir hemos identificado que IPsec, las rutas preestablecidas y estáticas, la redistribución de protocolos de enrutamiento y el Tunneling son los protocolos más importantes para el desarrollo exitoso de este laboratorio. Su implementación ha asegurado la seguridad, conectividad y eficiencia en las comunicaciones, permitiendo llevar a cabo las actividades de forma satisfactoria y protegiendo la integridad de los datos en todo momento. 

Ademas de que identificamos patrones que ya hemos desarrollado en otras redes, como el hecho de que cuando nuestros paquetes navegan por Internet deben estar asegurados, y para esto termina siendo muy útil una VPN ya que esta establece una conexión segura y encriptada entre dos puntos de una red, a través de una red pública no confiable, como la ya mencionada Internet.

# REFERENCIAS

* danscourses. (2018, 22 febrero). Create an IPsec VPN tunnel using Packet Tracer - CCNA Security [Vídeo]. YouTube. https://www.youtube.com/watch?v=Z7LwU6H5IGE
