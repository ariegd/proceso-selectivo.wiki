Aunque existe la posibilidad de crear variables locales, en casos especiales como: guardar direcciones de accesos a bases de datos que incluyen claves privadas. Es recomendable crear variables de entorno con esta información, seguridad y garantía. 

En distribuciones de sistemas operativos Linux, una forma de crear las variables. Es en el directorio personal modificar el archivo '.bashrc' y colocar las variables de entorno de la siguiente manera:

# Para utilizar en NODE 
export DB_URL=urlbasededatos
export DB_NAME=nombre
export PORT=7000

Una ves guardado se puede invocar desde Node de la siguiente manera:

let puerto = process.env.PORT;