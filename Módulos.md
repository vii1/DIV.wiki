Nombre | Ubicación | Código fuente | Descripción
-------|-----------|---------------|------------
DOS4GW.EXE | \SYSTEM | | Extensor de 32 bits para DOS de Tenberry Software. Necesario para ejecutar los binarios de DIV de 32 bits, que son casi todos excepto el div_stub (que es de 16 bits) y los DIV32RUN.* (que usan PMODE/W).
D.EXE | \ | \ | Ejecutable principal. Contiene el IDE, versión para Pentium. En lugar del wstub por defecto de DOS/4GW contiene un wstub personalizado (ver más abajo) que, si detecta una CPU inferior a Pentium, deriva la ejecución a D.386.
D.386 | \SYSTEM | \ | El IDE, versión para 386. 
wstub | | \wstub | wstub personalizado que detecta el modelo de CPU e inicia el ciclo de ejecución del entorno. Se encarga de invocar el IDE y también el intérprete con debugger (SESSION.*) cuando se ejecuta un programa dentro del entorno.
SESSION.DIV | \SYSTEM | \SOURCE | El intérprete con debugger, versión Pentium. Se encarga de interpretar el ejecutable generado por el compilador (EXEC.EXE) y leer los ficheros que le acompañan con la información de debug correspondiente.
SESSION.386 | \SYSTEM | \SOURCE | Lo mismo, pero en versión 386.
div_stub | | \div_stub | Se usa en los programas que genera el compilador. Se trata de un stub muy sencillo que ejecuta DIV32RUN.DLL y le pasa como parámetro el exe y la línea de comandos (getcmd).
EXEC.EXE | \SYSTEM | | Es un ejecutable temporal generado por el compilador cuando pulsamos F10 o F11 en el entorno. Consiste únicamente en el div_stub con el bytecode (EML) anexado, junto con algunos datos necesarios para el intérprete. SESSION.* se encarga de abrirlo e interpretarlo.
DIV32RUN.INS | \INSTALL | \SOURCE | El intérprete sin debugger, versión Pentium. Al crear el instalador de un juego, se le adjunta el fichero de idioma (SYSTEM\LENGUAJE.INT) y una vez instalado se renombra a DIV32RUN.DLL.
DIV32RUN.386 | \INSTALL | \SOURCE | El intérprete sin debugger, versión 386.
DIV32RUN.DLL | \INSTALL | \SOURCE | El intérprete sin debugger (VERSIÓN?) Con el idioma ya adjunto, listo para ser redistribuido.
