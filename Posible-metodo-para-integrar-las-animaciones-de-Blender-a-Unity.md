1. Este video es el que use como base, pero basandome en el freshman de la escena actual:
https://www.youtube.com/watch?v=y8HnDGtpErs

2. En la carpeta Modelos/freshamn_model creo un nuevo animator controller (click derecho dentro de la
carpeta -> create -> animatior controller)

3. Selecciono el 'enemies' en el tabulador de Hierarchy. Arrastro el New Animator (que se creo en el paso 2)
al apartado Animator->Controller en la parte derecha (Inspector). Si No hay apartado de Animator, se crea con Add Component.

4. Doble click en New Animator. Arrastramos nuestras animaciones a la ventana que aparece.
Yo aqui he hecho transicion de Any State directamente a la animacion de walk. Esto se tendra que cambiar mas adelante supongo.

5. En la ventana del Animator, clickeamos la animacion, en mi caso 'walk', y en el inspector (panel derecho) creo un Script nuevo (Add behaviour).

6. Abro el script y en OnStateUpdate hago: _animator.setBool("nombre exacto de la animacion", true);_
En mi caso queda asi: _animator.SetBool("walk", true);_
Aqui intuyo que habria que hacer el control de si atacamos, pues aniamcion de atacar etc.

7. Ahora si damos al play al menos uno de los freshman deberia moverse. **Aun falta mirar los detalles, como los states y cuando aplicar cada animacion**. De todos modos casi todo sale en el video.
