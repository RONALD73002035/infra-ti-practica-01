# Clase 02 - Primeros comandos de Linux

## Identificación

- **Nombre completo:** Ronald Aldair Mendoza Paucar
- **Usuario de Linux:** `ronald_mendoza_89`
- **Usuario de GitHub:** `RONALD73002035`
- **Entorno utilizado:** Ubuntu 22.04 LTS en Windows mediante WSL (configurado para WSL 1).
- **Estado de la práctica:** Ejercicios completados.
- **Ruta real de mi carpeta de práctica:** `/home/ronald_mendoza_89/ucps-s01-clase02`

## Registro de ejecución

### Ubicación y navegación

Comandos y salidas reales (sin el indicador de la terminal):

```text
$ cd ~
$ pwd
/home/ronald_mendoza_89
$ ls
ucps-material-semana1
```

Después de crear la carpeta de trabajo y sus subdirectorios, realicé la navegación:

```text
$ cd docs
$ pwd
/home/ronald_mendoza_89/ucps-s01-clase02/docs
$ ls
$ cd ..
$ pwd
/home/ronald_mendoza_89/ucps-s01-clase02
$ ls
docs  respaldo
$ cd respaldo
$ pwd
/home/ronald_mendoza_89/ucps-s01-clase02/respaldo
$ cd ..
$ pwd
/home/ronald_mendoza_89/ucps-s01-clase02
```

El comando `ls` dentro de `docs` no mostró archivos porque la carpeta estaba vacía. La ruta esperada al ejecutar `cd respaldo` era `/home/ronald_mendoza_89/ucps-s01-clase02/respaldo`, y al ejecutar `cd ..` se debía regresar a la carpeta principal. Las salidas de `pwd` confirmaron estas rutas.

### Creación de directorios

Preparé el archivo `caso.txt` con los comandos:

```bash
mkdir -p ~/ucps-material-semana1
nano ~/ucps-material-semana1/caso.txt
```

Comprobé el contenido:

```text
$ cat ~/ucps-material-semana1/caso.txt
Bodega El Barrio: dos cajas y una PC de administración usan archivos e inventario mediante un servidor y un router.
```

Comandos y salidas reales de la creación de directorios:

```text
$ mkdir ucps-s01-clase02
$ cd ucps-s01-clase02
$ pwd
/home/ronald_mendoza_89/ucps-s01-clase02
$ mkdir docs respaldo
$ ls
docs  respaldo
```

### Copia de archivos

Comandos y salidas reales:

```text
$ cp -i ~/ucps-material-semana1/caso.txt docs/caso.txt
$ ls docs
caso.txt
$ cp -i docs/caso.txt respaldo/caso-copia.txt
$ ls respaldo
caso-copia.txt
$ ls docs
caso.txt
```

El archivo `caso.txt` se copió a `docs` y luego se generó `caso-copia.txt` en `respaldo`. La opción `-i` permite solicitar confirmación antes de sobrescribir un archivo existente.

## Reto individual

**Comando que propuse:**

```bash
cp -i docs/caso.txt respaldo/segundo-caso.txt
```

**Resultado observado:**

```text
$ ls respaldo
caso-copia.txt  segundo-caso.txt
$ ls docs
caso.txt
```

**¿Por qué sigue el original en docs?** Porque `cp` copia el contenido a otro archivo sin eliminar ni mover el archivo de origen. Por eso `docs/caso.txt` permanece en su ubicación.

Estructura final:

```text
ucps-s01-clase02/
  docs/
    caso.txt
  respaldo/
    caso-copia.txt
    segundo-caso.txt
```

## Cierre

- **Diferencia entre mkdir y cp:** `mkdir` crea directorios; `cp` copia archivos (o directorios con las opciones apropiadas) sin eliminar el origen.
- **Cómo confirmé el archivo y el commit en GitHub:** Publicación verificada mediante el commit `3dd23b4`.
- **Enlace al archivo en GitHub:** https://github.com/RONALD73002035/infra-ti-practica-01/blob/main/semana-01-linux/bitacora-s01-s02.md
- **Una duda:** ¿Cómo se puede comprobar si dos archivos copiados tienen exactamente el mismo contenido?
- **Error o dificultad concreta:** La instalación inicial de Ubuntu presentó el error `0x80370102` debido a que la virtualización estaba deshabilitada. Se habilitó el subsistema de Linux y se seleccionó WSL 1. La primera distribución quedó atascada en su configuración inicial, por lo que se instaló Ubuntu 22.04 LTS, donde pude completar todos los ejercicios de la práctica.

El comando `pwd` permite conocer la ubicación actual. El historial de commits de GitHub permite comprobar que el archivo de evidencia quedó registrado una vez publicado.
