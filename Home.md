**BIENVENIDO AL CUESTIONARIO CFL**

***

Si estás acabando bachillerato y no sabes que estudiar después, ¡este cuestionario está pensado para ti! 
![logo](https://github.com/aigora/twIQ_2021-consultoriocfl/blob/master/Wiki/logo.png)

A través de esta Wiki te vamos a enseñar a usar nuestro programa para que no tengas ningún problema con él. 
Se trata de un cuestionario a través del cual te recomendamos algunas carreras universitarias acorde a tus gustos.

En primer lugar, te dejamos un diagrama de flujo del programa para que puedas ver de qué trata y cómo funciona realmente:
![](https://github.com/aigora/twIQ_2021-consultoriocfl/blob/master/DiagramaCLF.png)

Al entrar al programa encontraras un menú de opciones:
![](https://github.com/aigora/twIQ_2021-consultoriocfl/blob/master/Wiki/men%C3%BA.png)
Este menú consta de 4 opciones:

* Si se elige la primera opción salen en pantalla las instrucciones como se muestra a continuación:

![](https://github.com/aigora/twIQ_2021-consultoriocfl/blob/master/Wiki/opcion1.png)

Los datos de los usuarios están recogidos en un vector de estructuras, siguiendo este modelo:

`struct Usuario {`

	`char nombre[N];`
	`char primer_apellido[N];`
	`char segundo_apellido[N];`
	`char correo_electronico[N];	`
	`char usuario[N];`
	`char contrasennya[N];`

`};`

* Los usuarios que no estén recogidos en dicho vector deberán registrarse para poder realizar el cuestionario, así como se muestra en la siguiente imagen:
![](https://github.com/aigora/twIQ_2021-consultoriocfl/blob/master/Wiki/opcion2.jpg)

* Una vez el usuario se haya registrado, podrá iniciar sesión como se muestra en la siguiente fotografía y comenzar el súper cuestionario:
![](https://github.com/aigora/twIQ_2021-consultoriocfl/blob/master/Wiki/opcion3.png)

El usuario debe recordar el nombre que elige y su contraseña debido a que si decide iniciar sesión y es incorrecto alguno de los dos datos no podrá realizar el cuestionario, como ocurre en el siguiente ejemplo:
![](https://github.com/aigora/twIQ_2021-consultoriocfl/blob/master/Wiki/error.png)
Esta comparación para comprobar que el usuario y la contraseña ya han sido registrados anteriormente se hace mediante dos funciones, estas funciones sustituyen el uso de la librería string, las hemos ejecutado de la siguiente forma:

`int compararString(char cadena1[], char cadena2[]){`
	`int resul = 0, i;`
	
	`if(longitudString(cadena1) != longitudString(cadena2)){`
		`return 1;`
	`}`
	
	`for(i = 0; i < longitudString(cadena1); i++){`
		`if(cadena1[i] != cadena2[i]){`
			`resul = 1;`
		`}`
	`}`
	
	`return resul;`
`}`

`int longitudString(char cadena[]) {`
	`int longitud = 0;`
	
	`while(cadena[longitud] != '\0') {`
		`longitud++;`
	`}`
	
	`return longitud;`
`}`

* Una vez el usuario haya iniciado sesión podrá empezar a contestar el cuestionario. Lo primero que debe elegir es la modalidad que mejor se adapte a él:
![](https://github.com/aigora/twIQ_2021-consultoriocfl/blob/master/Wiki/opcion3.png)

* Una vez elegida la modalidad, se le harán una serie de preguntas en las que el usuario deberá responder con un si o no, como se muestra en la imagen adjunta:
![](https://github.com/aigora/twIQ_2021-consultoriocfl/blob/master/Wiki/elegircarrera.jpg)

En la imagen anterior también podemos observar que una vez contestado si o no, el usuario va a obtener una posible carrera que puede estudiar y se adapta muy bien a sus aptitudes.

Posteriormente, adjuntamos los diagramas de flujo de las tres modalidades diferentes con sus correspondientes preguntas:
* Aquí podemos ver el de la modalidad de CIENCIAS
![](https://github.com/aigora/twIQ_2021-consultoriocfl/blob/master/Diagramas%20de%20flujo/Diagrama%20Preguntas%20opcion1.png)

* Después, observamos el de la modalidad de HUMANIDADES Y CIENCIAS SOCIALES
![](https://github.com/aigora/twIQ_2021-consultoriocfl/blob/master/Diagramas%20de%20flujo/Diagrama%20Preguntas%20opcion2.png)

* Y por último, podemos ver el diagrama de la modalidad de ARTES
![](https://github.com/aigora/twIQ_2021-consultoriocfl/blob/master/Diagramas%20de%20flujo/Diagrama%20Preguntas%20opcion3.png)

* Por ultimo, en el menú de opciones encontramos la opción 4, por la que todos los usuarios deberán pasar al terminar el cuestionario, de esta manera se guardaran sus datos en el fichero llamado usuario.txt, y tras el mensaje de despedida el programa se acaba.
![](https://github.com/aigora/twIQ_2021-consultoriocfl/blob/master/Wiki/opcion4.png)