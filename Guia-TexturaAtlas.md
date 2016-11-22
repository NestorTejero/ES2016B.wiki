**NOTA** A partir del paso 4, asegurate que en cada paso este esta la imagen creada en el uv editor, y no otra.

1.
Presiona ctrl + alt + u y activa TextureAtlas (en addons).

![](http://oi67.tinypic.com/2afzm83.jpg)

2.
Seleccionar los objetos que quieras juntar, ir al tabulador 'render' y crea un nuevo TextureAtlas.

![](http://oi67.tinypic.com/2cr0rwm.jpg)

3.
Con todos los objetos seleccionados, haz click en addSelected y StartManualUnwrap.

4.
Entra en edit mode y luego crea una nueva imagen en UV editor.
Con TextureATlas_mergedObject seleccionado, crea un nuevo UVmap (en Data tab -> uv map). Asegurate de que el icono de camera este activado en el uvmap original. (textureAtlas o como lo hayas llamado)

![](http://oi68.tinypic.com/wld91y.jpg)
![](http://oi63.tinypic.com/rm0784.jpg)

5.
En uv editor:
Entra en view mode. Selecciona todas las caras, luego en el tabulador de UV, click average island scale, luego click en pack islands.

![](http://oi65.tinypic.com/29lz0v9.jpg)

Deberia salir algo como la foto:

![](http://oi63.tinypic.com/9fmtzp.jpg)

6.
Selecciona todos los objetos y haz que 'TextureAtlas_mergedObject' sea el activo. Luego en el panel de bake panel asegurate de que esta activado la opcion 'selected to active' y el bake mode a 'textures'.

![](http://oi66.tinypic.com/apk9yt.jpg)

7.
Click bake, luego click finishmanualunwrap (bajo textureatlas). Ahora guarda la imagen (en uv editor)

8.
Ahora las texturas estan mezcladas. Para solucionar esto:
Primero hay que borrar los UVmaps viejos, para que solo quede el nuevo uvmap (textureatlas map o como lo hayas llamado).
Para borrar los UVmaps viejos, ves al tabulador de data -> UV maps, y borra el primer uvmap, el que no se llame TextureAtlas. Haz esto para cada objeto.

![](http://oi64.tinypic.com/2l9jif5.jpg)

Ahora podemos hacer un join de los objetos, para asi minimizar los materiales creados. (Ctrl+j)

Ahora borra los materiales y texturas viejas, y crea uno nuevo (En caso de no haber hecho el join, crear uno para cada objeto). La textura que creas usara la imagen guardada del paso anterior.
