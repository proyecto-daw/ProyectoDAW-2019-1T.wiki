# API remota

Servidor: `https://???.herokuapp.com`

## Endpoints

### `SERVIDOR/data/users.json`, POST
Endpoint para inicio de sesión. Requiere que se envíen el email y contraseña del usuario, devuelve un diccionario que contiene los datos del usuario en cuestión si existe un usuario con ese email y contraseña, y un diccionario con una lista vacía si el email o contraseña son erróneos.

* Datos: `{"username": <email de usuario>, "password": <contraseña>}`
* Retorna: `{"members": [DICT_USUARIO]}` si el usuario existe, `{"members": []}` si el usuario no existe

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