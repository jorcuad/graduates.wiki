#EndPoints de la API
En esta página se describen los EndPoints disponibles en la API junto con los datos necesarios para su uso.

## Oferta
### GET
* /offers_list - Devuelve todas las ofertas con su usuario en json.
* /offers_list/id - Devuelve la oferta con el id indicado con usuario en json.
* /categories - Devuelve todas las categorías.
* /categories/id - Devuelve la categoría con el id indicado.
* /favs_user/id - Devuelve el usuario con el id indicado con sus favoritos.
* /favs_edit/id_user/id_oferta - Añade la oferta favorita al usuario indicado

### POST
* /offers_edit - Crea una oferta
* /categories - Crea una categoria
    
{
        "id": 1,
        "offer_name": "sin título",
        "description": "sin descricción",
        "pub_date": "2016-10-26T08:43:48.017217Z",
        "activity_date": "2016-10-26T08:43:38Z",
        "categories": "otros",
        "place": "sin lugar",
        "modified_date": "2016-10-26T08:43:48.017317Z",
        "active": true,
        "private": false,
        "user": 1,
        "favorites": [
            1,
            2
        ]
    }

Los datos deben enviarse en un JSON con el siguiente formato: _(El tipo de las variables sigue el formato de Django)_

# Oferta
```
{
  "id": <PrimaryKey>,
  "offer_name":  <CharField(max_length=200)>,
  "description":  <CharField(max_length=1000)>,
  "pub_date":  <DateTimeField('published date')>,
  "activity_date":  <DateTimeField('activity date')>,
  "categories": <CharField(max_length=500)>,
  "place": <CharField(max_length=100)>,
  "client_key": <ForeignKey, Client.id>
}

``` 
# Categoría
```
  {
    "id": 1,
    "category_name": <CharField(max_length=200)>
  }
```

### DELETE
* /offers_edit/id - Elimina la oferta con el id indicado.
* /categories/id - Elimina una categoria
* /favs_edit/id_user/id_oferta - Elimina la oferta favorita del usuario indicado

### PUT
* /offers_edit/id - Actualiza la oferta con el id indicado.
* /categories/id - Actualiza una categoria



## Cliente
### GET
* /user/id - Devuelve el cliente con el id indicado.

### POST
* /user - Crea un cliente

Los datos deben enviarse en un JSON con el siguiente formato: _(El tipo de las variables sigue el formato de Django)_

```
{
  "id": <PrimaryKey>,
  "email": <EmailField(max_length=70)>,
  "offerer_name": <ForeignKey(User.id)>
}
``` 

### DELETE
* /user/id - Elimina el cliente con el id indicado.

### PUT
* /user/id - Actualiza el cliente con el id indicado.

## Usuario
### GET
* /getName/id - Devuelve el nombre del cliente con el id indicado.
```

{
  "username": <CharField(max_length=200)>
}
```
