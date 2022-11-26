# Ingresar datos en python

Para pedir al usuario que introduzca algún dato a través del teclado, usaremos el método input().

Este método, recibe como parámetro un str con el mensaje a mostrar al usuario:

![imagen](https://user-images.githubusercontent.com/68031169/204101554-29392dce-a806-4708-9404-d6e1c98a4ad7.png)




En este momento, la consola queda a la espera de la entrada de datos por parte del usuario.

Al introducir cualquier texto, será asignado a la variable edad:

![imagen](https://user-images.githubusercontent.com/68031169/204101568-ecaf9def-835b-4fef-954f-8d8a34707ffe.png)



## python 2.x

Cómo solicitar datos por consola en Python 2: input() y raw_input()

Sin embargo, en Python 2 las cosas eran un poco diferentes.

El método raw_input() es el equivalente al método input() de Python 3: Lee una línea de la entrada estándar y la devuelve como un objeto str, esta vez en ASCII.

Por el contrario, el método input() espera una expresión Python válida. ¿Esto que quiere decir? Pues que le puedes pasar un número pero también una expresión del tipo 2 + 3 * 5. input() se encarga de evaluar la entrada y procesarla correctamente. A continuación te muestro un ejemplo:

![imagen](https://user-images.githubusercontent.com/68031169/204101589-8f82cb47-6a8a-4291-affd-760adab4ec70.png)

### Conclusión

Como ves, solicitar al usuario datos por consola en Python es muy simple. Ten en cuenta las diferencias entre Python 2.x y Python 3.x, especialmente si realizas una migración de versión. En este último caso, si necesitas que los datos no sean de tipo str asegúrate de llevar a cabo las conversiones y comprobaciones necesarias.
