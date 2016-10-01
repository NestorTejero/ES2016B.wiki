# Branches

- master
- devel
 - dev_a (for [team A](https://github.com/NestorTejero/ES2016B/wiki/Project%20Teams#team-a))
 - dev_b (for [team B](https://github.com/NestorTejero/ES2016B/wiki/Project%20Teams#team-b))
 - dev_c (for [team C](https://github.com/NestorTejero/ES2016B/wiki/Project%20Teams#team-c))

Below this, branch per user or [branch per feature](https://help.github.com/articles/about-pull-requests/).

## assets

```
DefenseTower
  +-Assets
  |  +-Materials
  |  +-Models
  |  +-Music
  |  +-Scenarios
  |  +-Scene
  |  +-Scripts
  |  +-Textures
  |  |  +-Terrain
  |  |  |  +-Forest
  |  |  |  +-Ground
  |  |  |  +-Mine
  |  |  |  +-Mountain
  |  |  |  +-Volcan
  |  +-Resources
  |  |  +-Prefabs
  |  |  |  +-Units
  |  |  +-Data
  |  |  |  +-Units
  |  +-Standard Assets
  +-ProjectSettings
```
* `Resources` Esta carpeta debe tener este nombre ya que dentro meteremos los objetos/imágenes etc que cargaremos en runtime para que una vez echo el build el *.exe sea capaz de acceder a los objetos, sino no los encuentra.
* `Assets` Hace referencia a todos los elementos del juego.
* `ProjectSettings` Es donde Unity guarda todo lo referente al proyecto en curso. Se debe de borrar antes de hacer el merge.
* `bin` En esta carpeta van los ejectutables para Windows/Linux/Mac, se actualizará en cada Sprint justo antes de hacer el merge con el master.

Ramificación de directorios

Dentro de la carpeta `Marchofdeath/Assets/`están todos los elementos que que vamos a incluir en el juego. Dentro de cada subcarpeta (Materials/Models/Prefabs/Scripts/Textures) Ramificaremos de forma que cada elemento este en un directorio acorde a su función.

_Ejemplos_

* Scripts de la escena 1 `DefenseTower/Assets/Scripts/Scene 1`
* Audio comun a varias escenas `DefenseTower/Assets/Music/common`

### Scripts
```
+Assets
| ...
|--- Scripts
     |--- Storage
     |--- Utils
| ...
```

Donde:

* `Storage`: Contiene los Unit loaders y almacena su informacion
* `Utils`: Clases auxiliares
