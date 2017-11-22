### Fichero de configuración
Se proporciona un fichero de configuración de ejemplo llamado `config-example.js`, modifica el fichero con tus datos.<br>
Una vez terminado de editar el fichero, guardarlo como `config.js` en la raiz del bot(mismo lugar donde esta el fichero de ejemplo).

### Apartados del fichero de configuración
#### Datos de la cuenta

| Elemento  | Descripción | Ejemplo |
| ------------- | ------------- | ------------- |
| `username`  | El nombre de usuario con el que inicias sesión con la cuenta del bot en Steam  | `Kaiserdj`  |
| `sharedSecret`  | El shared_secret nos permitirá generar el código de Steam Guard.<br>Si has configurado Steam Guard con el programa [Steam Desktop Authenticator](https://github.com/Jessecar96/SteamDesktopAuthenticator) es muy sencillo:<br>Dentro de la carpeta del programa encontrarás una subcarpeta llamada "maFiles".<br> Dentro de esta carpeta localiza el fichero .maFile de la cuenta de Steam que deseas agregar como Bot.<br> Abre este fichero con el bloc de notas u otro editor de texto, y copia el código de shared_secret.  | `+1a2b3c4d5e=`  |
| `idSecret`  | El idSecret es el 'identity_secret' y nos permitirá crear, aceptar y rechazar ofertas.<br>Si has configurado Steam Guard con el programa [Steam Desktop Authenticator](https://github.com/Jessecar96/SteamDesktopAuthenticator) es muy sencillo:<br>Dentro de la carpeta del programa encontrarás una subcarpeta llamada "maFiles".<br> Dentro de esta carpeta localiza el fichero .maFile de la cuenta de Steam que deseas agregar como Bot.<br> Abre este fichero con el bloc de notas u otro editor de texto, y copia el código de identity_secret.  | `m4rvVBlRadfadfaW0/ADF/A158Q=`  |
| `apikey`  | Código para que el bot tenga acceso a la Web API de Steam.<br>Para obtener un codigo, ve a [Steam apikey](http://steamcommunity.com/dev/apikey) y dale a crear un nuevo código, si no lo tienes creado ya.<br>El nombre del dominio: `localhost`  | `FEB96B4E1F4G4S4B5B8CA2DD4BAA`  |
| `owner`  | Es el steam64 de la cuenta principal que disponga, por decirlo de alguna manera el administrador.<br>Si no sabe como obtener el steam64 usa:  [Steamid](https://steamid.io/)  | `76561198065016683`  |
| `language`  | El lenguaje con el que hablara el bot.<br>Todos los lenguajes estarán en ficheros `.js` en la carpeta `translations`  | `es`  |
