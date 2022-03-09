El formato PCM es un archivo de audio en cudro (_raw_) sin compresión, es decir, no tiene cabeceras y siempre utiliza el mismo _sample rate_, _sample size_, _encoding_ y el mismo número de canales. Estos archivos están codificados con un _sample rate_ de 11025hz, 8 bits con signo y un único canal.

Los archivos pueden reproducirse desde el terminal utilizando el comando `play` de la siguiente manera:

```sh
play -t raw -e signed-integer -b 8 -r 11025 -c 1 LASER1.PCM
```