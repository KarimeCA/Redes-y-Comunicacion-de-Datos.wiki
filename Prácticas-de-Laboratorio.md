Aquí encontrarás las prácticas de laboratorio realizadas a lo largo del semestre.


![image](https://user-images.githubusercontent.com/125594016/219454139-0225082e-69d9-4a45-b330-c5508e1f94af.png)


# Práctica 1   Red e Interconexión
Dentro de esta página se encuentra la documentación requerida de nuestra práctica 1 de laboratorio.

El objetivo de esta práctica consistía en resolver el siguiente problema:

¿Cómo permitir que Carlos Ronaldo y sus familiares puedan navegar por la página Web cisco.com, desde su casa, desde sus computadores personales y teléfonos celulares, utilizando una red y comunicación de datos?

Aquí, encontrará la documentación que da solución a la pregunta que nos propone esta práctica.

Como son:

* Elementos de Red
* Tipos de Redes
* Topologías
* Arquitecturas
* Servicios
* Modelos
* Protocolos

También encontrará las referencias de investigación utilizadas, nuestras conclusiones como equipo y finalmente los desafíos que enfrentamos para resolver este reto.

Los integrantes somos: 

* Amira Karime Calvo Alam
* Juan Diego Lemus Rey
* Santiago Romero Bohada

# Elementos de Red
En esta 1er práctica utilizamos varios elementos de red.

A continuación se encuentra qué son y los utilizados durante la solución.

## ¿Qué es un elemento de Red?

Una red de computadoras consta tanto de hardware como de software.  
En el hardware se incluyen: estaciones de trabajo, servidores, tarjeta de interfaz de red, cableado y equipo de conectividad.   
En el software se encuentra el sistema operativo de red (Network Operating System, NOS).

## Elementos de Red

### Servidores
Son aquellas computadoras capaces de compartir sus recursos con otros.  
Los recursos compartidos pueden incluir impresoras, unidades de disco, CD-ROM, directorios en disco duro e incluso archivos individuales.
Algunos de ellos son: servidor de discos, servidor de archivos, servidor de archivos distribuido, 
servidores de archivos dedicados y no dedicados, servidor de terminales, servidor de impresoras, servidor de discos compactos, servidor web y servidor de correo.  

### Switch
El switch no tiene configuración (salvo los switch configurables, que sólo se suelen utilizar en grandes redes).  
Los hay desde los más básicos de 5 puertos hasta 64 puertos. Se pueden conectar varios switch dentro de una red. Para ello suelen traer un puerto específico. Pero evidentemente necesitamos algo donde conectar nuestros cables de red, y ese algo son las tarjetas Ethernet.  

En la actualidad todas las placas base traen al menos una tarjeta Ethernet, pero en caso de no traerla (porque sea un equipo algo más antiguo o porque se nos haya estropeado), podemos instalar una tarjeta PCI Ethernet.  

![image](https://user-images.githubusercontent.com/125594016/219828867-a2fa58a5-6a35-40a2-927f-ac6f8202e8bc.png)

### Access Point
Los AP o WAP (Access point o Wireless Access point) También conocidos como puntos de acceso.  
Son dispositivos para establecer una conexión inalámbrica entre equipos y pueden formar una red inalámbrica externa (local o internet) con la que interconectar dispositivos móviles o tarjetas de red inalámbricas. Esta red inalámbrica se llama WLAN (Wireless local área network) y se usan para reducir las conexiones cableadas.

### Cableado
#### Cobre Straight-Through
El cable directo es un tipo de CAT5 con conectores RJ-45 en cada extremo y cada uno tiene el mismo pin out.  
#### Cobre Cross-Over
Un cable cruzado es un tipo de CAT en el que un extremo tiene una configuración T568A y el otro extremo tiene una configuración T568B.  

![image](https://user-images.githubusercontent.com/125594016/219829049-91191ea0-0658-47db-88a2-24272d64202f.png)


### Tarjeta de Interfaz de Red
La definición de la tarjeta NIC es muy simple, pero ¿para qué sirve una tarjeta de red y cuál es su función?  
Al funcionar como una interfaz en la capa[ TCP/IP], una tarjeta NIC puede transmitir señales en la capa física y paquetes de datos en la capa de red.  
No importa en qué capa se encuentre el controlador de interfaz de red, este actúa como intermediario entre el ordenador/servidor y la red de datos.   Cuando un usuario solicita una página web, la tarjeta LAN obtiene datos del dispositivo del usuario y los envía al servidor en Internet, y luego recibe los datos requeridos de Internet para mostrárselos a los usuarios.  
Hay bastante variedad de modelos, pero todos tienen en común que utilizan un slot PCI para conectarse al ordenador. Es el sistema más eficaz, pero también es el único que requiere una instalación física.

![image](https://user-images.githubusercontent.com/125594016/219828960-73444e8e-2cae-451d-853e-3e32c28cae2c.png)


## Modelo
En este caso utilizamos una red de tipo WLAN, debido a que nuestra red se compone de un Wireless Router, el cual permite la conexión con los dispositivos de la casa y así mismo se conecta al Switch que luego se conecta al internet y más. Es por esto que también pensar que es tipo de red WAN, debido a que no incluye las conexiones de solo la casa, sino que también abarca hasta el servidor del internet, y por esta razón ya no sería una red local, sino algo mucho mayor.

## Servicios

Para esta práctica utilizamos los siguientes servicios:

* Una ruta DNS
* Un proyecto web en HTML

### DNS
El sistema de nombres de dominio (DNS) es el directorio telefónico de Internet.  
Las personas acceden a la información en línea a través de nombres de dominio como nytimes.com o espn.com. Los navegadores web interactúan mediante direcciones de Protocolo de Internet (IP). El DNS traduce los nombres de dominio a direcciones IP para que los navegadores puedan cargar los recursos de Internet.  

Cada dispositivo conectado a Internet tiene una dirección IP única que otros equipos pueden usar para encontrarlo. Los servidores DNS suprimen la necesidad de que los humanos memoricen direcciones IP tales como 192.168.1.1 (en IPv4) o nuevas direcciones IP alfanuméricas más complejas, tales como 2400:cb00:2048:1::c629:d7a2 (en IPv6).  

![image](https://user-images.githubusercontent.com/125594016/219829312-22dc7453-dff6-4801-9ebc-a5eeb700b3bd.png)


## Arquitectura

Para la arquitectura usamos las capas principales de una red, como lo son:

* Capa Física
* Capa de enlace de datos
* Capa de red
* Capa de transporte
* Capa de sesión
* Capa de presentación
* Capa de aplicación

![image](https://user-images.githubusercontent.com/125594016/219828810-64ab5897-837c-42fe-9493-9c954e83eef5.png)

## Topologías de Red

La topología utilizada en esta práctica fue la de tipo: Estrella.

![image](https://user-images.githubusercontent.com/125594016/219829025-2b291ee2-d248-4ea5-9c8e-fe4f8f32356b.png)

Los nodos de la red están todos conectados a un nodo central.  

Utilizado en particular por las redes Ethernet actuales en RJ45, ahora es la topología de la mayoría de las redes.  
La función de este nodo central es garantizar la comunicación entre los distintos equipos de red.  

El nodo central suele ser un switch (conmutador) o un hubs (concentrador), aunque hoy en día suele ponerse siempre un switch.  
Las estaciones u ordenadores envían a este nodo central los datos que:

* Si el nodo central es un hubs, envía los datos a todos los demás puertos de la red (concentrador)  
* Si es un switch envía los datos solo al destinatario (conmutador).  

Recuerda: un switch recibe un paquete, lo procesa para determinar su dirección de destino y lo reenvía a la dirección de destino revelada.  

Lo importante es que para hablar con otra entidad u ordenador pasamos siempre por el equipo o nodo central.  
El cable entre los diferentes nodos se denomina “pares trenzados” porque este cable que conecta las máquinas al switch generalmente comprende 4 pares de hilos trenzados y termina con conectores denominados RJ45.  

Las ventajas de la red en estrella:  

* fácil adición de posiciones.  
* fácil localización de fallos.   
* desconectar una conexión no paraliza el resto de la red.  
* posible simplicidad del equipo a nivel de nodo: es el hub o switch el que es inteligente.  
* posible evolución jerárquica del material. Puede moverse fácilmente un dispositivo en la red.  

Los inconvenientes de la red en estrella:  

* más cara que una red de topología de bus (compra del switch y tantos cables como nodos)  
* Si el switch está defectuoso, toda la red está inactiva.  
* uso de múltiples routers switch para poder comunicarse entre diferentes redes o computadoras.  

## Tipos de Red

En esta práctica hicimos uso de la red tipo WLAN. 

### Wireless Connection (WLAN)
La única diferencia entre WLAN y LAN, es el medio de transmisión. Mientras que en la LAN hacemos uso de cables de par trenzado, o cables de fibra óptica, en la WLAN utilizamos el aire como medio de transmisión, es decir, hacemos uso de la tecnología Wi-Fi normalmente. En cuanto a los diferentes estándares que podremos utilizar en nuestros routers, actualmente hacemos uso de los estándares Wi-Fi 4, Wi-Fi 5, y si tu router es de última generación, es posible que utilice el nuevo estándar Wi-Fi 6. Dependiendo del equipo que tengamos, este podrá tener WLAN en una sola banda de frecuencias (normalmente 2.4GHz), podremos tener doble banda simultánea (2.4GHz y 5Ghz) e incluso podremos tener equipos con triple banda simultánea (2.4GHz, 5GHz con canales «bajos» y 5GHz con canales «altos»).  

Hoy en día es muy habitual hacer uso del estándar Wi-Fi 6, el cual incorpora muchas mejoras respecto a los anteriores para obtener la mejor experiencia de usuario posible, con Wi-FI 6 tendremos la tecnología OFDMA para subdividir el canal en canales más pequeños y poder exprimir al máximo el ancho de banda disponible, esto es ideal para puntos de acceso WiFi profesionales donde haya decenas de clientes conectados. También tenemos MU-MIMO, para enviar y recibir datos simultáneamente desde varios clientes WiFi a la vez, sin que tengamos que esperar un cierto tiempo o hasta que acaben los que ya están emitiendo.   
Por último, no debemos olvidar el BSS Coloring para reducir interferencias, el Beamforming para focalizar la señal WiFI en los clientes, e incluso el Target Wake Time que nos permitirá ahorrar energía en los clientes WiFi, ideal para los dispositivos IoT.

## Desafíos

Durante esta práctica tuvimos algunos retos que sobrepasar como lo fue al intentar usar un HomeWirelessRouter para asignar las IP mediante DHCP, pero no funcionó en ningún momento.  
Lo que nos llevó a cambiar por IP estáticas pero tampoco estaba funcionando como era esperado, por lo que finalmente optamos por usar un Access Point y logramos asignar las IP por medio de DHCP, cumpliendo así el objetivo inicial.

## Conclusiones

Podemos concluir que se necesitan diferentes protocolos en cada capa para que la comunicación de datos sea efectiva, también que cada elemento cumple su función específica y para tener una verdadera red interconectada son necesarios muchos dispositivos con funciones y servicios diversos que se complementan de formas y topologías distintas. Adicionalmente, esta práctica de laboratorio nos ayudó mucho a aprender, comprender nuevos temas, y afianzar los temas explicados en clase. Aprendimos acerca del funcionamiento de una red LAN, en este caso WLAN, y de los dispositivos que permiten esto. Switches, Servidores, Access Points y el cableado, fueron las principales piezas de este rompecabezas que logramos descifrar con mucho empeño, y así, entender por primera vez, como funciona realmente el internet.

## Referencias
https://www.cloudflare.com/es-es/learning/ddos/glossary/open-systems-interconnection-model-osi/  
https://sites.google.com/site/tecnocompu32/home/topologias-de-red  
https://incuatro.com/redes-informaticas/  
https://www.ymant.com/blog/que-es-un-ap-access-point-y-que-usos-y-modos-tiene/  
https://www.redeszone.net/tutoriales/redes-cable/lan-wlan-que-es-caracteristicas/  
https://www.guru99.com/difference-between-straight-through-crossover-cables.html#:~:text=Crossover-,Straight%2Dthrough%20cable%20is%20a%20type%20of%20CAT5%20with%20RJ,cable%20formats%20for%20network%20cables.  
