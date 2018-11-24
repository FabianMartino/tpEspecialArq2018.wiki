# Endpoints
Para acceder a cualquiera de los servicios ofrecidos debe ingresar: [http://localhost:8080/tpEspecialArq2018/api](http://localhost:8080/tpEspecialArq2018/api/)+{servicio}

## A continuación se muestran los servicios.

### Servicios del usuario:
* /users
  * Método: POST
  * Descripción: Crea un nuevo usuario
  * Ejemplo: [http://localhost:8080/tpEspecialArq2018/api/users](http://localhost:8080/tpEspecialArq2018/api/users)

* /users/{id}
  * Método: GET
  * Descripción: Devuelve el usuario con la id especificada. {id} debe ser un numero
  * Ejemplo: [http://localhost:8080/tpEspecialArq2018/api/users/1](http://localhost:8080/tpEspecialArq2018/api/users/1)

* /users/{id}
  * Método: PUT
  * Descripción: Actualiza el usuario con la id especificada. {id} debe ser un numero
  * Ejemplo: [http://localhost:8080/tpEspecialArq2018/api/users/1](http://localhost:8080/tpEspecialArq2018/api/users/1)

* /users/trabajos/{id}
  * Método: GET
  * Descripción: Devuelve los trabajos en los que el usuario es autor
  * Ejemplo: [http://localhost:8080/tpEspecialArq2018/api/users/trabajos/30](http://localhost:8080/tpEspecialArq2018/api/users/trabajos/30)

### Servicios de trabajo:

* /trabajos
  * Método: POST
  * Descripción: Crea un nuevo trabajo
  * Ejemplo: [http://localhost:8080/tpEspecialArq2018/api/trabajos](http://localhost:8080/tpEspecialArq2018/api/trabajos)

* /trabajos/{id}
  * Método: GET
  * Descripción: Devuelve el trabajo con la id especificada. {id} debe ser un numero
  * Ejemplo: [http://localhost:8080/tpEspecialArq2018/api/trabajos/1](http://localhost:8080/tpEspecialArq2018/api/trabajos/1)

### Servicios de evaluaciones:

* /evaluaciones
  * Método: POST
  * Descripción: Crea una nueva evaluación
  * Ejemplo: [http://localhost:8080/tpEspecialArq2018/api/evaluaciones](http://localhost:8080/tpEspecialArq2018/api/evaluaciones)

* /evaluaciones/{id}
  * Método: GET
  * Descripción: Devuelve la evaluación con la id especificada. {id} debe ser un numero
  * Ejemplo: [http://localhost:8080/tpEspecialArq2018/api/evaluaciones](http://localhost:8080/tpEspecialArq2018/api/evaluaciones)

* /evaluaciones/asignar/{idUser}/{idTrab}/{fecha}/{nota}
  * Método: POST
  * Descripción: Crea una evaluación en base a un autor y una fecha con una nota. 
  * Ejemplo: [http://localhost:8080/tpEspecialArq2018/api/evaluaciones/asignar/30/18/2018-11-22/9](http://localhost:8080/tpEspecialArq2018/api/evaluaciones/asignar/30/18/2018-11-22/9)

