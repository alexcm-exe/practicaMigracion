# **TECNOLÓGICO NACIONAL DE MÉXICO**
## **INSTITUTO TECNOLÓGICO DE MILPA ALTA II**
## **CUESTIONARIO: MIGRACIÓN DE BASES DE DATOS EN MARIADB**
### **ADMINISTRACIÓN DE BASE DE DATOS**
#### **Alumno:** Alexander Castañeda Meza
#### **Profesor:** Diego Alberto Bollas Paredes
##### **Fecha:** 26 de noviembre de 2026

---

## Preguntas y Respuestas

### 1. ¿Por qué se hace un respaldo antes de migrar?
Porque funciona como una medida de seguridad indispensable (plan de respaldo o *rollback*). Si ocurre algún error durante la exportación, la importación o el corte a producción (como corrupción de datos, fallos de red o pérdida de información), el respaldo previo garantiza que se pueda restaurar la base de datos de origen a su estado exacto anterior sin perder información.

---

### 2. ¿Para qué sirve la opción `--single-transaction`?
Sirve para realizar una exportación consistente de las tablas **InnoDB** dentro de una sola transacción, tomando una "fotografía" (*snapshot*) del estado de la base de datos al iniciar el respaldo **sin bloquear las tablas**. Esto permite que los usuarios y aplicaciones sigan leyendo y escribiendo datos mientras se genera el archivo `.sql`.

---

### 3. ¿Qué diferencia hay entre exportar con y sin `--databases`?
* **Con `--databases`:** el archivo `.sql` generado incluye las sentencias `CREATE DATABASE` y `USE nombre_bd;`, por lo que al importarlo siempre restaurará los datos en una base con el **mismo nombre** que tenía en el origen.
* **Sin `--databases`:** el archivo únicamente contiene la estructura de las tablas, vistas y datos (sin crear ni seleccionar una base específica), lo que permite importarlo libremente dentro de una base de datos destino con un **nombre distinto** (como de `biblioteca` a `biblioteca_nueva`).

---

### 4. ¿Qué dos pruebas permiten confirmar que los datos migraron sin pérdidas?
1. **Conteo de filas (`SELECT COUNT(*)`):** verifica que el número exacto de registros en cada tabla del destino coincida con el origen.
2. **Suma de verificación (`CHECKSUM TABLE`):** calcula un valor numérico único basado en el contenido real de cada tabla; si el *checksum* del origen y del destino son idénticos, se confirma que los datos son exactamente iguales y no sufrieron alteraciones.

---

### 5. Si el destino estuviera en otro servidor, ¿qué paso adicional sería necesario?
Sería necesario **transferir el archivo `.sql` al servidor remoto** antes de importarlo (por ejemplo, usando `scp` o `sftp` a través de la red), o bien enviarlo directamente por red mediante una tubería (`|`) conectándose al servidor destino con el parámetro `-h` (por ejemplo: `mariadb -h servidor_destino -u root -p`), asegurándose previamente de que el puerto `3306` y los permisos de red/firewall estén abiertos.