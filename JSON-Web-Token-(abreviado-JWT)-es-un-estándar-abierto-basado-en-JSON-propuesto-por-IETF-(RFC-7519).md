Para la creación de [tokens de acceso](https://es.wikipedia.org/w/index.php?title=Tokens_de_acceso&action=edit&redlink=1) que permiten la propagación de identidad y privilegios o claims en inglés. Por ejemplo, un servidor podría generar un token indicando que el usuario tiene privilegios de administrador y proporcionarlo a un cliente. El cliente entonces podría utilizar el token para probar que está actuando como un administrador en el cliente o en otro sistema.  El token está firmado por la clave del servidor, así que el cliente y el servidor son ambos capaces de verificar que el token es legítimo. Los JSON Web Tokens están diseñados para ser compactos, poder ser enviados en las URLs -URL-safe- y ser utilizados en escenarios de [Single Sign-On](https://es.wikipedia.org/wiki/Single_Sign-On) (SSO). Los privilegios de los JSON Web Tokens puede ser utilizados para propagar la identidad de usuarios como parte del proceso de [autenticación](https://es.wikipedia.org/wiki/Autenticaci%C3%B3n) entre un [proveedor de identidad](https://es.wikipedia.org/wiki/Proveedor_de_identidad) y un [proveedor de servicio](https://es.wikipedia.org/wiki/Proveedor_de_servicios), o cualquiera otro tipo de privilegios requeridos por procesos empresariales.[1](https://es.wikipedia.org/wiki/JSON_Web_Token#cite_note-Bradley-1)​[2](https://es.wikipedia.org/wiki/JSON_Web_Token#cite_note-2)​[3](https://es.wikipedia.org/wiki/JSON_Web_Token#cite_note-:0-3)​[4](https://es.wikipedia.org/wiki/JSON_Web_Token#cite_note-auth0-4)​

El estándar de JWT se basa en otros estándares basados en JSON [JSON Web Signature](https://es.wikipedia.org/wiki/JSON_Web_Signature) ([RFC 7515](https://tools.ietf.org/html/rfc7515)) y [JSON Web Encryption](https://es.wikipedia.org/w/index.php?title=JSON_Web_Encryption&action=edit&redlink=1) ([RFC 7516](https://tools.ietf.org/html/rfc7516))

## Estructura
Los JSON Web Tokens generalmente están formados por tres partes: un encabezado o header, un contenido o payload, y una firma o signature[5](https://es.wikipedia.org/wiki/JSON_Web_Token#cite_note-5)​. El encabezado identifica qué algoritmo fue usado para generar la firma y normalmente se ve de la siguiente forma:

`header = '{"alg":"HS256","typ":"JWT"}'`

HS256 indica que este token está firmado utilizando HMAC-SHA256.

El contenido contiene la información de los privilegios o claims del token:

`payload = '{"loggedInAs":"admin","iat":1422779638}'`

El estándar sugiere incluir una marca temporal o [timestamp](https://es.wikipedia.org/wiki/Timestamp) en inglés, llamado iat para indicar el momento en el que el token fue creado.

La firma está calculada codificando el encabezamiento y el contenido en base64url,  concatenándose ambas partes con un punto como separador:

`key           = 'secretkey'`

`unsignedToken = encodeBase64Url(header) + '.' + encodeBase64Url(payload)`

`signature     = HMAC-SHA256(key, unsignedToken) `

En el token,  las tres partes -encabezado, contenido y firma- están concatenadas utilizando puntos de la siguiente forma:

`token = encodeBase64Url(header) + '.' + encodeBase64Url(payload) + '.' + encodeBase64Url(signature)`

token es: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJsb2dnZWRJbkFzIjoiYWRtaW4iLCJpYXQiOjE0MjI3Nzk2Mzh9.gzSraSYS8EXBxLN_oWnFSRgCzcmJmMjLiuyu5CSpyHI `

El token puede ser fácilmente transmitido en entornos [HTML](https://es.wikipedia.org/wiki/HTML) y [HTTP](https://es.wikipedia.org/wiki/Protocolo_de_transferencia_de_hipertexto), siendo similar a estándares basados en XML como [SAML](https://es.wikipedia.org/wiki/Security_Assertion_Markup_Language). Generalmente los algoritmos de cifrado utilizados son [HMAC](https://es.wikipedia.org/wiki/HMAC) con [SHA-256](https://es.wikipedia.org/wiki/SHA-2) (HS256) y [firma digital](https://es.wikipedia.org/wiki/Firma_digital) con [SHA-256](https://es.wikipedia.org/wiki/SHA-2) (RS256).

## Uso
La autorización se logra cuando el usuario ingresa sus credenciales con éxito, entonces se genera un JSON Web Token que es retornado al cliente, quien tiene que guardarlo localmente, en vez del modelo tradicional de crear una sesión en el servidor y retornar una [cookie](https://es.wikipedia.org/wiki/Cookie_(inform%C3%A1tica)).

Siempre que el usuario quiere acceder a una ruta protegida o recurso, el cliente tiene que enviar el JWT, generalmente en el encabezado de Authorization utilizando el esquema Bearer. El contenido del encabezado HTTP se ve de la siguiente forma:

Authorization: Bearer eyJhbGci...<snip>...yu5CSpyHI
Este es un mecanismo de autenticación sin estado - stateless- ya que la sesión del usuario nunca se guarda en el proveedor de identidad o en el proveedor del servicio. Los recursos protegidos siempre comprobaran si existe un JWT válido en cada pedido de acceso. Si el token está presente y es válido, el proveedor del servicio otorga accesos a los recursos protegidos. Como los JWTs contienen toda la información necesaria en sí mismos, se reduce la necesidad de consultar la base de datos u otras fuentes de información múltiples veces.

Bibliografía: https://es.wikipedia.org/wiki/JSON_Web_Token