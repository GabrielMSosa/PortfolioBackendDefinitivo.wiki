##  ¿En qué sistema fue levantada la API?

* Windows 11 x64
* Servidor en MySQL en Clever Cloud
* Version de Java:
java 17.0.2 2022-01-18 LTS
Java(TM) SE Runtime Environment (build 17.0.2+8-LTS-86)
Java HotSpot(TM) 64-Bit Server VM (build 17.0.2+8-LTS-86, mixed mode, sharing)
* Netbeans 13.
* _Si o Si_ clonar repositorio **master** 

## ¿Qué dependencias vamos a utilizar?
Vamos a utilizar las dependencias que se muestran en la siguiente figura.
<img width="872" alt="image" src="https://user-images.githubusercontent.com/86896491/165017175-bce0194b-a505-424d-bfb2-c775f78d3ef1.png">
Ademas de estas dependencias debemos agregar 2 mas para poder implementar la seguridad con JWT, que son las siguientes.
* jaxb-api
* jjwt
Estas dependencias ya estan agregadas en el POM. Que se definen a continuación.

``` <dependency>
	  <groupId>io.jsonwebtoken</groupId>
	  <artifactId>jjwt</artifactId>
	  <version>0.9.1</version>
	 </dependency>
	 <dependency>
	  <groupId>javax.xml.bind</groupId>
	  <artifactId>jaxb-api</artifactId>
	  <version>2.3.0</version>
	 </dependency>
```
## ¿Comó poner en marcha la API?.
_Para poner en funcionamiento se va a tener que tener en cuenta ciertas consideraciones, que se detallaran a continuación._

1. Levantar el servidor en MySQL en Clever Cloud editando el siguiente archivo.
El archivo que vamos a modificar en nuestro proyecto es en Other Source ->src/main/resources ->default package -> application.properties, y agregaremos la configuración de nuestra base de datos para este caso en particular se utilizo la siguiente configuración:
```#application.properties

#application.properties
#------------------------------------------------------------------
#-------------------- Server Properties ---------------
server.port=${PORT:5000}
java.runtime.version=11
#--------------------- DB Connection Properties ------------------
#AutoLoading of driver class since JDBC 4
#spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver 
spring.datasource.url=jdbc:mysql://bhosqxswjiqsbi5xpeah-mysql.services.clever-cloud.com:3306/bhosqxswjiqsbi5xpeah
spring.datasource.username=u1j3pv1oidwug5bv
spring.datasource.password=CPwwzIFvGs9ZR4WQN5LN

#--------------------JPA Properties-----------------
spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=update
#spring.jpa.database-platform=org.hibernet.dialect.MySQL8Dialect

#------------------Security Specific Properties-------
app.secret.key=J@!gt*K
app.jwt.header=Authorization

```


2. La base de datos debe estar vacía y se va a crear sola la tabla según el repositorio que se hizo en el [modulo 4](https://github.com/GabrielMSosa/modulo4SQL) que se puede observar en el EDR. Esto hacemos con las anotaciones @oneToOne u @oneToMany
3. Si todo va bien se debería verse como en la figura de abajo. Donde la región verde corresponde a la propia compilación y la azul son impresiones de puntos de prueba en la API tras las consultas hechas pornuestro Fron End montado en Angular .
<img width="957" alt="image" src="https://user-images.githubusercontent.com/86896491/166164420-bfe3300a-b309-4ac3-868d-cac15b7005d0.png">

 




 



