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


  

## Desafios presentados y conclusiones
Podemos concluir que se necesitan de diversos cálculos y procedimientos para poder asignar de manera efectiva y concisa una red VLAN, como lo son, por ejemplo, el procedimiento de salvar 0s y 1s, el subneteo. Adicionalmente, esta práctica de laboratorio nos ayudó mucho a aprender, comprender nuevos temas, y afianzar los temas explicados en clase. Aprendimos acerca de la creación y el funcionamiento de una red VLAN, el subneteo.