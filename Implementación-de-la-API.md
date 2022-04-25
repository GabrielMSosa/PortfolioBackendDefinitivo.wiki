# En este apartado explicaremos la forma en que se implemento y ciertas consideraciones para el diseño.

### Consideraciones

_La implementación se realizó en un punto donde el front end estaba bastante avanzado y esté consumía APIs simuladas en Angular y para evitar re trabajo se decidió hacer modificaciones en el Back end, algunas de las consideraciones se citan a continuación._
1. Se implementaron DTO en los end point y luego estos DTO se desglosaban para agregarlos en nuestra base de datos según el diseño establecido.
2. Hay varias versiones de la implementación del back end para el portfolio, estas versiones se citan a continuación:
* [API](https://github.com/GabrielMSosa/PortfolioBackend) con base de datos equivalente a los DTO.
* [API](https://github.com/GabrielMSosa/SpringBootSQLPortfolio)con base de datos diseñada e implementada en spring boot con las anotaciones OnetoOne y One to Many
* API con base de datos diseñada e implementada con seguridad en los endpoint.
Siendo la ultima la que se detalla en esta wiki de este repositorio y la que se va a implementar en el proyecto del portfolio.

 


