# ¿Cuáles son las condiciones en Python?
La condición es una expresión booleana que se evalúa como verdadera ( True ) o falsa ( False ). Se requiere el uso de dos puntos (:) al final de la condición. Todas las líneas de código a ejecutar si se cumple la condición tienen que estar indentadas respecto la sentencia if .

¿Cómo se declaran condicionales en Python?

En Python, la sentencia if se utiliza para ejecutar un bloque de código si, y solo si, se cumple una determinada condición. Por tanto, if es usado para la toma de decisiones. Es decir, solo si condición se evalúa a True , se ejecutarán las sentencias que forman parte de bloque de código .

## Sentencias If Elif Else

La estructura  if/elif/else es una forma común de controlar el flujo de un programa, lo que te permite ejecutar bloques de código específicos según el valor de algunos datos.


### Sentencia if

![imagen](https://user-images.githubusercontent.com/68031169/204101869-f68fdb65-2125-4727-8f13-7a111260c64e.png)

Si la condición que sigue a la palabra clave if  se evalúa como verdadera, el bloque de código se ejecutará. Ten en cuenta que los paréntesis no se utilizan antes y después de la verificación de condición como en otros idiomas.

### Sentencia else

Opcionalmente, puedes agregar una respuesta else que se ejecutará si la condición es false


![imagen](https://user-images.githubusercontent.com/68031169/204101896-701f728e-1f85-42e3-a2df-0bc133b59b0e.png)

### Sentencia elif

Se pueden verificar varias condiciones al incluir una o más verificaciones elif después de su declaración if inicial. Ten en cuenta que solo se ejecutará una condición:

![imagen](https://user-images.githubusercontent.com/68031169/204101917-a54a729e-4c13-4d03-af42-c80fb0da7c86.png)

Nota: solo se ejecutará la primera condición que se evalúe como true. Aunque z > 6 es true, el bloque if/elif/else termina después de la primera condición verdadera. Esto significa que un else solo se ejecutará si ninguna de las condiciones es true.

### Sentencias if anidadas

También podemos crear if anidados para la toma de decisiones.

Tomemos un ejemplo de cómo encontrar un número que sea par y también mayor que 10

![imagen](https://user-images.githubusercontent.com/68031169/204101951-7a412f5f-9484-442f-9e76-6605869758d2.png)

### Declaración if-else de Python en línea
También podemos usar declaraciones if-else en funciones de Python en línea. El siguiente ejemplo debe verificar si el número es mayor o igual que 50, si es así, retorna True:

![imagen](https://user-images.githubusercontent.com/68031169/204101995-f3b4c7b8-f69b-47c8-b8e2-f24c3a57cb52.png)
