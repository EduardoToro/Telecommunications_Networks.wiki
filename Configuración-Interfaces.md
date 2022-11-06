# Red Básica
Colocamos en Packet Tracer los siguientes dispositivos conectados mediante un cable de cobre (Copper):

![Interface 1](https://github.com/EduardoToro/Telecommunications_Networks/blob/main/Image/Interface_1.png)

Como se observa la conexión entre Laptop y switch es correcta pero entre switch y router no lo está debido a que este último pertenece a la capa nivel 3 por lo que se debe ejecutar la siguiente serie de comandos con el fin de “subir” la interfaz: 
* enable
* configure terminal 
* interface fastEthernet 0/0 
* no shutdown
* ip address 10.0.0.1 255.0.0.0
* exit
* Ctrl + z
* write

La ejecución de estos pasos se puede ver en la siguiente imagen: 

![Interface 1 Code](https://github.com/EduardoToro/Telecommunications_Networks/blob/main/Image/Interface_1_Code.png)

Para comprobar, revisamos la red configurada anteriormente y nos damos cuenta que ya funciona de manera correcta: 

![Interface 1 Visual Check](https://github.com/EduardoToro/Telecommunications_Networks/blob/main/Image/Interface_1_VisualCheck.png)

Con el comando "show run" podemos verificar el correcto funcionamiento mediante código: 

![Interface 1 Code Check](https://github.com/EduardoToro/Telecommunications_Networks/blob/main/Image/Interface_1_CodeCheck.png)



