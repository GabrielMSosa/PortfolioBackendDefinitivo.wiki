##  ¿En qué sistema fue levantada la API?

* Windows 11 x64
* Servidor en MySQL utilizando XAMP
* Version de Java:
java 17.0.2 2022-01-18 LTS
Java(TM) SE Runtime Environment (build 17.0.2+8-LTS-86)
Java HotSpot(TM) 64-Bit Server VM (build 17.0.2+8-LTS-86, mixed mode, sharing)
* Netbeans 13.

## ¿Qué dependencias vamos a utilizar?
Vamos a utilizar las dependencias que se muestran en la siguiente figura.
<img width="872" alt="image" src="https://user-images.githubusercontent.com/86896491/165017175-bce0194b-a505-424d-bfb2-c775f78d3ef1.png">
Ademas de estas dependencias debemos agregar 2 mas para poder implementar la seguridad con JWT, que son las siguientes.
* jaxb-api
* jjwt
Estas dependencias ya estan agregadas en el POM. Que se definen a continuación.

` <dependency>

	  <groupId>io.jsonwebtoken</groupId>

	  <artifactId>jjwt</artifactId>

	  <version>0.9.1</version>

	 </dependency>

	 <dependency>

	  <groupId>javax.xml.bind</groupId>

	  <artifactId>jaxb-api</artifactId>

	  <version>2.3.0</version>

	 </dependency>
`



## ¿Comó poner en marcha la API?.
_Para poner en funcionamiento se va a tener que tener en cuenta ciertas consideraciones, que se detallaran a continuación._

1. Levantar el servidor en MySQL con el nombre de la base de datos que podemos definirla o usar la que explicaremos a conitinuación.
El archivo que vamos a modificar en nuestro proyecto es en Other Source ->src/main/resources ->default package -> application.properties, en la linea 10 `spring.datasource.url=jdbc:mysql://localhost:3306/portfoliosqljwtjpa`. Si creamos nuestra DB con el nombre _portfoliosqljwtjpa_ no debemos modificar nada en caso contrario debemos sustituirla.
2. La base de datos debe estar vacía y se va a crear sola la tabla según el repositorio que se hizo en el [modulo 4](https://github.com/GabrielMSosa/modulo4SQL) que se puede observar en el EDR. Esto hacemos con las anotaciones @oneToOne u @oneToMany
3. Si todo va bien se debería verse como en la figura de abajo. Donde la región verde corresponde a la propia compilación y la azul son impresiones de puntos de prueba en la API tras las consultas hechas pornuestro Fron End montado en Angular .
<img width="980" alt="image" src="https://user-images.githubusercontent.com/86896491/165020072-64545ac0-387b-4537-b59e-1af4729c52ee.png">
 




 



