# En este apartado explicaremos la forma en que se implemento y ciertas consideraciones para el diseño.

### Consideraciones

_La implementación se realizó en un punto donde el front end estaba bastante avanzado y esté consumía APIs simuladas en Angular y para evitar re trabajo se decidió hacer modificaciones en el Back end, algunas de las consideraciones se citan a continuación._
1. Se implementaron DTO en los end point y luego estos DTO se desglosaban para agregarlos en nuestra [base de datos](https://github.com/GabrielMSosa/modulo4SQL) según el diseño establecido.
2. Hay varias versiones de la implementación del back end para el portfolio, estas versiones se citan a continuación:
* [API](https://github.com/GabrielMSosa/PortfolioBackend) con base de datos equivalente a los DTO.
* [API](https://github.com/GabrielMSosa/SpringBootSQLPortfolio)con base de datos diseñada e implementada en spring boot con las anotaciones OnetoOne y One to Many
* API con base de datos diseñada e implementada con seguridad en los endpoint.
Siendo la ultima la que se detalla en esta wiki de este repositorio y la que se va a implementar en el proyecto del portfolio.

### Implementación
El front-end de nuestro portfolio se separo en 4 cuatro parte que son Usuario(datos personales), Educación,Experiencias, Skilles(Idioma y lenguajes o software ) por lo tanto se decidio realizar esta misma division en el back-end. Por lo tanto se  explicara la metodologia de la parte de  **Educación** , ya que el resto se utilizo la misma implementacion.

### Educación
Nuestro Front-end maneja la informacion en formato JSON y los campos que necesitan se citan en el siguiente ejemplo:
```"Educacion":
 [  {
   "id": "0",
   "Institucion": "Escuela de Comercio N°19",
   "Titulo": "Bachiller, Ciencias Naturales",
   "FechaIni": 2003,
   "FechaFin": 2009,
   "Estado": "Graduado",
   "UriImg": "url drive con acceso publico"
 },
{..
},...
]
```
Por lo tanto nuestra API manejara como dato tanto para los request para los response este formato de dato.

En nuestro proyecto para la Educación tendremos los paquetes de model, Repository, service y controller; ademas de nuestra clase DTO. Así como lo tiene Educación lo tendra el resto de las partes que serian experiencia, usuario y skilles mencionados anteriormente.
En la siguiente figura podemos ver el UML de nuestras clases que forman la API, como se mencionó anteriormente se ejemplifica para la educación.
 
![UMLeducacion](https://user-images.githubusercontent.com/86896491/166163442-e43f727a-67c1-4e07-9ced-c55b4314c257.png)



### Seguridad en nuestra API
La implementacion de la seguridad se realiza con JWT con un algoritmo HS512 los paquetes involucrados para la implementacion de la seguridad dicen JWT.
Como se muestra en la figura de abajo.
<img width="301" alt="image" src="https://user-images.githubusercontent.com/86896491/168446556-d4fb70f6-43d2-4fe0-b263-9dabcc147956.png">


