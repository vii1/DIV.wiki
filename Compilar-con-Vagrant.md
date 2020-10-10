Puedes usar [Vagrant](https://www.vagrantup.com) para compilar DIV fácilmente sin preocuparte de instalar compiladores ni dependencias. Vagrant creará una máquina virtual con todo lo necesario para compilar DIV, a la que podrás acceder mediante una consola.

Desde el directorio donde tengas clonado el repositorio de DIV, ejecuta:
```
vagrant up
vagrant ssh
```

Una vez dentro del _shell_ de la máquina virtual, puedes compilar DIV de la forma habitual:
```
cd DIV
wmake
```

## Instalar DIV desde la máquina virtual

Por defecto, `wmake install` instalará DIV dentro de la propia máquina virtual. Sin embargo puedes hacer que se instale en una carpeta que tú elijas en tu máquina real. Para ello, configura la variable de entorno `INSTALL_DIR` en el momento de provisionar la máquina:
```
INSTALL_DIR=/mi/carpeta/de/DIV vagrant up
vagrant ssh
```
```
cd DIV
wmake install
```