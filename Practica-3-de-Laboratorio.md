# Subneteo, Configuración y simulación de LAN basada en IPv4

# PROCEDIMIENTO, RESULTADOS Y ANÁLISIS
A continuación se describen los pasos para la realización de la práctica de laboratorio #3

Para iniciar con la práctica, montamos la topología fisica en Cisco Packet Tracer. Utilizamos los modelos de Switch Cisco Serie 2960 y Roter Cisco 2811.
Después continuamos con el cálculo de las direcciones IP reemplazando las X por 5 o sumandolo, ya que ese es el numero asignado a nuestro grupo. La IP quedó:  
128.15.0.0 255.255.0.0  
Tambien salvamos los ceros de la red original y miramos cuales cumplían con los requisitos dados por la practica (VLAN 20, 35 y 40 requieren 950 clientes cada una y para las VLAN 55, 99 requieren 254 clientes.  
Para las que requieren 950 clientes utiizamos el /22 y para las que requieren 254 clientes el /24.  
Con este numero de hosts obtenemos el rango de estas subredes:  

![image](https://user-images.githubusercontent.com/125594016/236840824-de7ce7c6-edcd-462f-bfa4-f020c701d95b.png)  

Con esto asignamos los nombres y puertos correspondientes.  

Ahora con las datos obtenidos generamos la siguiente tabla:  
![image](https://user-images.githubusercontent.com/125594016/236841621-8435d7da-17db-4182-b111-59e712b03522.png)  

Continuamos con la configuracion de los switches y la verificación de la correcta asignación de IPs. (Se utiliza el comando ipconfig).  
Para hacerlo debemos ir a desktop y luego al command prompt.  
En las siguientes imagenes podemos apreciar la verificación de cada una de las asignaciones IPs.  

![image](https://user-images.githubusercontent.com/125594016/236845429-28a1302c-a7cc-4e7e-ab50-a516209ef110.png)

A continuación creamos las VLANs:  
![image](https://user-images.githubusercontent.com/125594016/236847620-daf6e35b-1440-434d-a4c4-0547b70d9c4d.png)  

Verificamos que se hayan creado y configurado correctamente las VLANs, realizando pruebas de ping con el envío de pauquetes y comuniacion entre VLANs.

Después, configuramos la comunicación interVLANs en la topología de red.  
Con los siguientes datos:  
Router>enable  
Password: cisco  
Router#config t  
Router(config)#interface FastEthernet0/0.20  

Para cada VLAN (20, 35, 40, 55, 99) son 5 subinterfaces  

Finalmente verificamos la conectividad entre las PCs pertenecientes a la misma VLAN.  
La demostración de esto, puede encontrarlo en el siguiente video que grabamos para la práctica:  

[Laboratorio #3. Comprobación de Ping.](https://youtu.be/c7Mnwctt-pE)  


## Desafíos presentados y conclusiones
El desafío mas importante que presentamos a lo largo del desarrollo de esta práctica, fue configurar las subinterfaces del router, lo cual solucionamos trabajando en equipo y también consultando con otros compañeros su perspectiva acerca del problema.  

Podemos concluir que se necesitan de diversos cálculos y procedimientos para poder asignar de manera efectiva y concisa una red VLAN, como lo son, por ejemplo, el procedimiento de salvar 0s y 1s, el subneteo. Adicionalmente, esta práctica de laboratorio nos ayudó mucho a aprender, comprender nuevos temas, y afianzar los temas explicados en clase. Aprendimos acerca de la creación y el funcionamiento de una red VLAN, el subneteo.


## Referencias  

* Cisco Packet Tracer Essentials  

● Juan M. Aranda. Cisco Switch - Basic configuration. Slides. Disponible en OneNote.

● Jeremy D. Cioara. Subnetting Examples [En línea]. Disponible en: https://bit.ly/3v6crhZ

● Jeremy D. MicroNugget: How to Select Subnet Sizes for VLANs [En línea]. Disponible en: https://bit.ly/3BuXHeV