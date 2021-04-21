GCC (GNU Compiler Collection) es un conjunto de compiladores para C, C++ y otros lenguajes de programación. En este documento veremos cómo instalar gcc mediante MinGW. Debemos seguir los siguientes pasos:

1) Descarga el instalador de MinGW en la página oficial: https://sourceforge.net/projects/mingw/

2) Al finalizar la descarga, busca y ejecuta el instalador (`Install`)

![image](https://user-images.githubusercontent.com/39303639/113888237-8a892900-9798-11eb-95c1-37e17675e157.png)

3) Pulsa `Continue`

![image](https://user-images.githubusercontent.com/39303639/113888290-9674eb00-9798-11eb-99da-0311939490aa.png)

4) Cuando haya terminado la instalación, clic en `Continue`. Te mostrará la siguiente pantalla:

![image](https://user-images.githubusercontent.com/39303639/113888308-9b399f00-9798-11eb-9477-33334b70cccb.png)

5) El paquete que necesitamos instalar es `mingw32-gcc-g++` para compilar programas en C y C++. Le damos clic derecho a dicho paquete y seleccionamos la opción `Mark for Installation`

![image](https://user-images.githubusercontent.com/39303639/113888332-a096e980-9798-11eb-987e-e40cdceef79a.png)
![image](https://user-images.githubusercontent.com/39303639/113888355-a7256100-9798-11eb-925a-4781371ec284.png)

6) Ve al menú `Installation -> Apply Changes` y luego clic en el botón `Apply` para empezar la instalación, la cual toma pocos segundos. Cuando finalice, clic en el botón `Close`.

![image](https://user-images.githubusercontent.com/39303639/113888485-c623f300-9798-11eb-8a92-bf0c0098142e.png)

7) Para ejecutar gcc desde cualquier directorio en la consola, necesitaremos agregar la ruta de la carpeta dónde se encuentran los ejecutables de MinGW en la variable de entorno `PATH` del sistema. Si recuerdas, la ruta por defecto donde se instaló MinGW es `C:\MinGW`. Así que añadiremos la carpeta C:\MinGW\bin en el PATH. En Windows 7, debes ir a Inicio, clic derecho en Equipo y luego en Propiedades. Después, hacés clic en `Configuración avanzada del sistema -> Variables de entorno...` En Windows 10, ir a `Inicio -> Sistema -> Configuración avanzada del sistema -> Variables de entorno...`

![image](https://user-images.githubusercontent.com/39303639/113888510-cb813d80-9798-11eb-8318-a4c0f8495bf7.png)

8) Al darle clic en el botón `Variables del entorno...`, seleccionamos `Path` en la parte `Variables del sistema` y presionamos el botón `Editar...`

![image](https://user-images.githubusercontent.com/39303639/113888542-d1771e80-9798-11eb-9b09-442cef34fde0.png)

9) En el campo Valor de la variable, añadimos un ; al final de la cadena y escribimos la ruta `C:\MinGW\bin`. Pulsa el botón `Aceptar`.

![image](https://user-images.githubusercontent.com/39303639/113888563-d63bd280-9798-11eb-87a7-990601e13c13.png)

10) Ahora, ¿cómo sabemos que todo está correcto? Ejecuta el Símbolo del Sistema y una vez abierto, escribe `gcc --version`. Debería desplegar la versión de gcc. No olvidar poner un espacio entre “gcc” y “--version”

![image](https://user-images.githubusercontent.com/39303639/113888587-db008680-9798-11eb-943a-ba7509eb38d1.png)

Y listo!, ya puedes compilar tus programas en C independientemente del editor que uses (sea Atom, Sublime Text, Visual Studio Code, etc.)
