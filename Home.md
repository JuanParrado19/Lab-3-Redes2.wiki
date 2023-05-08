# PROCEDIMIENTO

## 1
### a
### b
## 2
## 3
## 4
### 4. Access Control List (ACL)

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
## 5
## 6
## 7


# RESULTADOS Y ANALISIS

## 1
## 2
## 3


# CONCLUSIONES

# REFERENCIAS
