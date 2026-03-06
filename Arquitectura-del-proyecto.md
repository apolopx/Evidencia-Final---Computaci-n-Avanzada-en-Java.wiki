IMCApp sigue el patrón MVC (Model View Controller).

**Modelo**

Representa los datos de la aplicación.

Clases principales:

* Usuario.java

* RegistroIMC.java


**Controlador**

Maneja las solicitudes HTTP y la lógica del sistema.

Clases principales:

* LoginServlet.java

* RegistroServlet.java

* CalculoIMCServlet.java

* TestConexionServlet.java


**Acceso a datos (DAO)**

Estas clases se encargan de la comunicación con la base de datos.

* UsuarioDAO.java

* IMCDAO.java


**Utilidades**

Clases auxiliares para el funcionamiento del sistema.

* ConexionDB.java



**Servicios REST**

Permiten acceder al historial de IMC mediante una API.

* IMCResource.java

* JakartaRestConfiguration.java



**Vistas**

Las interfaces de usuario fueron desarrolladas con JSP.

* login.jsp

* registro.jsp

* index.jsp

* calculoIMC.jsp

* historial.jsp