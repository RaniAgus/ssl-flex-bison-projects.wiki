## ¿Por qué makefiles?

> El comando de linux `make` es un script adaptado para compilar programas. Principalmente se usan para programas grandes, en los que hay muchos ficheros fuente (muchos .c y muchos .h) repartidos por varios directorios. Principalmente aporta dos ventajas:
> 1) Es capaz de saber qué cosas hay que recompilar. Si cuando estamos depurando nuestro programa tocamos un fichero fuente, al compilar con `make` sólo se recompilaran aquellos ficheros que dependan del que hemos tocado. Si compilamos a mano con cc, (o el compilador que sea), o tenemos en la cabeza esas dependencias para compilar sólo lo que hace falta, o lo compilamos todo. Si el proyecto es grande, se nos olvidará alguna dependencia o nos pasaremos horas compilando.
> 2) Nos guarda los comandos de compilación con todos sus parámetros para encontrar librerías, ficheros de cabecera (.h), etc, etc. No tendremos que escribir largas líneas de compilación con montones de opciones que debemos saber de memoria o, al menos, sólo tendremos que hacerlo una vez.

_Texto extraído de [chuidiang.org](http://www.chuidiang.org/clinux/herramientas/makefile.php)._

Esto es una ventaja clave tanto para profes como para alumnos:
1) A la hora de desarrollar, uno se pone a probar y probar, y en una de esas capaz que se nos olvida de guardar nuestros archivos. Si compilamos manualmente, no hay forma de darnos cuenta de que, en realidad, no compilamos nada nuevo. En cambio, utilizando `make`, nos aparecerá en consola un mensaje salvador como este:

```
make: Nothing to be done for 'all'.
```

2) Es muchísimo más ordenado: se puede automatizar para decirle al compilador "yo quiero tener mis archivos de proyecto acá, los generados por la compilación allá, y el ejecutable en este lugar", y el makefile lo hace automáticamente. Pensemos que, si quisiéramos hacer esto manualmente, estaríamos un largo rato haciendo `cd` para movernos entre carpetas, `mkdir` para crear alguna que no existe, etc, etc. Terminaríamos teniendo todo en una única carpeta y, a la hora de querer buscar algo para cambiarlo, también nos tardaríamos un tiempo en encontrarlo. Y para los profes es un dolor de cabeza corregir eso.

3) Para los profes, uno puede trabajar con varios ejemplos al mismo tiempo (como los que están en este repo) y no hace falta acordarse cuáles hay que compilar y probar y cuáles no, el makefile se encarga específicamente de buscar cuáles dependencias tienen un timestamp (fecha de modificación) mayor a la última compilación, para hacer `bison`, `flex` y `gcc` solamente de esos archivos.

4) Para los alumnos, familiarizarnos con esta herramienta no es fundamental para trabajar en proyectos grandes (existen IDEs como Eclipse que los generan automáticamente por nosotros), pero sí nos da más libertad para utilizar cualquier IDE (CLion es uno que recomiendo) o sino un editor de texto menos "intrusivo" (como el conocido VSCode, Sublime Text, etc), o incluso, uno más "de consola" (como Vim, NeoVim, etc). De esta forma, no dependeremos de un entorno en específico (y menos si ese entorno es Eclipse). 

De hecho, hay grupos que desarrollan su TP de Sistemas Operativos en VSCode como este grupo que se copó y nos trajo [un tutorial de cómo hacerlo nosotros mismos](https://github.com/dariokozicki/utnso-vscode), y la herramienta que les permite hacer eso es, justamente, compilar con `make`.

En este documento no nos detendremos a explicar en detalle cómo crear un makefile, sino que pasaremos directamente a explicar su funcionamiento. Si estás interesado en ver cómo funciona uno, te recomiendo ir viendo este material:
- [La guía introductoria del principio](http://www.chuidiang.org/clinux/herramientas/makefile.php)
- [Esta guía en inglés, que sigue siendo introductoria pero explica más cosas](https://www.cs.colby.edu/maxwell/courses/tutorials/maketutor/)
- [El makefile para compilar proyectos en VSCode](https://github.com/dariokozicki/utnso-vscode#parte-1-carpetas-y-makefiles)
- [Este video en youtube, también en inglés, que explica errores comunes al desarrollar y nos puede salvar de un par de dolores de cabeza](https://www.youtube.com/watch?v=l5KqE0DMG-Q&list=PL9IEJIKnBJjEPxenuhKU7J5smY4XjFnyg&index=4)

## ¿Cómo funciona 'make'?

Supongamos que tenemos la siguiente estructura:
```
.
│
└─── src/  
|     └─── main.l
|     └─── main.y
|     └─── utils.h
|     └─── utils.c
└─── makefile
```

Si funciona todo bien, en un proyecto Flex veremos algo como esto:
```
mkdir -p obj
gcc -Isrc -Iobj -Wall -c -o "obj/utils.o" src/utils.c
bison -v -d -o"obj/main.tab.c" src/main.y
gcc -Isrc -Iobj -Wall -c -o "obj/main.tab.o" obj/main.tab.c
flex  -o"obj/main.yy.c" src/main.l
gcc -Isrc -Iobj -Wall -c -o "obj/main.yy.o" obj/main.yy.c
gcc -Isrc -Iobj -Wall -o "main.out" obj/main.tab.o obj/main.yy.o obj/utils.o -lm -lfl -ly
=================[ Build main.out done! ]=================
```
Lo que hizo el `makefile` es reconocer que el archivo `main.out` no existe (por ser la primera vez que ejecutamos `make`), entonces procede a compilar ese objeto de la siguiente forma:

Primero, crea una subcarpeta `obj/` con el comando `mkdir` en caso de no existir, en donde se van a guardar los archivos generados en la compilación. El flag `-p` sirve para no arrojar error en caso de que ya exista de antemano.
```
mkdir -p obj
```
Segundo, ejecuta los comandos `flex` y `bison`, tomando como archivos a `main.l` y `main.y`, que se encuentran en la subcarpeta `src/`. Ambos usan el flag `-o` para guardar ese archivo generado en la subcarpeta `obj/` bajo el nombre pasado por parámetro. 
También, `bison` usa `d` para generar el `tab.h` que se incluye en el archivo `main.l`; y `-v` para generar un `.output` con los detalles de la gramática.
```
bison -v -d -o"obj/main.tab.c" src/main.y
...
flex  -o"obj/main.yy.c" src/main.l
```
En el medio, va generando el código assembly por cada archivo `*.c` que exista en nuestro proyecto. Esto hace que, en caso de que no haga falta volver a compilar ese archivo en un futuro, nos salteemos un paso en el proceso de compilación.
```
gcc -Isrc -Iobj -Wall -c -o "obj/utils.o" src/utils.c
...
gcc -Isrc -Iobj -Wall -c -o "obj/main.tab.o" obj/main.tab.c
...
gcc -Isrc -Iobj -Wall -c -o "obj/main.yy.o" obj/main.yy.c
```

Por último, ejecuta `gcc` para compilar el código assembly, incluyendo las bibliotecas necesarias con `-l` y haciendo los includes de los otros `*.h` hechos por el usuario utilizando el flag `-I`.
```
gcc -Isrc -Iobj -Wall -o "main.out" obj/main.tab.o obj/main.yy.o obj/utils.o -lm -lfl -ly
```
En definitiva, hicimos lo mismo que haríamos nosotros manualmente, pero ejecutando un solo comando, ¡y sin tener que recordar qué decirle a `gcc` para que encuentre dónde está todo lo que necesita!

Además, otra ventaja es que pudimos incluir algunos pasos que manualmente no haríamos pero serían de gran utilidad, por ejemplo, especificar el nombre de nuestro archivo ejecutable o generar código assembly por cada archivo de código C que se encuentre en el proyecto.

## ¿Cómo funciona 'make clean'?

Hace lo que muestra por pantalla: elimina el ejecutable y la subcarpeta `obj/`:
```
rm -rf obj
rm -f *.exe
```
El flag `-r` indica que se elimina el directorio y sus sub-directorios, y `-f` ayuda a que no nos imprima un error si no se encuentra ningún archivo por eliminar.

## ¿Cómo funciona 'make debug'?

Lo que hará es eliminar los archivos generados y ejecutar `bison`, `flex` y `gcc` desde cero con los flags para debug:
```
rm -rf obj
rm -f *.out
mkdir -p obj
gcc -Isrc -Iobj -Wall -DDEBUG -g -c -o "obj/utils.o" src/utils.c
bison -v -d --debug -o"obj/main.tab.c" src/main.y
gcc -Isrc -Iobj -Wall -DDEBUG -g -c -o "obj/main.tab.o" obj/main.tab.c
flex -d -o"obj/main.yy.c" src/main.l
gcc -Isrc -Iobj -Wall -DDEBUG -g -c -o "obj/main.yy.o" obj/main.yy.c
gcc -Isrc -Iobj -Wall -DDEBUG -g -o "main.out" obj/main.yy.o obj/utils.o -lm -lfl -ly
=================[ Build main.out done! ]=================
```

Lo particular que tiene esta regla es que para ejecutar el `make` tradicional no hace falta que quites ni comentes [las 3 líneas de código que hay que agregar para activar el modo debug](../../blob/master/README.md#aclaración-importante), sino que el compilador se encargará de ignorarlas al no definir la variable `YYDEBUG`. Veamos cómo:

El 'make' común entra por la primera regla, 'all', la cual compila los BINS (en este caso, solo `main.out`) directamente...
```
all: $(BINS)
```

y 'make debug' setea la macro de preprocesador `YYDEBUG=1` mediante el flag `--debug` de bison, además de los flags de debug para flex y gcc. Después de eso, hace "make clean" y luego "make all":
```
debug: Y_FLAGS += --debug
debug: L_FLAGS += -d
debug: C_FLAGS += -DDEBUG -g
debug: clean all
```

Entonces, mientras que para `make debug` se compilará la línea `yydebug = 1;` dentro del `main()` (gracias a la directiva de preprocesador `YYDEBUG`) para `make`/`make all` esta línea no aparecerá.

Si querés saber más sobre cómo funcionan las directivas de preprocesador, te recomiendo echarle un vistazo a [este link.](https://docs.microsoft.com/es-es/cpp/preprocessor/preprocessor-directives?view=vs-2019)
