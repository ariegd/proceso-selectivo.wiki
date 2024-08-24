Por razones de seguridad los navegadores modernos, restringen las peticiones HTTP de origen cruzado, iniciadas desde scripts. CORS permite realizar una verificación previa al servidor que aloja el recurso de origen cruzado.

En Node se crea el API CORS y se agrega al Middleware express. En este sentido todo lo que podamos implementar de seguridad, se irá agregando al Middleware de la siguiente forma:

`function interceptorCORS(request, response, next){`
    `console.log("-------------------------------------------------")`
    `console.log(`Añadiendo las cabeceras content-policy`)`
    `response.setHeader("Access-Control-Allow-Origin", "*")`
    `response.setHeader('Access-Control-Allow-Methods', 'GET,PUT,POST,DELETE,PATCH,OPTIONS')`
    `response.setHeader("Access-Control-Allow-Headers", "Origin, X-Requested-With, Content-Type, Accept, Authorization")  `
    `//Si la petición es un options no tiene sentido que la petición continúe`
    `//Si un middleware no invoca 'next()' deberá dar él la respuesta`
    `if(request.method == "OPTIONS"){`
        `response.end()`
        `return`
    `}    `
    `next()`
`}`

    `//Cadena de interceptores`
    `app.use(interceptorCORS)`



referencia: [https://developer.mozilla.org/es/docs/Web/HTTP/CORS]