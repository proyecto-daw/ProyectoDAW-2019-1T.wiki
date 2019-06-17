# API remota

Servidor: `https://???.herokuapp.com`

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

* Datos: `{"data": DICT_USUARIO}`, pero sin la clave `MATERIAS`. Si se envía la clave `MATERIAS` o  `ADMIN`, serán ignoradas por el servidor.
* Retorna: `{"members": [DICT_USUARIO]}`, igual que el endpoint de login. Esto permite auto-iniciar sesión después de crear una cuenta.

### `SERVIDOR/get_my_classes`, POST
Endpoint que retorna la lista de clases para el usuario actual. Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>"}`
* Retorna: `{"classes": [DICT_CLASE, DICT_CLASE, DICT_CLASE, ...]}`, o `{"classes": []}` si el usuario no existe o la contraseña es incorrecta.

### `SERVIDOR/get_my_events`, POST
Endpoint que retorna la lista de eventos para el usuario actual. Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>"}`
* Retorna: `{"events": DICT_EVENTOS}`, o `{"classes": {}}` si el usuario no existe o la contraseña es incorrecta.

### `SERVIDOR/get_friends_groups`, POST
Endpoint que retorna los amigos y grupos del usuario actual. Requiere autenticación.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>"}`
* Retorna: `{"friends": [DICT_USUARIO, DICT_USUARIO, ...], "groups": [DICT_GRUPO, DICT_GRUPO, ...]}`, o `{"friends": [], "groups": []}` si el usuario no existe o la contraseña es incorrecta. Los usuarios devueltos en `friends` no contendrán las claves `MATERIAS`, `PASSWORD`, ni `EMAIL`, ni `ADMIN` si existe.

### `SERVIDOR/admin/new_or_edit_event`, POST
Endpoint para crear un nuevo evento o para editar un evento ya existente. Requiere autenticación Y ADMIN!.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "event": DICT_EVENTOS}`. El usuario debe ser un administrador. *DICT_EVENTOS debe contener un único evento!* Si el ID del evento en DICT_EVENTOS es -1, se creará un nuevo evento. Si el ID del evento es mayor a 0, el servidor asumirá que se desea editar un evento existente.
* Retorna: `{"event": DICT_EVENTOS}`. DICT_EVENTOS contiene un único elemento que es el evento nuevo o editado.

### `SERVIDOR/admin/delete_event`, POST
Endpoint para crear un nuevo evento o para editar un evento ya existente. Requiere autenticación Y ADMIN!.

* Datos: `{"username": "<email de usuario>", "password": "<contraseña>", "event_id": "<id_del_evento>"}`. El usuario debe ser un administrador. El evento con ID pasado será eliminado de la base de datos.
* Retorna: `{"result": "OK"}`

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

Si el usuario es administrador, el diccionario tendrá además el elemento `"ADMIN": "true"`. Si el usuario no es administrador, el diccionario no contendrá la clave `"ADMIN"` con ningún valor (no asumir que devolverá `"ADMIN": "false"`)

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
  "<id_area_1>": [<lat_area_1>, <lng_wp_1>, <nombre_wp_1>], 
  "<id_area_2>": [<lat_area_2>, <lng_wp_2>, <nombre_wp_2>], 
  "<id_area_3>": [<lat_area_3>, <lng_wp_3>, <nombre_wp_3>], 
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
  "NOMBRE": "<nombre_grupo>"
}
```