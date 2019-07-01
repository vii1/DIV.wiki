IFS es el formato en que se incluyen los outlines de fuentes en DIV que luego se usan desde el generador de fuentes para crear fuentes personalizadas con color, textura, sombra, etc.

Originalmente se podían crear con la utilidad TurboIFS incluida con DIV, un pequeño programa para Windows que generaba un fichero IFS a partir de una fuente TrueType. Sin embargo, este programa no solía convertir correctamente los acentos y otros caracteres especiales, y nunca dispusimos del código fuente.

Al contrario de lo que suele hacerse para los outlines de fuentes escalables, el formato IFS no guarda dichos outlines en un formato vectorial sino en mapas de bits (literalmente 1 bit por pixel). IFS contiene tablas de todo el juego de caracteres para cinco tamaños distintos: 8, 10, 12, 14 y 128 pixels. Cualquier otro tamaño se obtiene escalando el tamaño superior más próximo. Por tanto no se puede obtener un tamaño superior a 128 pixels sin que se haga obvio el pixelado.

El juego de caracteres en que se almacena la fuente es Windows-1252 (Windows occidental). DIV hace internamente una conversión a CP850.

-- wip --