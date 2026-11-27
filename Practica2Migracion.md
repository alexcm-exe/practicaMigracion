# **TECNOLÓGICO NACIONAL DE MÉXICO**
## **INSTITUTO TECNOLÓGICO DE MILPA ALTA II**
## **PRÁCTICA 2: MIGRACIÓN DE UNA BASE DE DATOS EN MARIADB**
### **ADMINISTRACIÓN DE BASE DE DATOS**
#### **Alumno:** Alexander Castañeda Meza
#### **Profesor:** Diego Alberto Bollas Paredes
##### **Fecha:** 26 de noviembre de 2026

---

## Introducción

La **migración de bases de datos** es el proceso de trasladar la estructura, los datos y la lógica (como vistas, llaves foráneas, procedimientos o triggers) desde una base de datos de origen hacia un destino nuevo, asegurando que no haya pérdida de información ni corrupción de datos.

En esta práctica realicé una migración homogénea en **MariaDB** desde la terminal, trasladando la base de datos `biblioteca` (con sus tablas relacionadas y una vista) hacia una nueva base llamada `biblioteca_nueva`, aplicando un respaldo de seguridad previo y validando la integridad final mediante conteos, `CHECKSUM TABLE` y pruebas de integridad referencial.

### ✅ Objetivos de la Práctica

- [ ] Preparar el entorno de trabajo y crear la base de datos de origen (`biblioteca`).
- [ ] Registrar métricas iniciales (conteos y *checksum*) y realizar un respaldo de seguridad previo.
- [ ] Exportar e importar la base de datos hacia el nuevo destino (`biblioteca_nueva`).
- [ ] Validar la migración comprobando datos, vistas, llaves foráneas y estructura.

---

## Desarrollo

### Preparación del Entorno (Requisitos)

Antes de comenzar, creé una carpeta de trabajo en la terminal para guardar los archivos `.sql` de la práctica:

```bash
mkdir practica2 && cd practica2
```

---

### Paso 1. Crear la base de datos de origen

Ingresé al cliente de MariaDB:

```bash
mariadb -u root -p
```

Creé la base de datos `biblioteca`, las tablas `autores` y `libros` (con su respectiva llave foránea), inserté los registros iniciales y generé la vista `v_libros_autor`:

```sql
CREATE DATABASE biblioteca;
USE biblioteca;

CREATE TABLE autores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    pais VARCHAR(50)
);

CREATE TABLE libros (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL,
    anio INT,
    autor_id INT NOT NULL,
    FOREIGN KEY (autor_id) REFERENCES autores(id)
);

INSERT INTO autores (nombre, pais) VALUES
('Gabriel Garcia Marquez', 'Colombia'),
('Julio Cortazar', 'Argentina'),
('Octavio Paz', 'Mexico');

INSERT INTO libros (titulo, anio, autor_id) VALUES
('Cien anos de soledad', 1967, 1),
('El amor en los tiempos del colera', 1985, 1),
('Rayuela', 1963, 2),
('El laberinto de la soledad', 1950, 3);

CREATE VIEW v_libros_autor AS
SELECT l.titulo, l.anio, a.nombre AS autor
FROM libros l
JOIN autores a ON a.id = l.autor_id;

SELECT * FROM v_libros_autor;
```

**Resultado obtenido:** La vista mostró correctamente los 4 libros junto con su respectivo autor. Posteriormente salí con `EXIT;`.

*Captura de la creación de la base de datos y consulta de la vista:*
<img src="./capturas/t_v_libros_autor.png" width="80%">

---

### Paso 2. Registrar los datos del origen

Consulté el total de registros y el valor de `Checksum` de ambas tablas para tener una referencia exacta antes de migrar:

```bash
mariadb -u root -p -e "
SELECT COUNT(*) AS autores FROM biblioteca.autores;
SELECT COUNT(*) AS libros FROM biblioteca.libros;
CHECKSUM TABLE biblioteca.autores, biblioteca.libros;"
```

**Datos anotados del origen:**
- **Autores:** `3`
- **Libros:** `4`
- **Checksum `autores`:** `4192191419`
- **Checksum `libros`:** `1759993422`

*Captura de los conteos y checksums en el origen:*
<img src="./capturas/checksum.png" width="80%">

---

### Paso 3. Hacer un respaldo de seguridad antes de migrar

Siguiendo la regla de oro de respaldar siempre antes de migrar, generé el archivo `respaldo_previo.sql` y verifiqué su tamaño con el siguiente comando:

```bash
mariadb-dump -u root -p --databases biblioteca > respaldo_previo.sql
ls -lh respaldo_previo.sql
```

**Resultado obtenido:** El archivo `respaldo_previo.sql` se creó correctamente.

*Captura del respaldo previo de seguridad:*
<img src="./capturas/respaldo.png" width="80%">

---

### Paso 4. Exportar la base de datos

Exporté la base de datos **sin** la opción `--databases` para evitar que el archivo incluya `CREATE DATABASE biblioteca` y así poder importarlo en una base con otro nombre:

```bash
mariadb-dump -u root -p --single-transaction --routines --triggers --events biblioteca > biblioteca_migracion.sql
```

---

### Paso 5 y 6. Crear la base de datos de destino e importar

Creé la base de datos `biblioteca_nueva` e importé el archivo `biblioteca_migracion.sql` dentro de ella:

```bash
mariadb -u root -p -e "CREATE DATABASE biblioteca_nueva;"
mariadb -u root -p biblioteca_nueva < biblioteca_migracion.sql
```

**Resultado obtenido:** La importación finalizó sin mostrar errores.

*Captura de la exportación, creación del destino e importación:*
<img src="./capturas/importacion.png" width="80%">

---

### Paso 7. Validar la migración

#### 7.1 Comparar conteos y checksum

```bash
mariadb -u root -p -e "
SELECT COUNT(*) AS autores FROM biblioteca_nueva.autores;
SELECT COUNT(*) AS libros FROM biblioteca_nueva.libros;
CHECKSUM TABLE biblioteca_nueva.autores, biblioteca_nueva.libros;"
```

**Resultado obtenido:** 3 autores, 4 libros y los mismos valores de `Checksum` obtenidos en el Paso 2.

#### 7.2 Verificar que la vista funciona

```bash
mariadb -u root -p -e "SELECT * FROM biblioteca_nueva.v_libros_autor;"
```

**Resultado obtenido:** Se mostraron los mismos 4 libros con su autor.

*Captura de conteos, checksums y funcionamiento de la vista en el destino:*
<img src="./capturas/tabla.png" width="80%">

#### 7.3 Verificar la integridad referencial

Intenté insertar un libro con un `autor_id` inexistente (`999`) para comprobar que la clave foránea también se migró:

```bash
mariadb -u root -p -e "INSERT INTO biblioteca_nueva.libros (titulo, anio, autor_id) VALUES ('Prueba', 2020, 999);"
```

**Resultado obtenido:** MariaDB devolvió un error de restricción de clave foránea (`Cannot add or update a child row: a foreign key constraint fails`), confirmando que la integridad referencial sigue activa.

#### 7.4 Verificar la estructura

```bash
mariadb -u root -p -e "SHOW CREATE TABLE biblioteca_nueva.libros\G"
```

*Captura de la prueba de clave foránea y estructura de la tabla `libros`:*
<img src="./capturas/integridad.png" width="80%">

---

### Paso 8. Registro de resultados


| Comprobación | Origen (`biblioteca`) | Destino (`biblioteca_nueva`) | ¿Coincide? |
|---|---|---|---|
| Filas en `autores` | 3 | 3 | Sí |
| Filas en `libros` | 4 | 4 | Sí |
| Checksum `autores` | `4192191419` | `4192191419` | Sí |
| Checksum `libros` | `1759993422` | `1759993422` | Sí |
| Vista `v_libros_autor` funciona | Sí | Sí | Sí |
| Clave foránea activa | Sí | Sí | Sí |

---

## Conclusiones

Con esta práctica comprobé que migrar una base de datos en MariaDB no consiste únicamente en copiar tablas, sino en seguir un proceso ordenado que incluye un respaldo previo de seguridad y una validación exhaustiva al finalizar. 

El uso de `mariadb-dump` sin la bandera `--databases` permitió trasladar de forma limpia tanto los datos como las vistas y llaves foráneas hacia una base con distinto nombre, mientras que la comparación de conteos, el comando `CHECKSUM TABLE` y la prueba de inserción inválida confirmaron al 100% que la migración se realizó sin pérdidas ni alteraciones.