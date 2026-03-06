La aplicación utiliza una base de datos Oracle con dos tablas principales:


**Tabla usuarios**

Almacena la información de los usuarios registrados.

Campos principales:

* id_usuario

* nombre

* edad

* genero

* estatura

* username

* password



**Tabla registros_imc**

Almacena los cálculos de IMC realizados por los usuarios.

Campos principales:

* id_registro

* peso

* imc

* clasificacion

* fecha

* id_usuario

Existe una relación uno a muchos entre usuarios y registros_imc.

Un usuario puede tener varios registros de IMC.