#EndPoints de la API
En esta página se describen los EndPoints disponibles en la API junto con los datos necesarios para su uso.

## Oferta
### GET
* /offers - Devuelve todas las ofertas.
* /offers/id - Devuelve la oferta con el id indicado.
* /categories - Devuelve todas las categorías.
* /categories/id - Devuelve la categoría con el id indicado.

### POST
* /offers - Crea una oferta
* /categories - Crea una categoria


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
* /offers/id - Elimina la oferta con el id indicado.
* /categories/id - Elimina una categoria

### PUT
* /offers/id - Actualiza la oferta con el id indicado.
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
