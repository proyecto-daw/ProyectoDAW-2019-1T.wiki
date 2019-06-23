# API remota

Servidor: `https://fathomless-tor-48974.herokuapp.com`

## Endpoints

### `SERVIDOR/data/users.json`, POST
Endpoint para inicio de sesión. Requiere que se envíen el email y contraseña del usuario, devuelve un diccionario que contiene los datos del usuario en cuestión si existe un usuario con ese email y contraseña, y un diccionario con una lista vacía si el email o contraseña son erróneos.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>"}`
* Retorna: `{"members": [DICT_USUARIO]}` si el usuario existe, `{"members": []}` si el usuario no existe o la contraseña es incorrecta.

### `SERVIDOR/waypoints`, GET
Endpoint que retorna la lista de waypoints. No requiere datos. Devuelve un diccionario con los datos de todos los waypoints.

* Datos: No necesita
* Retorna: `{"waypoints": DICT_WAYPOINTS}`.

### `SERVIDOR/areas`, GET
Endpoint que retorna la lista de áreas de interés. No requiere datos. Devuelve un diccionario con los datos de todos las áreas.

* Datos: No necesita
* Retorna: `{"areas": DICT_AREAS}`.

### `SERVIDOR/events`, GET
Endpoint que retorna la lista de eventos próximos. No requiere datos. Devuelve un diccionario con los datos de todos los eventos de la próxima semana.

* Datos: No necesita
* Retorna: `{"events": DICT_EVENTOS}`.

### `SERVIDOR/signup`, POST
Endpoint que permite crear una nueva cuenta.

* Datos: `DICT_USUARIO`, pero sin la clave `MATERIAS`. Si se envía la clave `MATERIAS` o  `ADMIN`, serán ignoradas por el servidor.
* Retorna: `{"members": [DICT_USUARIO]}`, igual que el endpoint de login. Esto permite auto-iniciar sesión después de crear una cuenta.

### `SERVIDOR/get_my_classes`, POST
Endpoint que retorna la lista de clases para el usuario actual. Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>"}`
* Retorna: `{"classes": [DICT_CLASE, DICT_CLASE, DICT_CLASE, ...]}`, o `{"classes": []}` si el usuario no existe o la contraseña es incorrecta.

### `SERVIDOR/get_my_events`, POST
Endpoint que retorna la lista de eventos para el usuario actual. Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>"}`
* Retorna: `{"events": DICT_EVENTOS}`, o `{"classes": {}}` si el usuario no existe o la contraseña es incorrecta.

### `SERVIDOR/add_my_event`, POST
Endpoint que permite agregar un evento a la lista de eventos para el usuario actual. Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "event": "<id_del_evento>"}`
* Retorna: `{"status": "OK"}`

### `SERVIDOR/remove_my_event`, POST
Endpoint que permite eliminar un evento de la lista de eventos para el usuario actual. Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "event": "<id_del_evento>"}`
* Retorna: `{"status": "OK"}`

### `SERVIDOR/get_friends_groups`, POST
Endpoint que retorna los amigos y grupos del usuario actual. Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>"}`
* Retorna: `{"friends": [DICT_USUARIO, DICT_USUARIO, ...], "groups": [DICT_GRUPO, DICT_GRUPO, ...]}`, o `{"friends": [], "groups": []}` si el usuario no existe o la contraseña es incorrecta. Los usuarios devueltos en `friends` no contendrán las claves `MATERIAS`, `PASSWORD`, ni `EMAIL`, ni `ADMIN` si existe.

### `SERVIDOR/search_people`, POST
Endpoint que permite buscar personas. Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "query": "<termino_a_buscar_en_email_y_nombre>"}`
* Retorna: `{"found": [DICT_USUARIO, DICT_USUARIO, ...]}`, pero los `DICT_USUARIO` sólo contienen los valores `NAMES`, `LASTNAMES` y `ID`.

### `SERVIDOR/add_friend`, POST
Endpoint que permite agregar un amigo a la lista de amigos para el usuario actual. Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "friend": "<email_del_nuevo_amigo>"}`
* Retorna: `{"status": "OK"}`

### `SERVIDOR/remove_friend`, POST
Endpoint que permite eliminar un amigo de la lista de amigos para el usuario actual. Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "no_longer_friend": "<email_del_ex_amigo>"}`
* Retorna: `{"status": "OK"}`

### `SERVIDOR/upload_calendar`, POST
Endpoint que permite subir un calendario para establecer la lista de clases de un usuario. Reemplaza la lista actual de clases. Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "file": "<el archivo .ics>"}`. Usar un `<input type="file">` en un form.
* Retorna: `{"status": "OK"}`

### `SERVIDOR/poll`, POST
Endpoint que retorna las notificaciones que deben mostrarse a un usuario (sólo las generadas por el servidor, o sea las peticiones de posición realizadas o respondidas por amigos). Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>"}`
* Retorna: `{"requests": [DICT_TRACK_REQUEST, DICT_TRACK_REQUEST, ...], "responses": [DICT_TRACK_RESPONSE, DICT_TRACK_RESPONSE, ...]}`, o `{"requests": [], "responses": []}` si el usuario no existe o la contraseña es incorrecta.
La lista `requests` contiene todas las peticiones de ubicación que han sido hechas AL USUARIO desde la última llamada a `/poll`. La lista `responses` contiene todas las peticiones de ubicación que EL USUARIO HA HECHO y han sido respondidas por OTROS usuarios después de la última llamada a `/poll`. Las peticiones sólo aparecen una vez en `/poll` (esto es, una segunda llamada a `/poll` justo después ya no contendrá ningún request o response que apareció en la primera llamada, sino sólo los requests y responses que se hayan añadido en el intervalo de tiempo transcurrido entre ambas llamadas).

### `SERVIDOR/publish_my_position`, POST
Endpoint para que un usuario pueda aceptar o denegar una solicitud de localización realizada por otro usuario. Debe hacerse en respuesta a una solicitud aparecida en el `requests` de una llamada a `/poll`. Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "friend_email": "<email_de_persona_que_pide_posicion", "decision": "<ACCEPT|REJECT>", "latitude": "<latitud, o -1 si decision==REJECT>", "longitude": "<longitud, o -1 si decision==REJECT>"}`
* Retorna: `{"status": "OK"}`

### `SERVIDOR/ask_position`, POST
Endpoint para solicitar la ubicación de un amigo. Requiere autenticación. La solicitud expira 5 minutos después de haber sido hecha.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "friend_email": "<email_de_persona_buscada>"}`
* Retorna: `{"status": "OK"}`, o `{"status": "ERROR"}` si el usuario no ha iniciado sesión o el usuario con email `friend_email` no es su amigo.

### `SERVIDOR/api_admin/new_or_edit_event`, POST
Endpoint para crear un nuevo evento o para editar un evento ya existente. Requiere autenticación Y ADMIN!.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "event": DICT_EVENTOS}`. El usuario debe ser un administrador. *DICT_EVENTOS debe contener un único evento!* Si el ID del evento en DICT_EVENTOS es -1, se creará un nuevo evento. Si el ID del evento es mayor a 0, el servidor asumirá que se desea editar un evento existente.
* Retorna: `{"event": DICT_EVENTOS}`. DICT_EVENTOS contiene un único elemento que es el evento nuevo o editado.

### `SERVIDOR/api_admin/delete_event`, POST
Endpoint para eliminar un evento. Requiere autenticación Y ADMIN!

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "event_id": "<id_del_evento>"}`. El usuario debe ser un administrador. El evento con ID pasado será eliminado de la base de datos.
* Retorna: `{"result": "OK"}`

### `SERVIDOR/api_admin/new_or_edit_waypoint`, POST
Endpoint para crear un nuevo waypoint o para editar un waypoint ya existente. Requiere autenticación Y ADMIN!.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "waypoint": DICT_WAYPOINTS}`. El usuario debe ser un administrador. *DICT_WAYPOINTS debe contener un único waypoint!* Si el ID del waypoint en DICT_WAYPOINTS es -1, se creará un nuevo waypoint. Si el ID del waypoint es mayor a 0, el servidor asumirá que se desea editar un waypoint existente.
* Retorna: `{"waypoint": DICT_WAYPOINTS}`. DICT_WAYPOINTS contiene un único elemento que es el waypoint nuevo o editado.

### `SERVIDOR/api_admin/delete_waypoint`, POST
Endpoint para eliminar un waypoint. Requiere autenticación Y ADMIN!

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "waypoint_id": "<id_del_waypoint>"}`. El usuario debe ser un administrador. El waypoint con ID pasado será eliminado de la base de datos.
* Retorna: `{"result": "OK"}`

### `SERVIDOR/api_admin/new_or_edit_area`, POST
Endpoint para crear una nueva área o para editar un área ya existente. Requiere autenticación Y ADMIN!.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "area": DICT_AREAS}`. El usuario debe ser un administrador. *DICT_AREAS debe contener una única área!* Si el ID del área en DICT_AREAS es -1, se creará una nueva área. Si el ID del área es mayor a 0, el servidor asumirá que se desea editar un área existente.
* Retorna: `{"area": DICT_AREAS}`. DICT_AREAS contiene un único elemento que es el área nueva o editada.

### `SERVIDOR/api_admin/delete_area`, POST
Endpoint para eliminar un área. Requiere autenticación Y ADMIN!

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "area_id": "<id_del_area>"}`. El usuario debe ser un administrador. El área con ID pasado será eliminada de la base de datos.
* Retorna: `{"result": "OK"}`

### `SERVIDOR/api_admin/view_users`, POST
Endpoint para que el administrador pueda ver la lista de usuarios. Requiere autenticación Y ADMIN!

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>"}`
* Retorna: `{"users": [DICT_USUARIO, DICT_USUARIO, ...]}`. Los DICT_USUARIO no contienen las claves `MATERIAS` ni `PASSWORD`.

### `SERVIDOR/api_admin/block_user`, POST
Endpoint para que el administrador pueda bloquear y desbloquear usuarios. Requiere autenticación Y ADMIN!

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "target": "<email_usuario_objetivo>", "action": "LOCK|UNLOCK"}`
* Retorna: `{"result": "OK"}`.

### `SERVIDOR/api_admin/adminify_user`, POST
Endpoint para que el administrador pueda agregar y quitar el rol de administrador a usuarios. Requiere autenticación Y ADMIN!

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "target": "<email_usuario_objetivo>", "action": "ADMIN|UNADMIN"}`
* Retorna: `{"result": "OK"}`.

### `SERVIDOR/api_admin/add_new_route`, POST
Endpoint para que el administrador pueda agregar nuevas rutas (conexiones entre un par de waypoints, cada una con una distancia). Requiere autenticación Y ADMIN!

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "source": "<id_de_un_waypoint>", "target": "<id_del_otro_waypoint>", "distance": "<distancia_entre_waypoints>"}`
* Retorna: `{"result": "OK"}` o `{"result": "ERROR"}` si no se pudo crear la ruta (probablemente los waypoints no son vecinos)

## Tipos de datos

### DICT_USUARIO

```
{
  "NAMES": "???",
  "LASTNAMES": "???",
  "USERNAME": "???",
  "EMAIL": ???",
  "PASSWORD": "???",
  "CAREER": "???",
  "MATERIAS": [
    {
      "NOMBRE": "???",
      "PARALELO": "???"
    },
    {
      "NOMBRE": "???",
      "PARALELO": "???"
    },
    ...
  ]
}
```

Si el usuario es administrador, el diccionario tendrá además el elemento `"ADMIN": "true"`. Si el usuario no es administrador, el diccionario no contendrá la clave `"ADMIN"` con ningún valor (no asumir que devolverá `"ADMIN": "false"`).

Si el usuario ha sido bloqueado, el diccionario tendrá además el elemento `"BLOCKED": "true"`.

### DICT_WAYPOINTS

```
{
  "<id_wp_1>": [<lat_wp_1>, <lng_wp_1>, <nombre_wp_1>], 
  "<id_wp_2>": [<lat_wp_2>, <lng_wp_2>, <nombre_wp_2>], 
  "<id_wp_3>": [<lat_wp_3>, <lng_wp_3>, <nombre_wp_3>], 
  ...
}
```

### DICT_AREAS

```
{
  "<id_area_1>": [<lat_area_1>, <lng_area_1>, <nombre_area_1>], 
  "<id_area_2>": [<lat_area_2>, <lng_area_2>, <nombre_area_2>], 
  "<id_area_3>": [<lat_area_3>, <lng_area_3>, <nombre_area_3>], 
  ...
}
```

### DICT_EVENTOS

```
{
  "<id_evento_1>": ["<nombre_evento>", "<lugar_evento>", "<id_waypoint_mas_proximo>", "<fecha_y_hora_inicio>"],
  "<id_evento_2>": ["<nombre_evento>", "<lugar_evento>", "<id_waypoint_mas_proximo>", "<fecha_y_hora_inicio>"],
  "<id_evento_3>": ["<nombre_evento>", "<lugar_evento>", "<id_waypoint_mas_proximo>", "<fecha_y_hora_inicio>"],
  ...
}
```

### DICT_CLASE

```
{
  "NOMBRE": "<nombre_materia>",
  "PARALELO": "<num_paralelo>",
  "AULA": "<aula>",
  "BLOQUE": "<id_waypoint_mas_proximo>",
  "HORA": "<hora_inicio>:<minuto_inicio>"
}
```

### DICT_GRUPO

```
{
  "NOMBRE": "<nombre_grupo>",
  "ID": "<id_grupo>"
}
```

### DICT_TRACK_REQUEST

```
{
  "CREADOR_EMAIL": "<email_de_usuario_iniciador>",
  "TIMESTAMP": "<tiempo_de_creacion_de_request>"
}
```

### DICT_TRACK_RESPONSE

```
{
  "OBJETIVO_EMAIL": "<email_de_usuario_a_rastrear>",
  "ESTADO": "<OK|DENY>",
  "TIMESTAMP": "<tiempo_de_creacion_de_response>",
  "LATITUD": "<latitud>",
  "LONGITUD": "<longitud>"
}
```

Si `ESTADO=="DENY"`, la LATITUD y la LONGITUD pueden ser cualquier valor (serán ignoradas, se recomienda -1)