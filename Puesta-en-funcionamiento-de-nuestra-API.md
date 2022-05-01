# Inicializando nuestra API
_En este apartado indicaremos como inicializar nuestra API._

### Crear Login 
Para crear el login debemos hacerlo manualmente haciendo un POST al end point, lo podemos hacer por curl o con Postman, en este caso mostraremos una  captura como hacer la creacion del usuario.
POST:al endpoint `http://localhost:8080/user/saveUser` con el siguiente JSON de ejemplo:
  `{
    "username": "admin",
    "password": "admin",
    "email": "admin@admin.com",
    "roles": [
        "Admin",
        "Manager"
    ]
}`
 