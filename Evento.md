# Definición
Un evento establece información del evento generado (ratón, formulario, teclado etc.) al controlador autorizado que lo gestiona (función).

## Definiciones importantes

### Bubbling
Es el evento que surge cuando un evento se activa por otros eventos encontrados en el elemento padre que lo contiene.

# Funcionamiento básico
Todo evento tiene un objetivo `target`, registrado en el atributo `target` del evento, cuando el evento llega al objetivo todos las escuchas del evento `event listeners` registradas en `eventTarget` son activadas.

# Captura del evento
El proceso de captura se origina en la parte superior del DOM, y se va propagando hacia abajo de forma simétrica. 

## Propagación de la captura
En el caso de que el evento se alterado durante la propagación, este continuará su camino respecto al estado inicial del árbol.

Si se quiere detener la propagación del mismo se puede utilizar el método `stopPropagation`, que detendrá el flujo de propagación, pero las que estén en el mismo nivel, estas seguirán recibiendo el evento.


