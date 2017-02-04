## 1) Definir el Archivo.
Primeramente usted debera crear un archivo y nombrarlo, por ejemplo, como 
`nuevaCarrera.json`

## 1) Cargar los datos.
Respetando la estructura marcada a continuacion. [Estructura](https://raw.githubusercontent.com/diegomartin010/100tifiko/master/pruebaJSON/jsonVacio.json)
.
Basicamente usted tiene que copiar esta estructura y pegarlo en el archivo.

## 3) Editar la estructura:
Todos los campos del archivo deben estar separados por una coma (,)
`"nombre"   :"Carrera Ejemplo",`
`"codigo"   :"CE",`	
son campos del archivo, cada uno con su respectivo valor.

Para el campo "Materias" usted debe setear los valores de esta forma



`"materias" :[
		{
			"nombre": "Analisis Matematico 1",
			"tipo"	: "O",
			"codigo": "AM1",
			"nivel"	: 1
		}]`

Y para el campo "Correlatividades"

`
"correlatividades":[{"criterio":"C", "codigoMateria":"AM2", "requisito":"R", "codigoCorrelativa":"AM1"}]`

### Nota:
Estos valores pueden ser luego cargados manualmente en las opciones de administrador, y editados.

## 4) Cargar el Archivo en la aplicación:

Utilizando el formulario de carga de archivo en los menúes de administrador, se procederá a crear la nueva carrera.

## Para ejemplos completos:


Ver los siguientes links

[Ejemplo 1](https://raw.githubusercontent.com/diegomartin010/100tifiko/master/pruebaJSON/jsonVacio.json)



[Ejemplo 2](https://raw.githubusercontent.com/diegomartin010/100tifiko/master/pruebaJSON/CarreraCompleta.json)