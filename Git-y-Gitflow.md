#Uso básico de Git
En este resumen detallo los comandos que suelo usar en mi día a día por lo que puede que falten comandos que para otros contextos diferentes al mío sean necesarios. También, asumo que se esta usando un terminal linux. Si creéis que algo no esta bien explicado o que falta algo editaré la explicación.

##Índice
1. [Vocabulario](##vocabulario)
2. [Crear un repositorio](##crear-un-repositorio)
3. [Eliminar cambios realizados](##eliminar-cambios-realizados)
4. [Resolución de conflictos](##resolución-de-conflictos)
5. [Ciclo de vida de las ramas](##ciclo-de-vida-de-las-ramas)
6. [Moverse entre commits](##moverse-entre-commits)
7. [Otros comandos](##otros-comandos)
8. [Metodología Gitflow](#metodología-gitflow)

##Vocabulario
* Commit - Un *commit* es una versión del código. Se compone de un conjunto de cambios realizados sobre el commit anterior.
* Repo - Repositorio de versiones. En el se almacena el historial de cambios del código. Puede ser local o remoto.
* Push - Enviar los commits locales al repositorio remoto.
* Pull - Recibir los últimos commits del repositorio remoto.
* Rama - El historial de commits es como una línea temporal del código. Esta línea puede dividirse en varias líneas independientes.
* Fork - [Explicación detallada](http://aprendegit.com/fork-de-repositorios-para-que-sirve/)
* Merge - *Mergear* es unir dos ramas en una.

##Crear un repositorio
###Crear un repositorio local
```
$ git init - Inicializamos un repositorio vacío en el directorio actual.
$ git status - Nos permite ver los cambios en el repositorio que no han sido commiteados.
$ git add <archivo> - Marca los archivos con cambios que queramos como listos para *commitear*.
$ git commit -m"mensaje descriptivo de los cambios" - Hace commit de los archivos previamente añadidos.
$ git push origin <nombre rama> - Envia los cambios del código a un repositorio remoto como Github.
```

Si estamos usando un repositorio remoto de código puede darse que haya varias personas colaborando a la vez. En este caso para descargar del repositorio remoto los cambios que otros hayan realizado podemos ejecutar:
```
$ git pull origin <nombre rama>
```

Esto puede dar lugar a conflictos entre nuestra versión local y la versión del repositorio remoto. Un conflicto es cuando dos personas editan una misma línea de código y git no sabe que cambio debe conservar o si debe conservar ambos. En ese caso se deben solucionar manualmente los conflictos y commitear la versión con los conflictos resueltos.

###Descargar un repositorio remoto
Si ya tenemos un repositorio existente, podemos descargarlo en nuestra máquina local con el comando
```
$ git clone <url del repositorio remoto>
```
Este paso sustituye al primer paso de crear un repositorio local. El resto del ciclo es el mismo.

###Linkear el repositorio local con el repositorio remoto.
Si haces git clone no hace falta que linkees los repositorios local y remoto. Sin embargo si creas un repositorio remoto y uno local necesitarás linkearlos para ellos hay que ejecutar:
```
$ git remote add <link del repositorio remoto>
```
Puede linkearse el repositorio local con más de un remoto pero luego a la hora de hacer *push* habrá que diferenciar entre a que remoto queremos enviarlo. Esto es común para usar tecnologías como Heroku.

##Elimnar cambios realizados
###Cambios no commiteados
A veces, realizamos muchos cambios que deseamos deshacer, ya sea porque eran pruebas que no han salido bien o por cualquier otro motivo. En ese caso, si aun no hemos hecho commit, en vez de andar buscando los cambios sin tener certeza de que estamos haciendolo bien o no podemos usar:
```
$ git checkout -- <archivo>
```
Esto elimina los cambios no commiteados de un archivo.

###Cambios commiteados
Git es un sistema para mantener un control de las versiones del código. El borrar commits puede llevar a perder información importante. *Si necesitas hacerlo, con cuidado*.

```
$ git reset  --hard <identificador del commit al que queremos volver>
$ git reset  --soft <identificador del commit al que queremos volver>
```

##Resolución de conflictos
Muchas veces la resolución de conflictos es automática. Pero esto no es siempre así. En caso de que haya que solucionar un conflicto entre versiones git añadirá secuencialmente los dos fragmentos de código en conflicto delimitados por unas líneas especiales con los identificadores de cada versión. Para solucionar el conflicto habrá que modificar los fragmentos de código eliminando uno de ellos, manteniendo los dos o haciendo los cambios necesarios pero siempre hay que eliminar esas líneas especiales añadidas por git. Una vez hecho esto se hace un nuevo commit con los conflictos solucionados y se sube al repositorio remoto (En caso de querer compartirlo).

##Ciclo de vida de las ramas
###Crear un rama
```
$ git checkout -b <nombre de la rama>
```

###Eliminar una rama
```
$ git branch -d <nombre de la rama>
```

###Fusionar dos ramas (Mergear)
Suponiendo que tenemos dos ramas. Una rama A y una rama B. Queremos introducir los cambios de la rama B en la rama A. Esto modificará la rama A y dejará intacta la rama B.
```
$ git checkout A - nos movemos a la rama A
$ git merge B - Introducimos los cambios de la rama B en la rama A
```
Por desgracia esto no es tan bonito como ejecutar dos comandos. Normalmente si se ha estado editando sobre el mismo código en ambas ramas se generarán conflictos que habrá que resolver.

##Moverse entre commits
```
$ git log - muestra todos los commits realizados a lo largo del tiempo.
$ git reflog - muestra todos los cambios realizados, cambios de rama, etc..
```

Al ejecutar los comandos anteriores aparecerán los commits. Estos se verán como un identificador y un mensaje descriptivo de que se hizo en el commit. Git al ser un sistema de gestión de versiones nos permite saltar entre un commit y otro desaciendo o rehaciendo todos los cambios entre esas versiones. Para ello:
```
$ git checkout <id del commit>
```

##Otros comandos
Git ofrece gran variedad de comandos. Muchos de ellos solucionan problemas concretos que de otra forma es muy complicado. Aquí sólo se han descrito los más básicos pero en la documentación de git pueden encontrarse otros que pueden ayudar en momentos determinados. Aquí podéis encontrar [más información](https://git-scm.com/)

#Metodología Gitflow
Cuando se realiza un proyecto entre varias personas es inevitable que surjan conflictos entre versiones. Para hacer el proceso de mergear ramas más sencillo y reducir las etapas en las que aparecen conflictos al mínimo se usa Gitflow. Esta no es más que una serie de buenas prácticas para facilitar la vida a los desarrolladores que estén participando en el proyecto.
[Explicación de Gitflow](http://aprendegit.com/que-es-git-flow/).
