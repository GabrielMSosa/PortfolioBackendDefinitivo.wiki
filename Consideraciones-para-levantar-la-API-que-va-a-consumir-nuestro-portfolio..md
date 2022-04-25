##  En que sistema fue levantada la API

* Windows 11 x64
* Servidor en MySQL utilizando XAMP
* Version de Java:
java 17.0.2 2022-01-18 LTS
Java(TM) SE Runtime Environment (build 17.0.2+8-LTS-86)
Java HotSpot(TM) 64-Bit Server VM (build 17.0.2+8-LTS-86, mixed mode, sharing)
* Netbeans 13.

## ¿Qué dependencias vamos a utilizar?
Vamos a utilizar las dependencias que se muestran en lasiguiente figura 
<img width="872" alt="image" src="https://user-images.githubusercontent.com/86896491/165017175-bce0194b-a505-424d-bfb2-c775f78d3ef1.png">
 







## Como poner en marcha la API.
_Para poner en funcionamiento se va a tener que tener en cuenta ciertas consideraciones, que se detallaran a continuación._

1. Levantar el servidor en MySQL con el nombre de la base de datos que podemos definirla o usar la que explicaremos a conitinuación.
El directorio en nuestro proyecto es en Other Source ->src/main/resources ->default package -> application.properties, en la linea 10 `spring.datasource.url=jdbc:mysql://localhost:3306/portfoliosqljwtjpa`. Si creamos nuestra DB con el nombre _portfoliosqljwtjpa_ no debemos modificar nada.
2. 



