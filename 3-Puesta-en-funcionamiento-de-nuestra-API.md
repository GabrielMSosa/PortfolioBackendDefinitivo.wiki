# Inicializando nuestra API
_En este apartado indicaremos como inicializar nuestra API._

### Crear Login 
Para crear el login debemos hacerlo manualmente haciendo un POST al end point, lo podemos hacer por curl o con Postman, en este caso mostraremos una  captura como hacer la creacion del usuario.
POST:al endpoint `http://localhost:8080/user/saveUser` con el siguiente JSON de ejemplo:
  ```{
    "username": "admin",
    "password": "admin",
    "email": "admin@admin.com",
    "roles": [
        "Admin",
        "Manager"
    ]
}
```


 Se representa otro ejemplo en al figura de abajo.
<img width="938" alt="image" src="https://user-images.githubusercontent.com/86896491/166196940-dee7808c-2d7c-4acb-851d-e6c673e0f99e.png">

Lo importante es recordar el username y password ya que nuestro front-end lo va a solicitar.
Tambien lo podemos hacer desde el collection JWTImplementacion que adjuntamos en el siguiente  [repositorio](https://github.com/GabrielMSosa/CollectionPOstman). Una vez Hecho el registro procedemos como se explica a continuación.


### POST a Usuario
_Como se menciona en los apartados anteriores debemos inicializar el portfolio no solo con el login del usuario si no tambien el sector de datos personales que la denominamos **Usuario**, ¿Por qué?. Esto es por el propio diseño, ya que nuestra tabla en la Base de datos (tabla Usuario) es el pivot, Si o Si debe existir el campo de la Primary Key de esta tabla porque el resto de nuestro datos depende de que esto exista, y como nuestra API consume los datos especificados por el Front debemos inicializarla con el post que se indica a continuacion._

Primeramente si hacemos por postman debemos hacer el login como se muestra a continuacion:
<img width="942" alt="image" src="https://user-images.githubusercontent.com/86896491/166300341-a6e35192-c3d1-4155-aa1e-36882b64d2e4.png">
Una vez obtenido el token procedemos a agregarlo al header del post que se muestra a continuacion, debemos poner de Key **Authorization** y en value el token que obtuvimos de la imagen anterior.

<img width="644" alt="image" src="https://user-images.githubusercontent.com/86896491/166299621-7802de1f-cdec-4552-bf4f-0a3ff37837be.png">
<img width="938" alt="image" src="https://user-images.githubusercontent.com/86896491/166300736-a539f093-095e-45d7-8fa7-b3293a14f21f.png">

## Subiendo la API a Heroku

Para levantar la API en heroku se requiere modificar el POM, en este repositorio ya esta agregado los plugins necesarios.

_**Muy importante es una ves que creamos nuestra API en heroku es configurar el time out desde el siguiente link https://tools.heroku.support/limits/boot_timeout , esto se debe hacer antes de hacer el deploy. Para este caso se hacia deploy con el siguiente comando heroku `heroku deploy:jar target/portfoliojwtandjpa-0.0.1-SNAPSHOT.jar --app dry-escarpment-76622` .**
Antes de esto tenemos que instalar el plugins de java con el comando `heroku plugins:install java`
_

### Heroku y Host de Angular en Firebase

Para poder implementar la API para que pueda ser accedido de nuestro front de firebase debemos ir los paquetes de controller y agregar la URL de nuestro host del fron en las lineas de CORS en cada end point, es decir :


```
   @CrossOrigin(origins = "https://portfolio2-a6e86.web.app/")
    @PostMapping("/experiencias")
    public void CargarValor (@RequestBody ExpeDTO dato){
        System.out.println("post exper");
    servi.crearItem(dato);
        
    }

```

en la primer linea donde dice origins= agregar el link que nos genera firebase para levantar el host para este caso es **https://portfolio2-a6e86.web.app/**.


Una vez hecho esto ya podemos seguir trabajando desde el Front en Angular.



## Swagger-UI

Para acceder a la documentacion de nuestra api podemos acceder al siguiente link [https://dry-escarpment-76622.herokuapp.com/swagger-ui.html#](https://dry-escarpment-76622.herokuapp.com/swagger-ui.html#) en el cual primero debemos acceder a la opcion _user-controller_ luego vamos al POST de `user/loginuser` y agregamos las credenciales que para este caso es "admin" para el user y el password. una vez que ejecutamos el post obtenemos el token y este valor usamos para las demas pruebas del resto de los endpoints.