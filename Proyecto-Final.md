Este proyecto final busca que el estudiante ponga en práctica todos los conceptos adquiridos durante la asignatura y fortalezca sus habilidades de resolución de problemas e investigación, configuración e implementación de redes de área hogar y Campus utilizando la sala de redes emulada en Packet Tracer.

# Procedimiento

Para iniciar con el proyecto, montamos la topología fisica y logica en Cisco Packet Tracer. Después continuamos con el cálculo de las direcciones IP reemplazando las X por 5 o sumandolo, ya que ese es el numero asignado a nuestro grupo. La IP quedó:
* Red Campus: 128.15.0.0 255.255.0.0  
* WAN (enlace serial y Cloud): 11.130.7.0/24.  
* LAN de Servidores: 209.175.55.0/24.  
* LAN de Mi casa “inteligente”: 192.168.5.1/16.

![image](https://github.com/KarimeCA/Redes-y-Comunicacion-de-Datos/assets/125594016/85b789e1-2b9e-4e94-a8d9-3dfc54775d5a)


A continuación le asignamos una IP a todos y cada uno de los dispositivos, para posteriormente comprobar la comunicación dentro de la VLAN.  

![image](https://github.com/KarimeCA/Redes-y-Comunicacion-de-Datos/assets/125594016/681916f1-3605-4cce-af1b-f2c540c72893)

Acto seguido configuramos el default gateway y comprobamos la comunicacion entre diferentes VLANs.

![image](https://github.com/KarimeCA/Redes-y-Comunicacion-de-Datos/assets/125594016/fc5f3982-3dac-4211-8b75-a6638d413c0a)  

Hicimos la configuración del DNS server (Domain Name System) y del web server, para poder crear y acceder a la página jsk.net por medio del protocolo HTTP.  



# Conclusiones

Podemos concluir que se necesitan diferentes protocolos y configuraciones para que una red de trafico de datos pueda ser efectiva, la creación de VLANs, servidores, y la utilización de los diversos protocolos y mecanismos que existen, son parte fundamental e importante de lo que aprendimos a lo largo del semestre y aplicamos en este proyecto. Es por esto que este proyecto y todo el curso en general, nos ayudó mucho a aprender y comprender nuevos temas, ademas de afianzar los temas explicados en clase y fuera de ella. 

# Retos Presentados

A lo largo del desarrollo de este proyecto presentamos un reto en especifico en el que no pudimos configurar el router a la Wide Access Network (WAN), por lo que lo que únicamente estaban funcionando correctamente las LANs.


# Referencias

* Cisco Packet Tracer Essentials  
* Juan M. Aranda. Cisco Switch - Basic configuration. Slides. Disponible en OneNote.