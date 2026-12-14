<p align="center">
  <img src="docs/assets/postgres-portada.svg" alt="SST y PESV — Base de datos en PostgreSQL" width="100%">
</p>

<p align="center">
  <strong>Información organizada. Procesos trazables.</strong><br>
  Diseño e implementación de una base de datos para SST y PESV.<br><br>
  <strong>Emily Murcia Forero · Nicole Inis Quintero</strong>
</p>

<p align="center">
  <a href="postgrest%20nicole%20y%20emily%20examen.md">Ver examen completo</a> ·
  <a href="#contenido-del-examen">Contenido</a> ·
  <a href="#implementación">Implementación</a>
</p>

---

<p align="center">
  <strong>20 tablas</strong> ·
  <strong>15 procedimientos almacenados</strong> ·
  <strong>8 funciones almacenadas</strong>
</p>

## Acerca del proyecto

Este proyecto desarrolla una base de datos en **PostgreSQL** para administrar información de **Seguridad y Salud en el Trabajo (SST)** y del **Plan Estratégico de Seguridad Vial (PESV)** de varias organizaciones.

La solución reúne trabajadores, cargos, sistemas, módulos, plantillas y documentos. Incluye consultas e indicadores para hacer seguimiento a los procesos, junto con mecanismos para validar cambios, registrar auditorías y controlar bloqueos de edición.

> **Enfoque multi-tenant:** la información propia de cada organización se relaciona mediante su identificador. Las claves foráneas compuestas ayudan a evitar asociaciones entre registros de organizaciones diferentes.

## Contenido del examen

| Bloque | Desarrollo |
| :--- | :--- |
| **Modelo relacional** | Creación de 20 tablas, claves primarias, claves foráneas y restricciones de integridad. |
| **Datos de ejemplo** | Inserción de registros para consultar las entidades y sus relaciones. |
| **Consultas básicas** | Selección, filtros y ordenamiento de información. |
| **Consultas intermedias** | Cruces de tablas, agrupaciones y análisis de relaciones. |
| **Consultas avanzadas** | Indicadores y análisis del seguimiento documental. |
| **Vistas** | Vistas y vistas materializadas para organizar consultas y resúmenes. |
| **Procedimientos** | Operaciones para actualizar información y gestionar asignaciones. |
| **Funciones** | Cálculo de cantidades, porcentajes, clasificaciones y resultados tabulares. |
| **Triggers** | Validaciones automáticas, auditoría y control de bloqueos de edición. |

## Implementación

### Organizaciones y ubicación

Se modelan los tamaños empresariales y la ubicación por país, departamento y municipio. Las claves foráneas compuestas permiten comprobar la coherencia de esa jerarquía geográfica.

### Personas y cargos

Cada persona y cada cargo pertenecen a una organización. El modelo incluye restricciones para que una persona solo tenga asignado un cargo de su propia organización.

### Sistemas y módulos

Las organizaciones pueden tener sistemas SST y PESV asignados, junto con sus módulos. Se incorporan validaciones para habilitar módulos únicamente cuando el sistema correspondiente esté habilitado para la organización.

### Plantillas y documentos

Las plantillas se asignan a organizaciones y se relacionan con etapas PHVA. Los documentos manejan los estados `no_iniciado`, `borrador` y `finalizado`, con restricciones sobre su fecha de finalización.

### Integridad y auditoría

Se utilizan restricciones `CHECK`, `UNIQUE` y claves foráneas, complementadas con triggers. La tabla de auditoría registra los eventos contemplados por el proyecto.

### Bloqueos de edición

Los bloqueos incorporan vencimiento, validaciones y mecanismos de concurrencia para controlar la edición de los recursos.

## Ciclo PHVA

<p align="center">
  <img src="docs/assets/ciclo-phva.svg" alt="Ciclo PHVA: Planear, Hacer, Verificar y Actuar" width="100%">
</p>

El seguimiento de las plantillas se organiza mediante las cuatro etapas de mejora continua:

| Etapa | Nombre | Propósito |
| :---: | :--- | :--- |
| **P** | **Planear** | Definir objetivos, actividades y recursos. |
| **H** | **Hacer** | Desarrollar las actividades planificadas. |
| **V** | **Verificar** | Revisar resultados y hacer seguimiento. |
| **A** | **Actuar** | Aplicar ajustes y acciones de mejora. |

## Tecnologías utilizadas

| Tecnología | Uso en el proyecto |
| :--- | :--- |
| **PostgreSQL** | Motor de base de datos relacional. |
| **SQL** | Definición de tablas, carga de datos y consultas. |
| **PL/pgSQL** | Procedimientos, funciones y lógica de triggers. |
| **Docker** | Acceso al contenedor PostgreSQL indicado en el documento. |
| **Markdown** | Documentación del examen y presentación del repositorio. |

## Documento del examen

El documento principal reúne el planteamiento del problema, el código SQL y las soluciones de los ejercicios.

### [Abrir el examen de Emily y Nicole](postgrest%20nicole%20y%20emily%20examen.md)

Para seguir el desarrollo, consulta sus secciones en este orden:

1. **Modelo y datos:** creación de la base de datos, tablas y registros de ejemplo.
2. **Consultas:** ejercicios básicos, intermedios y avanzados.
3. **Vistas:** consultas orientadas a vistas y vistas materializadas.
4. **Lógica almacenada:** procedimientos, funciones y triggers.

El documento combina comandos de terminal, instrucciones de `psql` y bloques SQL. Cada bloque debe ejecutarse en el entorno correspondiente, respetando las dependencias entre tablas, vistas y rutinas.

## Autoras

- **Emily Murcia Forero**
- **Nicole Inis Quintero**

---

<p align="center">
  <strong>PostgreSQL · SST · PESV</strong><br>
  Proyecto académico · Emily Murcia Forero y Nicole Inis Quintero
</p>
