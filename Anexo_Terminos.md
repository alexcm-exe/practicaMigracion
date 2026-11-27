# **TECNOLÓGICO NACIONAL DE MÉXICO**
## **INSTITUTO TECNOLÓGICO DE MILPA ALTA II**
## **ANEXO: INVESTIGACIÓN DE TÉRMINOS Y HERRAMIENTAS (MIGRACIÓN)**
### **ADMINISTRACIÓN DE BASE DE DATOS**
#### **Alumno:** Alexander Castañeda Meza
#### **Profesor:** Diego Alberto Bollas Paredes
##### **Fecha:** 26 de noviembre de 2026

---

## Glosario de Términos y Herramientas

* **`CHECKSUM TABLE`:** Comando SQL de MariaDB que calcula una suma de verificación numérica a partir de todas las filas de una tabla. Se utiliza para validar migraciones comparando el valor obtenido en el origen contra el destino; si coinciden, los datos son idénticos.
* **Opción `--single-transaction`:** Parámetro de `mariadb-dump` que envuelve la exportación en una sola transacción para tablas InnoDB, logrando un respaldo consistente en caliente sin bloquear el acceso a los datos.
* **Opciones `--routines`, `--triggers`, `--events`:** Parámetros de `mariadb-dump` que aseguran incluir en el archivo de respaldo la lógica almacenada de la base de datos: procedimientos/funciones almacenadas, disparadores (*triggers*) y eventos programados.
* **Integridad referencial (`FOREIGN KEY`):** Regla de las bases de datos relacionales que garantiza que las relaciones entre tablas se mantengan válidas (por ejemplo, impidiendo insertar un libro con un `autor_id` que no existe en la tabla `autores`).
* **Migración homogénea vs. heterogénea:** Una migración **homogénea** ocurre entre el mismo motor de base de datos (por ejemplo, de MariaDB a MariaDB), mientras que una **heterogénea** implica trasladar datos entre motores distintos (como de PostgreSQL o SQL Server hacia MariaDB), requiriendo conversión de tipos de datos y sintaxis.
* **Estrategias de migración (Big Bang, Con replicación, Por fases):**
  * **Big Bang:** se detiene el sistema, se migra todo de golpe y se reanuda en el nuevo servidor.
  * **Con replicación:** el servidor destino se sincroniza en tiempo real como réplica del origen para reducir al mínimo el tiempo de inactividad.
  * **Por fases:** se migra gradualmente por módulos o tablas.
* **Corte (*Cutover*) y Plan de reversión (*Rollback*):** El *cutover* es el momento en que se detienen las escrituras en el origen y se redirige la aplicación al nuevo servidor. El *rollback* es el plan de contingencia para regresar inmediatamente al servidor de origen si surge algún fallo crítico durante el corte.
* **`scp` (Secure Copy Protocol):** Herramienta de línea de comandos en Linux que permite copiar archivos de forma segura entre dos servidores a través de SSH (muy utilizada para enviar archivos `.sql` al servidor destino).
* **`utf8mb4` y `DEFINER`:** `utf8mb4` es el conjunto de caracteres (*charset*) recomendado en MariaDB para soportar correctamente acentos, la letra `ñ` y emojis sin corrupción de texto. El `DEFINER` indica el usuario propietario que creó una vista, trigger o procedimiento; si ese usuario no existe en el servidor destino, puede causar errores al importar.