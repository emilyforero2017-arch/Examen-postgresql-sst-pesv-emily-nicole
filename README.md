# PostgreSQL · SST y PESV

### Diseño e implementación de una base de datos para la gestión organizacional

**Autoras:** Emily Murcia Forero y Nicole Inis Quintero.

---

## Presentación

Este proyecto académico desarrolla una base de datos en PostgreSQL para gestionar información de Seguridad y Salud en el Trabajo (SST) y del Plan Estratégico de Seguridad Vial (PESV).

La solución permite organizar trabajadores, cargos, sistemas, módulos, plantillas y documentos de varias organizaciones, incorporando reglas de integridad, seguimiento documental y auditoría.

## Objetivo

Diseñar e implementar una base de datos relacional que permita administrar información de varias organizaciones, mantener relaciones coherentes entre sus registros y consultar indicadores para apoyar el seguimiento de sus procesos.

## Alcance del desarrollo

| Componente | Contenido |
| :--- | :--- |
| Modelo relacional | 20 tablas con claves primarias, claves foráneas y restricciones. |
| Datos de ejemplo | Registros para explorar las entidades y sus relaciones. |
| Consultas | Ejercicios básicos, intermedios y avanzados. |
| Vistas | Vistas y vistas materializadas para organizar consultas e indicadores. |
| Procedimientos almacenados | 15 procedimientos para gestionar operaciones y asignaciones. |
| Funciones almacenadas | 8 funciones para obtener cantidades, porcentajes y clasificaciones. |
| Triggers | Validaciones automáticas, auditoría y control de bloqueos de edición. |

## Organización de la información

El modelo utiliza un enfoque **multi-tenant**: la información propia de cada organización se relaciona mediante su identificador.

Las claves foráneas compuestas ayudan a evitar asociaciones entre registros de organizaciones diferentes.

### Organizaciones y ubicación

Administración de organizaciones, tamaños empresariales, países, departamentos y municipios, con restricciones para mantener la coherencia geográfica.

### Personas y cargos

Registro de personas y cargos asociados a cada organización. Una persona solo puede tener asignado un cargo de su propia organización.

### Sistemas y módulos

Asignación de sistemas SST y PESV a las organizaciones y gestión de sus módulos habilitados.

### Plantillas y documentos

Asignación de plantillas por organización y etapa PHVA, junto con el seguimiento de documentos en los estados:

- `no_iniciado`
- `borrador`
- `finalizado`

### Auditoría y edición

Registro de los eventos contemplados por el proyecto y control de bloqueos de edición mediante vencimientos, validaciones y mecanismos de concurrencia.

## Ciclo PHVA

Las plantillas se relacionan con las cuatro etapas de mejora continua:

| Etapa | Nombre | Propósito |
| :---: | :--- | :--- |
| P | Planear | Definir objetivos, actividades y recursos. |
| H | Hacer | Desarrollar las actividades planificadas. |
| V | Verificar | Revisar resultados y hacer seguimiento. |
| A | Actuar | Aplicar ajustes y acciones de mejora. |

## Integridad de los datos

La implementación utiliza:

- Claves primarias para identificar los registros.
- Claves foráneas para conservar las relaciones.
- Restricciones `UNIQUE` para evitar duplicados.
- Restricciones `CHECK` para validar valores y estados.
- Triggers para aplicar reglas y registrar eventos.
- Transacciones y bloqueos para coordinar operaciones.

## Tecnologías utilizadas

| Tecnología | Aplicación |
| :--- | :--- |
| PostgreSQL | Motor de base de datos relacional. |
| SQL | Creación de tablas, inserción de datos y consultas. |
| PL/pgSQL | Procedimientos, funciones y lógica de triggers. |
| Docker | Acceso al contenedor PostgreSQL indicado en el documento. |
| Markdown | Documentación del examen y del repositorio. |

## Documento del examen

El documento principal contiene el planteamiento del problema, la implementación SQL y las soluciones de los ejercicios.

**[Consultar el examen completo](postgrest%20nicole%20y%20emily%20examen.md)**

### Orden de consulta

1. Creación de la base de datos y las tablas.
2. Inserción de datos de ejemplo.
3. Consultas básicas, intermedias y avanzadas.
4. Vistas y vistas materializadas.
5. Procedimientos almacenados.
6. Funciones almacenadas.
7. Triggers.

El documento combina comandos de terminal, instrucciones de `psql` y bloques SQL. Cada bloque debe ejecutarse en su entorno correspondiente, respetando las dependencias entre los objetos de la base de datos.

## Autoras

- **Emily Murcia Forero**
- **Nicole Inis Quintero**

---

*Proyecto académico de PostgreSQL aplicado a la gestión de SST y PESV.*
