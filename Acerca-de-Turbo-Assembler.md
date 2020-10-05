**Turbo Assembler** es un ensamblador que fue muy popular en los años 90. Muchos programas de la época, incluido **DIV Games Studio**, se basaron en él para compilar sus rutinas en ensamblador. Actualmente es propiedad de **Embarcadero Technologies**, que lo distribuye incluido en su paquete de software **RAD Studio**. Más info en Wikipedia: https://en.wikipedia.org/wiki/Turbo_Assembler

Actualmente no necesitas Turbo Assembler para compilar DIV Games Studio. Esta versión permite usar **WASM**, que es el ensamblador incluido con **Open Watcom**, que es libre y fácil de obtener. Sin embargo sí lo necesitas si quieres recompilar ciertas librerías de terceros requeridas por DIV, como JUDAS o SVGAkit. Para tu comodidad, en el repositorio incluimos estas librerías ya compiladas.

## Cómo obtener Turbo Assembler
Puedes obtener una copia **legal y gratuita** de Turbo Assembler para Windows siguiendo las siguientes instrucciones:
* Ve a la web de [Embarcadero Technologies](https://embarcadero.com) y descarga [Delphi Community Edition](https://www.embarcadero.com/products/delphi/starter) o [C++ Builder Community Edition](https://www.embarcadero.com/products/cbuilder/starter).
* Para acceder a la descarga te pedirán crear una cuenta.
* Una vez descargado, te enviarán un número de serie al email con el que te registraste.
* Instala el programa que has descargado (C++ Builder o Delphi).
* Encontrarás **tasm32.exe** en el directorio **bin** dentro del directorio de instalación del programa.
* Puedes añadir dicho directorio a tu PATH o bien copiar tasm32.exe donde te interese.
