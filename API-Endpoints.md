#EndPoints de la API
En esta página se describen los EndPoints disponibles en la API junto con los datos necesarios para su uso.

_Última actualización 18-10-2016._

### GET
* /offers - Devuelve todas las ofertas.
* /offers/id - Devuelve la oferta con el id indicado.

### POST
* /offers - Crea una oferta

Los datos deben enviarse en un JSON con el siguiente formato: _(El tipo de las variables sigue el formato de Django)_

```
{
    "offerer_name": <CharField(max_length=200)>,
    "description": <CharField(max_length=1000)>,
    "pub_date": <DateTimeField('date published')>,
    "email": <EmailField(max_length=70)>,
    "categories": <CharField(max_length=500)>,
    "place": <CharField(max_length=100)>
}
``` 

### DELETE
* /offers/id - Elimina la oferta con el id indicado.

### PUT
* /offers/id - Actualiza la oferta con el id indicado.