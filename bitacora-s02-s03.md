# Bitácora semana 02 sesión 03

## Identificación

- Estudiante: Ronald Aldair Mendoza Paucar
- Usuario de Linux: `ronald_mendoza_89`
- Usuario de GitHub: `RONALD73002035`
- Entorno utilizado: Ubuntu 22.04 LTS en Windows mediante WSL 1.
- Estado: ejecutado (práctica local).
- Ruta real de trabajo: `/home/ronald_mendoza_89/ucps-s02`.
- Caso: Tiendas Mass (datos ficticios de la guía, no registros empresariales reales).

## Comandos y resultados

### Ejercicios 1 y 2 — Preparación del laboratorio

La carpeta ya existía de un intento anterior. Se conservó el trabajo y se utilizó `mkdir -p` para asegurar los directorios sin borrar archivos.

**Comando(s):**

```bash
mkdir ucps-s02
```

**Salida observada:**

```text
mkdir: cannot create directory ‘ucps-s02’: File exists
```

**Comando(s):**

```bash
cd ~
mkdir -p ucps-s02
cd ucps-s02
mkdir -p docs archivo registros reportes
pwd
ls
ls docs
ls registros
```

**Salida observada:**

```text
/home/ronald_mendoza_89/ucps-s02
archivo  docs  registros  reportes
inventario.txt
(ls registros: sin salida; carpeta vacía)
```

Los comandos `cd` y `mkdir -p` no mostraron texto. El inventario se conservó y se verificó con `cat`. Se creó el registro con `nano registros/servicios.log` y se guardó antes de comprobarlo.

**Comando(s):**

```bash
cat docs/inventario.txt
```

**Salida observada:**

```text
servidor archivos e inventario
router comunicacion
cajas venta y consulta
```

**Comando(s):**

```bash
cat registros/servicios.log
ls registros
```

**Salida observada:**

```text
08:00 INFO caja01 inicio
08:05 ERROR caja01 sin_conexion
08:06 INFO caja02 inicio
08:10 WARN servidor espacio_bajo
08:12 ERROR caja02 inventario_no_disponible
08:15 INFO servidor respaldo_ok
08:18 error caja01 reintento_fallido
08:20 INFO router enlace_ok
servicios.log
```

### Ejercicios 3 a 5 — Lectura y navegación

La lectura con `cat` se muestra arriba.

**Comando(s):**

```bash
less registros/servicios.log
```

**Salida observada:**

```text
Se visualizaron las ocho líneas del registro.
Con /ERROR + Enter y n se resaltó la coincidencia:
08:12 ERROR caja02 inventario_no_disponible
(END). Con q se regresó a la terminal.
```

**Comando(s):**

```bash
cd docs
pwd
cd ..
pwd
```

**Salida observada:**

```text
/home/ronald_mendoza_89/ucps-s02/docs
/home/ronald_mendoza_89/ucps-s02
```

### Ejercicios 6 a 8 — Copia, cambio de nombre y movimiento

Los comandos `cp -i` y `mv -i` finalizaron sin texto; las salidas de `ls` verificaron los cambios.

**Comando(s):**

```bash
cp -i docs/inventario.txt docs/revision.txt
ls docs
```

**Salida observada:**

```text
inventario.txt  revision.txt
```

**Comando(s):**

```bash
mv -i docs/revision.txt docs/informe.txt
ls docs
```

**Salida observada:**

```text
informe.txt  inventario.txt
```

**Comando(s):**

```bash
mv -i docs/informe.txt archivo/informe.txt
ls docs
ls archivo
```

**Salida observada:**

```text
inventario.txt
informe.txt
```

### Ejercicios 9 y 10 — Eliminación controlada

**Comando(s):**

```bash
cp -i archivo/informe.txt docs/borrador.txt
ls docs
pwd
rm -i docs/borrador.txt
ls docs
ls archivo
```

**Salida observada:**

```text
borrador.txt  inventario.txt
/home/ronald_mendoza_89/ucps-s02
rm: remove regular file 'docs/borrador.txt'? y
inventario.txt
informe.txt
```

`cp` no mostró texto; `rm -i` solicitó confirmación y se respondió `y`.

## Reto y explicación

**Propuesta antes de ejecutar:**

**Comando(s):**

```bash
cp -i docs/inventario.txt docs/nota.txt
ls docs
mv -i docs/nota.txt docs/nota-revisada.txt
ls docs
mv -i docs/nota-revisada.txt archivo/nota-revisada.txt
ls docs
ls archivo
```

**Salida observada:**

```text
inventario.txt  nota.txt
inventario.txt  nota-revisada.txt
inventario.txt
informe.txt  nota-revisada.txt
```

**Explicación:** `cp` conservó el inventario y creó una copia. Los dos `mv` cambiaron su nombre y ubicación. Las operaciones de copia y movimiento no mostraron texto; `ls` comprobó el resultado.

## Cierre

- Qué aprendí: navegar, leer archivos y controlar cambios con `cp`, `mv` y `rm`.
- Duda o error y cómo lo revisé: apareció `File exists` porque el directorio ya existía. Usé `mkdir -p` y comprobé las carpetas con `pwd` y `ls`.
- Qué quedó pendiente: publicar y comprobar el commit de esta bitácora en GitHub.
- Repositorio de destino: https://github.com/RONALD73002035/infra-ti-practica-01 (publicación de esta sesión pendiente de comprobación).

## Preguntas de la sesión

- **Diferencia entre copiar y mover:** copiar crea otro archivo y conserva el original; mover cambia la ruta o nombre del archivo sin crear otra copia.
- **Cómo salir de less:** pulsando `q`.
- **Precaución que tomé con rm:** verifiqué la ruta con `pwd` y usé `rm -i` únicamente sobre `docs/borrador.txt`, una copia desechable. Confirmé el nombre antes de responder `y` y comprobé que permanecían el inventario y el informe.
