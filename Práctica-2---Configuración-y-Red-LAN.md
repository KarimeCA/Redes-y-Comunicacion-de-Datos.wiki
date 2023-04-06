# 1. Síntesis de montaje, configuración y verificación del funcionamiento de la topología en Cisco Packet Tracer
Para el desarrollo de esta práctica, comenzamos con la construcción de la topología propuesta dentro del documento de instrucciones de la práctica.
La topología queda de la siguiente forma: 

![image](https://user-images.githubusercontent.com/125594016/230133494-14a5ee20-506f-4760-bb62-97b22a2c92c9.png)

Después se procedió a realizar la configuración básica de los Switch, como del Router, utilizando los pasos a seguir vistos en clase.  
![image](https://user-images.githubusercontent.com/125594016/230126580-ac12b615-53cb-4341-aa3c-13c0826a2c47.png)

Tambien se hicieron las configuraciones de direcciones de IP respectivas, acorde a la tabla 1  
![image](https://user-images.githubusercontent.com/125594016/230127076-6d0d70c3-a780-4c58-bf34-641fff8195c0.png)  
Donde la X, fue un numero asignado a cada grupo. En nuestro caso fue el 5.

Se crearon las VLANs necesarias acorde al procedimiento visto en clase, además de su correcta configuración, como lo indica la Tabla 2.  
![image](https://user-images.githubusercontent.com/125594016/230131935-71ea4d36-68b3-4210-9549-6650064ad90b.png)


# 2. Resultados de configuración y verificación de  funcionamiento  de  la  topología

Al construir la topología y posteriormente la configuración básica de los Switch y Router, a continuación podemos observar el cambio de hostname así como las VLANs asignadas a los puertos físicos.  
Switch 1:  
![image](https://user-images.githubusercontent.com/125594016/230134175-371faf88-de02-47f6-accd-f55831c85830.png)  

Switch 2:  
![image](https://user-images.githubusercontent.com/125594016/230134273-70ec7cbd-122a-4adf-9e96-21e455df9fee.png)  

Switch 3:  
![image](https://user-images.githubusercontent.com/125594016/230134360-91d8cee7-b25e-431e-bbd8-91612105ce6b.png)

Al realizar la asignación de direcciones IP con respecto a la tabla antes mencionada, obtuvimos las siguientes evidencias de que las asignaciones se realizaron correctamente.

![image](https://user-images.githubusercontent.com/125594016/230137574-9cafefdc-c78c-4206-a4a1-256c26fa8fef.png)  
![image](https://user-images.githubusercontent.com/125594016/230137615-b17359ed-d206-460b-be48-955a899debf4.png)  
![image](https://user-images.githubusercontent.com/125594016/230137660-50df9ce1-e043-4528-965b-2509b41d9126.png)  
![image](https://user-images.githubusercontent.com/125594016/230137688-b3b78940-7515-48eb-8764-ec75ac6e7794.png)  
![image](https://user-images.githubusercontent.com/125594016/230137732-f2ce58f7-4d79-4e9e-822f-667c2bf50790.png)  
![image](https://user-images.githubusercontent.com/125594016/230137780-e14dd275-d06c-4e16-aafc-107dd78874ae.png)  


Para la creación y configuración de las VLANs, se utilizaron los siguientes comandos: 

![image](https://user-images.githubusercontent.com/125594016/230135529-4afda561-8cb8-49b2-b2da-18b5b0493a0d.png)  
![image](https://user-images.githubusercontent.com/125594016/230135592-fee023cc-7be2-4de0-a192-70d82ae83c10.png)


# 3. Respuestas a  las  preguntas  formuladas  en  la  sección  de procedimiento
**3.1.** Verifique que se haya asignado correctamente las direcciones IP a cada una de las interfaces NIC de los PCs. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.
<br>
**Respuesta:** Para esto utilizamos el comando "ipconfig" en cada uno de los PCs para verificar que esten bien las direcciones.
![](https://user-images.githubusercontent.com/101849042/230223667-c36aec0b-ffb5-48cf-a2a0-6fd51aa89f2d.png)
![](https://user-images.githubusercontent.com/101849042/230224065-7f7fd7a9-5bab-48fd-a0d4-d31458594251.png)
![](https://user-images.githubusercontent.com/101849042/230224082-023545b6-5b03-4b79-94d6-257b60b0d024.png)
![](https://user-images.githubusercontent.com/101849042/230224093-1eb13b44-7a86-46c0-baea-6b5d73a9521e.png)
![](https://user-images.githubusercontent.com/101849042/230224104-520c8ea4-2a89-4f1d-ae9c-68373c514c5b.png)
![](https://user-images.githubusercontent.com/101849042/230224120-c971d38c-6b85-4fda-80e3-bfe89caa2dd0.png)
<br>
**3.2.** Verifique  que  se  hayan  creado  y  configurado  correctamente  las  VLANs.  ¿Qué  comando  CISCO  debe utilizar? Capture la verificación realizada.
<br>
**Respuesta:**

# 4. Retos   presentados   durante   el   desarrollo   de   la   práctica

Durante la práctica, tuvimos que afrontar distintos retos como lo fue la comunicación  de equipo, para resolver un problema en conjunto.
También tuvimos que repasar las notas de clase acerca de la configuración básica de Cisco Packet Tracer.
A la hora de realizar las configuraciones de la creación y configuración de las VLANs, tuvimos que revisar en un par de ocasiones los comandos y pasos correctos a seguir para poder hacer satisfactoriamente la actividad.

# 5. Conclusiones y Recomendaciones

En conclusión, esta práctica nos ayudó mucho a afianzar y entender bien los conceptos ya vistos en clase. Adicionalmente nos permitió probarnos con los retos y dificultades que presentó la actividad, lo cual nos ayudó mucho a mejorar. Conceptos como la configuración de una VLAN, e IPs fueron los mejor aprendidos, y estamos seguros que nos ayudarán en un futuro para nuestra carrera profesional. 