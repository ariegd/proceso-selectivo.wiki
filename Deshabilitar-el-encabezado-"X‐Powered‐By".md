El "X-Powered-By" encabezado describe las tecnologías que utiliza el servidor web. Esta información expone al servidor a los atacantes. Con la información de este encabezado, los atacantes pueden encontrar vulnerabilidades con mayor facilidad. Para desbilitarlo en el servidor Node, utilizando el Middleware, agregamos:

`   app.disable("x-powered-by");`

Bibliografía: 
https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html#:~:text=The%20X%2DPowered%2DBy%20header,attackers%20can%20find%20vulnerabilities%20easier.

