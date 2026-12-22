# Bitácora semana 02 sesión 04

## Identificación

- Estudiante: Ronald Aldair Mendoza Paucar
- Usuario de Linux: `ronald_mendoza_89`
- Usuario de GitHub: `RONALD73002035`
- Entorno utilizado: Ubuntu 22.04 LTS en Windows mediante WSL 1.
- Estado: ejecutado (práctica local).
- Ruta real de trabajo: `/home/ronald_mendoza_89/ucps-s02`.
- Caso: Tiendas Mass (datos ficticios de la guía, no registros empresariales reales).

## Comandos y resultados

### Ejercicios 11 a 13 — Búsquedas

**Comando(s):**

```bash
grep "ERROR" registros/servicios.log
```

**Salida observada:**

```text
08:05 ERROR caja01 sin_conexion
08:12 ERROR caja02 inventario_no_disponible
```

**Comando(s):**

```bash
grep -n "ERROR" registros/servicios.log
```

**Salida observada:**

```text
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
```

**Comando(s):**

```bash
grep -ni "ERROR" registros/servicios.log
```

**Salida observada:**

```text
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
7:08:18 error caja01 reintento_fallido
```

**Comando(s):**

```bash
find registros -type f -name "*.log"
```

**Salida observada:**

```text
registros/servicios.log
```

### Ejercicios 14 y 15 — Redirecciones

Los comandos con redirección no imprimieron texto en pantalla; las lecturas con `cat` mostraron el contenido guardado.

**Comando(s):**

```bash
grep -ni "ERROR" registros/servicios.log > reportes/errores.txt
cat reportes/errores.txt
```

**Salida observada:**

```text
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
7:08:18 error caja01 reintento_fallido
```

**Comando(s):**

```bash
printf "Revision de practica completada\n" >> reportes/errores.txt
cat reportes/errores.txt
```

**Salida observada:**

```text
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
7:08:18 error caja01 reintento_fallido
Revision de practica completada
```

### Ejercicios 16 y 17 — Tuberías y reporte

**Comando(s):**

```bash
grep -i "ERROR" registros/servicios.log | grep "caja01"
```

**Salida observada:**

```text
08:05 ERROR caja01 sin_conexion
08:18 error caja01 reintento_fallido
```

**Comando(s):**

```bash
grep -i "ERROR" registros/servicios.log | grep "caja01" > reportes/caja01.txt
cat reportes/caja01.txt
ls reportes
```

**Salida observada:**

```text
08:05 ERROR caja01 sin_conexion
08:18 error caja01 reintento_fallido
caja01.txt  errores.txt
```

La redirección no mostró texto; `cat` verificó las dos coincidencias y `ls` confirmó ambos reportes.

### Verificación final

**Comando(s):**

```bash
pwd
find . -type f
```

**Salida observada:**

```text
/home/ronald_mendoza_89/ucps-s02
./archivo/informe.txt
./archivo/nota-revisada.txt
./docs/inventario.txt
./registros/servicios.log
./reportes/caja01.txt
./reportes/errores.txt
```

## Reto y explicación

**Propuesta antes de ejecutar:** `grep -i "ERROR" registros/servicios.log | grep "caja01" > reportes/caja01.txt`.

**Resultado observado:** dos eventos, uno a las 08:05 y otro a las 08:18, guardados en `reportes/caja01.txt`.

**Explicación:** el primer filtro encuentra errores sin distinguir mayúsculas y minúsculas; el segundo conserva únicamente los de caja01. El operador `>` guarda la salida en un reporte separado.

## Cierre

- Qué aprendí: buscar coincidencias, localizar archivos y crear reportes mediante redirecciones y tuberías.
- Duda o error y cómo lo revisé: `grep "ERROR"` mostró dos coincidencias y no incluyó la línea en minúsculas. Comparé las salidas con `grep -ni`, que mostró las líneas 2, 5 y 7.
- Qué quedó pendiente: publicar esta bitácora y `caja01.txt` y verificar su commit.
- Repositorio de destino: https://github.com/RONALD73002035/infra-ti-practica-01 (publicación de esta sesión pendiente de comprobación).

## Preguntas de la sesión

- **Diferencia entre grep y find:** `grep` busca líneas coincidentes dentro del contenido; `find` localiza archivos mediante criterios de búsqueda como nombre y tipo.
- **Qué hacen >, >> y |:** `>` crea o reemplaza el archivo de destino; `>>` agrega al final sin eliminar el contenido anterior; `|` envía la salida de un comando a otro.
- **Qué evidencia muestra el caso caja01 y qué no permite concluir:** el registro simulado muestra `sin_conexion` a las 08:05 y `reintento_fallido` a las 08:18. No permite demostrar la causa raíz ni afirmar que exista una falla real en Tiendas Mass.
