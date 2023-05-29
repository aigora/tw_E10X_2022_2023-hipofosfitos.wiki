**¡Bienvenido a nuestra Wiki!**

**ELECTRO SPEED** es nuestro proyecto más innovador. 
Está enfocado a grandes y pequeñas empresas eléctricas españolas.

Con los datos que estas empresas recogen anualmente hemos querido hacer un programa que permita a cualquier trabajador autorizado modificar o simplemente leer los datos recogidos.

Para ello primero hemos creado una función de registro que nos permite saber si el usuario conoce el nombre y la contraseña a introducir o lo que es lo mismo si es un usuario autorizado al programa o no. ¡Dispones de 10 intentos para acceder a dicho programa!

<img width="899" alt="Captura de pantalla 2023-05-28 a las 18 13 02" src="https://github.com/aigora/tw_E10X_2022_2023-hipofosfitos/assets/130755295/249dc815-3f77-4c3f-bbf0-ba639dec8df9">

Después con el fichero de datos proporcionado por la empresa lo leemos, escaneamos e imprimimos. De esta forma el usuario puede ver por pantalla todos los datos iniciales y pensar que quiere hacer con ellos.

Hemos ido leyendo e imprimiendo el fichero por tipos de energía. Como se puede apreciar en este ejemplo de Energía Hidráulica:

<img width="109" alt="Captura de pantalla 2023-05-28 a las 18 20 22" src="https://github.com/aigora/tw_E10X_2022_2023-hipofosfitos/assets/130755295/c8839095-5d1a-4977-b2ac-d4e125f90fe9">

El siguiente paso es que el usuario elija con que datos quiere trabajar. Para esto a parte de darle las opciones en el terminal hemos almacenado la información del fichero en vectores.

<img width="1164" alt="Captura de pantalla 2023-05-28 a las 18 25 22" src="https://github.com/aigora/tw_E10X_2022_2023-hipofosfitos/assets/130755295/e41857a5-ddfd-47dd-962b-cbf5a7f9b8ad">

Una vez que el usuario decide el tipo de energía debe elegir si solo quiere leer o si desea modificar dichos datos.

Si elige la lectura, se imprimen los datos elegidos y al pulsar la tecla 'w' se limpia la consola y le preguntamos si quiere cerrar el programa o reiniciarlo.

En cambio, si elige modificarlos le ofrecemos el siguiente menú:
1. Ordenar los datos.
2. Calcular estadísticas. 
3. Obtener el valoras alto.
Para esto hemos utilizado las siguientes funciones.

<img width="170" alt="Captura de pantalla 2023-05-28 a las 18 32 37" src="https://github.com/aigora/tw_E10X_2022_2023-hipofosfitos/assets/130755295/abb4021e-a129-49b6-99e6-45f24b56d252">

<img width="314" alt="Captura de pantalla 2023-05-29 a las 18 52 12" src="https://github.com/aigora/tw_E10X_2022_2023-hipofosfitos/assets/130755295/358b09c7-1e2b-41d3-8eb2-3581f25d6871">

<img width="367" alt="Captura de pantalla 2023-05-29 a las 22 17 57" src="https://github.com/aigora/tw_E10X_2022_2023-hipofosfitos/assets/130755295/0456c7d6-59e6-4836-97bd-81a56bbe9411">

Después de realizar lo que el usuario ha pedido, presionando la tecla 'w' + 'Enter' se limpia la consola y le preguntamos si quiere cerrar el programa o reiniciarlo.	

Para ello utilizamos esta función y el siguiente bucle.

<img width="396" alt="Captura de pantalla 2023-05-29 a las 18 54 21" src="https://github.com/aigora/tw_E10X_2022_2023-hipofosfitos/assets/130755295/df8ca36e-0222-4638-9b7d-464a07659e8d">

<img width="439" alt="Captura de pantalla 2023-05-29 a las 19 00 16" src="https://github.com/aigora/tw_E10X_2022_2023-hipofosfitos/assets/130755295/22f91482-33ba-4c5b-8bc9-6af43f781e09">

**Esperamos que te haya gustado nuestro proyecto y que pronto te unas al equipo ELECTRO SPEED.**
