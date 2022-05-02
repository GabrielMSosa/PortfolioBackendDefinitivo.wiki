# Inicializando nuestra API
_En este apartado indicaremos como inicializar nuestra API._

### Crear Login 
Para crear el login debemos hacerlo manualmente haciendo un POST al end point, lo podemos hacer por curl o con Postman, en este caso mostraremos una  captura como hacer la creacion del usuario.
POST:al endpoint `http://localhost:8080/user/saveUser` con el siguiente JSON de ejemplo:
  ```yaml{
    "username": "admin",
    "password": "admin",
    "email": "admin@admin.com",
    "roles": [
        "Admin",
        "Manager"
    ]
}```
 Se representa otro ejemplo en al figura de abajo.
<img width="938" alt="image" src="https://user-images.githubusercontent.com/86896491/166196940-dee7808c-2d7c-4acb-851d-e6c673e0f99e.png">

Lo importante es recordar el username y password ya que nuestro front-end lo va a solicitar.
