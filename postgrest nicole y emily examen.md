

# Diseño e implementación de una base de datos para la gestión de SST y PESV utilizando PostgreSQL- 

EMILY MURCIA FORERO Y NICOLE INIS QUINTERO

- #### INTRODUCCION

  Las organizaciones necesitan gestionar de forma ordenada los datos, documentos y actividades asociados a la Seguridad y Salud en el Trabajo (SST) y al Plan Estratégico de Seguridad Vial (PESV). Una plataforma compartida debe facilitar el seguimiento de estos procesos y proteger la información de cada empresa.

  En este proyecto se desarrollará una solución de datos en PostgreSQL con un enfoque multi-tenant. Los estudiantes trabajarán con organizaciones, personas, cargos, sistemas, módulos, plantillas, formatos, etapas PHVA y ubicaciones geográficas. También construirán mecanismos para consultar indicadores, automatizar reglas y controlar la integridad de los datos.



- #### PLANTEAMIENTO DEL PROBLEMA

  Una empresa de servicios desea contar con una plataforma para administrar las actividades SST y PESV de varias organizaciones. Cada organización debe gestionar sus trabajadores, cargos, módulos habilitados y documentos, manteniendo sus datos separados de los de las demás.

  La plataforma debe facilitar el seguimiento documental por sistema y por etapa PHVA, identificar información faltante y producir indicadores para apoyar la toma de decisiones. También debe prevenir asignaciones inválidas, conservar trazabilidad de los cambios y reducir problemas causados por ediciones simultáneas.



### BASE DE DATOS 



- DIAGRAMA RELACIONAL

```postgresql
docker exec -it postgres_db psql -U bkseducate -d bkddb
CREATE DATABASE examen_sst_pesv;
\c examen_sst_pesv

BEGIN;

-- 01. Tamaños empresariales
CREATE TABLE tamanos_empresa (
    id SERIAL PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL UNIQUE
);

-- 02. Países
CREATE TABLE paises (
    id SERIAL PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

-- 03. Departamentos
CREATE TABLE departamentos (
    id SERIAL PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    pais_id INTEGER NOT NULL,

    CONSTRAINT fk_departamentos_pais
        FOREIGN KEY (pais_id)
        REFERENCES paises(id),

    CONSTRAINT uq_departamentos_pais_nombre
        UNIQUE (pais_id, nombre),

    CONSTRAINT uq_departamentos_id_pais
        UNIQUE (id, pais_id)
);

-- 04. Municipios
CREATE TABLE municipios (
    id SERIAL PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    departamento_id INTEGER NOT NULL,

    CONSTRAINT fk_municipios_departamento
        FOREIGN KEY (departamento_id)
        REFERENCES departamentos(id),

    CONSTRAINT uq_municipios_departamento_nombre
        UNIQUE (departamento_id, nombre),

    CONSTRAINT uq_municipios_id_departamento
        UNIQUE (id, departamento_id)
);

-- 05. Organizaciones
CREATE TABLE organizaciones (
    id SERIAL PRIMARY KEY,
    nombre VARCHAR(150) NOT NULL,
    telefono VARCHAR(30),
    correo VARCHAR(150),
    activa BOOLEAN NOT NULL DEFAULT TRUE,
    tamano_empresa_id INTEGER NOT NULL,
    pais_id INTEGER,
    departamento_id INTEGER,
    municipio_id INTEGER,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    fecha_cambio_estado TIMESTAMPTZ,

    CONSTRAINT fk_organizaciones_tamano
        FOREIGN KEY (tamano_empresa_id)
        REFERENCES tamanos_empresa(id),

    CONSTRAINT fk_organizaciones_pais
        FOREIGN KEY (pais_id)
        REFERENCES paises(id),

    CONSTRAINT ck_organizaciones_departamento_pais
        CHECK (departamento_id IS NULL OR pais_id IS NOT NULL),

    CONSTRAINT fk_organizaciones_departamento_pais
        FOREIGN KEY (departamento_id, pais_id)
        REFERENCES departamentos(id, pais_id),

    CONSTRAINT ck_organizaciones_municipio_departamento
        CHECK (municipio_id IS NULL OR departamento_id IS NOT NULL),

    CONSTRAINT fk_organizaciones_municipio_departamento
        FOREIGN KEY (municipio_id, departamento_id)
        REFERENCES municipios(id, departamento_id)
);

-- 06. Cargos
CREATE TABLE cargos (
    id SERIAL PRIMARY KEY,
    organizacion_id INTEGER NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    descripcion TEXT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_cargos_organizacion
        FOREIGN KEY (organizacion_id)
        REFERENCES organizaciones(id),

    CONSTRAINT uq_cargos_organizacion_nombre
        UNIQUE (organizacion_id, nombre),

    CONSTRAINT uq_cargos_organizacion_id
        UNIQUE (organizacion_id, id)
);

-- 07. Personas
CREATE TABLE personas (
    id SERIAL PRIMARY KEY,
    organizacion_id INTEGER NOT NULL,
    nombres VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    correo VARCHAR(150),
    activa BOOLEAN NOT NULL DEFAULT TRUE,
    cargo_id INTEGER,

    CONSTRAINT fk_personas_organizacion
        FOREIGN KEY (organizacion_id)
        REFERENCES organizaciones(id),

    CONSTRAINT fk_personas_cargo_organizacion
        FOREIGN KEY (organizacion_id, cargo_id)
        REFERENCES cargos(organizacion_id, id)
        ON DELETE RESTRICT,

    CONSTRAINT uq_personas_organizacion_id
        UNIQUE (organizacion_id, id)
);

-- 08. Sistemas
CREATE TABLE sistemas (
    id SERIAL PRIMARY KEY,
    codigo VARCHAR(20) NOT NULL UNIQUE,
    nombre VARCHAR(150) NOT NULL UNIQUE
);

-- 09. Módulos
CREATE TABLE modulos (
    id SERIAL PRIMARY KEY,
    sistema_id INTEGER NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    orden_presentacion INTEGER NOT NULL,

    CONSTRAINT fk_modulos_sistema
        FOREIGN KEY (sistema_id)
        REFERENCES sistemas(id),

    CONSTRAINT uq_modulos_sistema_nombre
        UNIQUE (sistema_id, nombre),

    CONSTRAINT uq_modulos_id_sistema
        UNIQUE (id, sistema_id),

    CONSTRAINT ck_modulos_orden_presentacion
        CHECK (orden_presentacion > 0)
);

-- 10. Sistemas asignados a organizaciones
CREATE TABLE organizaciones_sistemas (
    organizacion_id INTEGER NOT NULL,
    sistema_id INTEGER NOT NULL,
    habilitado BOOLEAN NOT NULL DEFAULT TRUE,

    CONSTRAINT pk_organizaciones_sistemas
        PRIMARY KEY (organizacion_id, sistema_id),

    CONSTRAINT fk_organizaciones_sistemas_organizacion
        FOREIGN KEY (organizacion_id)
        REFERENCES organizaciones(id),

    CONSTRAINT fk_organizaciones_sistemas_sistema
        FOREIGN KEY (sistema_id)
        REFERENCES sistemas(id)
);

-- 11. Módulos asignados a organizaciones
CREATE TABLE organizaciones_modulos (
    id SERIAL PRIMARY KEY,
    organizacion_id INTEGER NOT NULL,
    modulo_id INTEGER NOT NULL,
    sistema_id INTEGER NOT NULL,
    habilitado BOOLEAN NOT NULL DEFAULT TRUE,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_organizaciones_modulos_organizacion_modulo
        UNIQUE (organizacion_id, modulo_id),

    CONSTRAINT fk_organizaciones_modulos_modulo_sistema
        FOREIGN KEY (modulo_id, sistema_id)
        REFERENCES modulos(id, sistema_id),

    CONSTRAINT fk_organizaciones_modulos_organizacion_sistema
        FOREIGN KEY (organizacion_id, sistema_id)
        REFERENCES organizaciones_sistemas(
            organizacion_id,
            sistema_id
        )
);

-- 12. Etapas PHVA
CREATE TABLE etapas_phva (
    id SERIAL PRIMARY KEY,
    codigo CHAR(1) NOT NULL UNIQUE,
    nombre VARCHAR(20) NOT NULL UNIQUE,
    orden INTEGER NOT NULL UNIQUE,

    CONSTRAINT ck_etapas_phva_codigo
        CHECK (codigo IN ('P', 'H', 'V', 'A')),

    CONSTRAINT ck_etapas_phva_orden
        CHECK (orden BETWEEN 1 AND 4)
);

-- 13. Plantillas del catálogo
CREATE TABLE plantillas (
    id SERIAL PRIMARY KEY,
    sistema_id INTEGER NOT NULL,
    nombre VARCHAR(150) NOT NULL,
    descripcion TEXT,

    CONSTRAINT fk_plantillas_sistema
        FOREIGN KEY (sistema_id)
        REFERENCES sistemas(id),

    CONSTRAINT uq_plantillas_sistema_nombre
        UNIQUE (sistema_id, nombre),

    CONSTRAINT uq_plantillas_id_sistema
        UNIQUE (id, sistema_id)
);

-- 14. Plantillas asignadas a organizaciones
CREATE TABLE organizaciones_plantillas (
    id SERIAL PRIMARY KEY,
    organizacion_id INTEGER NOT NULL,
    plantilla_id INTEGER NOT NULL,
    sistema_id INTEGER NOT NULL,
    etapa_phva_id INTEGER NOT NULL,
    estado VARCHAR(10) NOT NULL DEFAULT 'activa',
    updated_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_org_plantillas_organizacion_plantilla
        UNIQUE (organizacion_id, plantilla_id),

    CONSTRAINT uq_org_plantillas_organizacion_id
        UNIQUE (organizacion_id, id),

    CONSTRAINT fk_org_plantillas_plantilla_sistema
        FOREIGN KEY (plantilla_id, sistema_id)
        REFERENCES plantillas(id, sistema_id),

    CONSTRAINT fk_org_plantillas_organizacion_sistema
        FOREIGN KEY (organizacion_id, sistema_id)
        REFERENCES organizaciones_sistemas(
            organizacion_id,
            sistema_id
        ),

    CONSTRAINT fk_org_plantillas_etapa
        FOREIGN KEY (etapa_phva_id)
        REFERENCES etapas_phva(id)
        ON DELETE RESTRICT,

    CONSTRAINT ck_org_plantillas_estado
        CHECK (estado IN ('activa', 'inactiva'))
);

-- 15. Documentos
CREATE TABLE documentos (
    id SERIAL PRIMARY KEY,
    organizacion_id INTEGER NOT NULL,
    organizacion_plantilla_id INTEGER NOT NULL,
    titulo VARCHAR(200) NOT NULL,
    estado VARCHAR(15) NOT NULL DEFAULT 'no_iniciado',
    contenido TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    fecha_finalizacion TIMESTAMPTZ,

    CONSTRAINT uq_documentos_organizacion_id
        UNIQUE (organizacion_id, id),

    CONSTRAINT fk_documentos_asignacion
        FOREIGN KEY (organizacion_id, organizacion_plantilla_id)
        REFERENCES organizaciones_plantillas(
            organizacion_id,
            id
        )
        ON DELETE RESTRICT,

    CONSTRAINT ck_documentos_estado
        CHECK (
            estado IN ('no_iniciado', 'borrador', 'finalizado')
        ),

    CONSTRAINT ck_documentos_finalizacion
        CHECK (
            (estado = 'finalizado'
             AND fecha_finalizacion IS NOT NULL)
            OR
            (estado <> 'finalizado'
             AND fecha_finalizacion IS NULL)
        ),

    CONSTRAINT ck_documentos_fechas
        CHECK (
            fecha_finalizacion IS NULL
            OR fecha_finalizacion >= created_at
        )
);

-- 16. Formatos
CREATE TABLE formatos (
    id SERIAL PRIMARY KEY,
    modulo_id INTEGER NOT NULL,
    nombre VARCHAR(150) NOT NULL,
    descripcion TEXT,

    CONSTRAINT fk_formatos_modulo
        FOREIGN KEY (modulo_id)
        REFERENCES modulos(id),

    CONSTRAINT uq_formatos_modulo_nombre
        UNIQUE (modulo_id, nombre)
);

-- 17. Instrumentos de evaluación
CREATE TABLE evaluaciones (
    id SERIAL PRIMARY KEY,
    plantilla_id INTEGER NOT NULL UNIQUE,
    objetivo TEXT NOT NULL,
    puntaje_maximo NUMERIC(8,2) NOT NULL,

    CONSTRAINT fk_evaluaciones_plantilla
        FOREIGN KEY (plantilla_id)
        REFERENCES plantillas(id),

    CONSTRAINT ck_evaluaciones_puntaje_maximo
        CHECK (puntaje_maximo > 0)
);

-- 18. Recursos editables
CREATE TABLE recursos_edicion (
    id SERIAL PRIMARY KEY,
    organizacion_id INTEGER NOT NULL,
    organizacion_plantilla_id INTEGER UNIQUE,
    documento_id INTEGER UNIQUE,

    CONSTRAINT uq_recursos_edicion_organizacion_id
        UNIQUE (organizacion_id, id),

    CONSTRAINT fk_recursos_edicion_organizacion
        FOREIGN KEY (organizacion_id)
        REFERENCES organizaciones(id),

    CONSTRAINT fk_recursos_edicion_asignacion
        FOREIGN KEY (
            organizacion_id,
            organizacion_plantilla_id
        )
        REFERENCES organizaciones_plantillas(
            organizacion_id,
            id
        )
        ON DELETE CASCADE,

    CONSTRAINT fk_recursos_edicion_documento
        FOREIGN KEY (organizacion_id, documento_id)
        REFERENCES documentos(organizacion_id, id)
        ON DELETE CASCADE,

    CONSTRAINT ck_recursos_edicion_destino
        CHECK (
            (organizacion_plantilla_id IS NOT NULL
             AND documento_id IS NULL)
            OR
            (organizacion_plantilla_id IS NULL
             AND documento_id IS NOT NULL)
        )
);

-- 19. Bloqueos de edición
CREATE TABLE bloqueos_edicion (
    id SERIAL PRIMARY KEY,
    organizacion_id INTEGER NOT NULL,
    recurso_id INTEGER NOT NULL,
    persona_id INTEGER NOT NULL,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    vence_en TIMESTAMPTZ NOT NULL,
    liberado_en TIMESTAMPTZ,

    CONSTRAINT fk_bloqueos_recurso
        FOREIGN KEY (organizacion_id, recurso_id)
        REFERENCES recursos_edicion(organizacion_id, id)
        ON DELETE CASCADE,

    CONSTRAINT fk_bloqueos_persona
        FOREIGN KEY (organizacion_id, persona_id)
        REFERENCES personas(organizacion_id, id),

    CONSTRAINT ck_bloqueos_vencimiento
        CHECK (vence_en > created_at),

    CONSTRAINT ck_bloqueos_liberacion
        CHECK (
            (activo = TRUE AND liberado_en IS NULL)
            OR
            (activo = FALSE
             AND liberado_en IS NOT NULL
             AND liberado_en >= created_at)
        )
);

-- Impide dos bloqueos marcados activos para el mismo recurso.
CREATE UNIQUE INDEX uq_bloqueos_recurso_activo
ON bloqueos_edicion (recurso_id)
WHERE activo = TRUE;

-- 20. Auditoría
CREATE TABLE auditoria (
    id BIGSERIAL PRIMARY KEY,
    organizacion_id INTEGER NOT NULL,
    entidad VARCHAR(60) NOT NULL,
    registro_id INTEGER NOT NULL,
    accion VARCHAR(10) NOT NULL,
    datos_anteriores JSONB,
    datos_nuevos JSONB,
    fecha TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    usuario_bd TEXT NOT NULL DEFAULT CURRENT_USER,

    CONSTRAINT fk_auditoria_organizacion
        FOREIGN KEY (organizacion_id)
        REFERENCES organizaciones(id),

    CONSTRAINT ck_auditoria_accion
        CHECK (accion IN ('INSERT', 'UPDATE', 'DELETE'))
);

COMMIT;

BEGIN;

SET LOCAL TIME ZONE 'America/Bogota';

-- =====================================================
-- 01. TAMAÑOS EMPRESARIALES: 4 registros
-- =====================================================

INSERT INTO tamanos_empresa (nombre)
VALUES
    ('Microempresa'),
    ('Pequeña'),
    ('Mediana'),
    ('Grande');

-- =====================================================
-- 02. PAÍSES: 4 registros
-- =====================================================

INSERT INTO paises (nombre)
VALUES
    ('Colombia'),
    ('Ecuador'),
    ('Perú'),
    ('Chile');

-- =====================================================
-- 03. DEPARTAMENTOS: 8 registros
-- =====================================================

INSERT INTO departamentos (nombre, pais_id)
SELECT
    datos.nombre,
    p.id
FROM (
    VALUES
        ('Antioquia', 'Colombia'),
        ('Cundinamarca', 'Colombia'),
        ('Valle del Cauca', 'Colombia'),
        ('Atlántico', 'Colombia'),
        ('Santander', 'Colombia'),
        ('Pichincha', 'Ecuador'),
        ('Lima', 'Perú'),
        ('Región Metropolitana de Santiago', 'Chile')
) AS datos (nombre, pais)
JOIN paises p
    ON p.nombre = datos.pais;

-- =====================================================
-- 04. MUNICIPIOS: 10 registros
-- =====================================================

INSERT INTO municipios (nombre, departamento_id)
SELECT
    datos.nombre,
    d.id
FROM (
    VALUES
        ('Medellín', 'Antioquia', 'Colombia'),
        ('Envigado', 'Antioquia', 'Colombia'),
        ('Bello', 'Antioquia', 'Colombia'),
        ('Chía', 'Cundinamarca', 'Colombia'),
        ('Cali', 'Valle del Cauca', 'Colombia'),
        ('Barranquilla', 'Atlántico', 'Colombia'),
        ('Bucaramanga', 'Santander', 'Colombia'),
        ('Quito', 'Pichincha', 'Ecuador'),
        ('Lima', 'Lima', 'Perú'),
        ('Santiago', 'Región Metropolitana de Santiago', 'Chile')
) AS datos (nombre, departamento, pais)
JOIN paises p
    ON p.nombre = datos.pais
JOIN departamentos d
    ON d.pais_id = p.id
   AND d.nombre = datos.departamento;

-- =====================================================
-- 05. ORGANIZACIONES: 10 registros
-- =====================================================

INSERT INTO organizaciones (
    nombre,
    telefono,
    correo,
    activa,
    tamano_empresa_id,
    pais_id,
    departamento_id,
    municipio_id,
    created_at,
    fecha_cambio_estado
)
SELECT
    datos.nombre,
    datos.telefono,
    datos.correo,
    datos.activa,
    t.id,
    p.id,
    d.id,
    m.id,
    datos.created_at::TIMESTAMPTZ,
    datos.fecha_cambio_estado::TIMESTAMPTZ
FROM (
    VALUES
        (
            'Andes Logística',
            NULL,
            'contacto@andes.example',
            TRUE,
            'Microempresa',
            'Colombia',
            'Antioquia',
            'Medellín',
            '2025-01-01 00:00:00-05',
            NULL
        ),
        (
            'BioSalud',
            '6015550102',
            'info@biosalud.example',
            TRUE,
            'Pequeña',
            'Colombia',
            'Cundinamarca',
            'Chía',
            '2025-01-15 10:00:00-05',
            NULL
        ),
        (
            'Carga Segura',
            '6045550103',
            NULL,
            TRUE,
            'Microempresa',
            'Colombia',
            'Antioquia',
            'Medellín',
            '2025-01-31 23:59:59-05',
            NULL
        ),
        (
            'Delta Industrial',
            NULL,
            'delta@industrial.example',
            FALSE,
            'Mediana',
            'Colombia',
            'Valle del Cauca',
            'Cali',
            '2025-02-10 08:00:00-05',
            '2025-05-04 09:00:00-05'
        ),
        (
            'Escuela Vial',
            '6045550105',
            'info@escuela.example',
            TRUE,
            'Pequeña',
            'Colombia',
            'Antioquia',
            'Envigado',
            '2025-02-20 08:00:00-05',
            NULL
        ),
        (
            'Fundación Horizonte',
            NULL,
            NULL,
            TRUE,
            'Mediana',
            NULL,
            NULL,
            NULL,
            '2025-03-01 08:00:00-05',
            NULL
        ),
        (
            'Gestión Integral',
            '6055550107',
            'info@gestion.example',
            TRUE,
            'Mediana',
            'Colombia',
            'Atlántico',
            'Barranquilla',
            '2025-03-15 08:00:00-05',
            NULL
        ),
        (
            'Hotel Tranquilo',
            '6045550108',
            'hotel@tranquilo.example',
            TRUE,
            'Pequeña',
            'Colombia',
            'Antioquia',
            NULL,
            '2025-04-01 08:00:00-05',
            NULL
        ),
        (
            'Innovar Servicios',
            '6015550109',
            'innovar@servicios.example',
            TRUE,
            'Pequeña',
            'Colombia',
            'Cundinamarca',
            'Chía',
            '2025-04-15 08:00:00-05',
            NULL
        ),
        (
            'Jardines Unidos',
            NULL,
            'info@jardines.example',
            TRUE,
            'Mediana',
            'Ecuador',
            'Pichincha',
            'Quito',
            '2025-05-01 08:00:00-05',
            NULL
        )
) AS datos (
    nombre,
    telefono,
    correo,
    activa,
    tamano,
    pais,
    departamento,
    municipio,
    created_at,
    fecha_cambio_estado
)
JOIN tamanos_empresa t
    ON t.nombre = datos.tamano
LEFT JOIN paises p
    ON p.nombre = datos.pais
LEFT JOIN departamentos d
    ON d.pais_id = p.id
   AND d.nombre = datos.departamento
LEFT JOIN municipios m
    ON m.departamento_id = d.id
   AND m.nombre = datos.municipio;

-- =====================================================
-- 06. CARGOS: 15 registros
-- =====================================================

INSERT INTO cargos (organizacion_id, nombre, descripcion)
SELECT
    o.id,
    datos.nombre,
    datos.descripcion
FROM (
    VALUES
        (
            'Andes Logística',
            'Coordinador SST',
            'Coordinador de seguridad y salud en el trabajo'
        ),
        (
            'Andes Logística',
            'Conductor',
            'Operación de vehículos'
        ),
        (
            'Andes Logística',
            'Auxiliar',
            'Apoyo administrativo'
        ),
        (
            'BioSalud',
            'Profesional SST',
            'Coordinador del sistema SST'
        ),
        (
            'BioSalud',
            'Auxiliar de salud',
            'Apoyo en actividades preventivas'
        ),
        (
            'Carga Segura',
            'Conductor',
            'Transporte de carga'
        ),
        (
            'Carga Segura',
            'Coordinador vial',
            'COORDINADOR de seguridad vial'
        ),
        (
            'Delta Industrial',
            'Operario',
            'Operación industrial'
        ),
        (
            'Escuela Vial',
            'Instructor',
            'Formación en seguridad vial'
        ),
        (
            'Fundación Horizonte',
            'Gestor',
            'Gestión de proyectos'
        ),
        (
            'Gestión Integral',
            'Analista',
            'Seguimiento de indicadores'
        ),
        (
            'Gestión Integral',
            'Coordinador',
            'Coordinador de sistemas de gestión'
        ),
        (
            'Hotel Tranquilo',
            'Recepcionista',
            'Atención a visitantes'
        ),
        (
            'Innovar Servicios',
            'Consultor',
            'Consultoría empresarial'
        ),
        (
            'Jardines Unidos',
            'Jardinero',
            'Mantenimiento de zonas verdes'
        )
) AS datos (organizacion, nombre, descripcion)
JOIN organizaciones o
    ON o.nombre = datos.organizacion;

-- =====================================================
-- 07. PERSONAS: 17 registros
-- =====================================================

INSERT INTO personas (
    organizacion_id,
    nombres,
    apellidos,
    correo,
    activa,
    cargo_id
)
SELECT
    o.id,
    datos.nombres,
    datos.apellidos,
    datos.correo,
    datos.activa,
    c.id
FROM (
    VALUES
        ('Andes Logística', 'Ana', 'Gómez',
         'ana@andes.example', TRUE, 'Coordinador SST'),

        ('Andes Logística', 'Luis', 'García',
         NULL, TRUE, 'Conductor'),

        ('Andes Logística', 'Marta', 'López',
         'marta@andes.example', FALSE, 'Conductor'),

        ('Andes Logística', 'Pedro', 'Gutiérrez',
         NULL, TRUE, NULL),

        ('BioSalud', 'Laura', 'Pérez',
         'laura@biosalud.example', TRUE, 'Profesional SST'),

        ('BioSalud', 'Camilo', 'Ruiz',
         NULL, FALSE, 'Auxiliar de salud'),

        ('Carga Segura', 'Sofía', 'García',
         'sofia@carga.example', TRUE, 'Conductor'),

        ('Carga Segura', 'Carlos', 'Muñoz',
         NULL, TRUE, 'Conductor'),

        ('Carga Segura', 'Elena', 'Díaz',
         'elena@carga.example', FALSE, 'Coordinador vial'),

        ('Delta Industrial', 'Diego', 'Rojas',
         NULL, FALSE, 'Operario'),

        ('Escuela Vial', 'Valentina', 'Castro',
         'vale@escuela.example', TRUE, 'Instructor'),

        ('Fundación Horizonte', 'Andrés', 'Torres',
         NULL, TRUE, 'Gestor'),

        ('Fundación Horizonte', 'Paula', 'Gil',
         'paula@horizonte.example', TRUE, NULL),

        ('Gestión Integral', 'Daniel', 'Ramírez',
         'daniel@gestion.example', TRUE, 'Analista'),

        ('Gestión Integral', 'Isabel', 'Reyes',
         NULL, TRUE, 'Analista'),

        ('Gestión Integral', 'Jorge', 'Sánchez',
         'jorge@gestion.example', FALSE, 'Coordinador'),

        ('Jardines Unidos', 'Lucía', 'Vargas',
         NULL, TRUE, 'Jardinero')
) AS datos (
    organizacion,
    nombres,
    apellidos,
    correo,
    activa,
    cargo
)
JOIN organizaciones o
    ON o.nombre = datos.organizacion
LEFT JOIN cargos c
    ON c.organizacion_id = o.id
   AND c.nombre = datos.cargo;

-- =====================================================
-- 08. SISTEMAS: 3 registros
-- =====================================================

INSERT INTO sistemas (codigo, nombre)
VALUES
    ('SST', 'Seguridad y Salud en el Trabajo - SST'),
    ('PESV', 'Plan Estratégico de Seguridad Vial - PESV'),
    ('SGA', 'Sistema de Gestión Ambiental - SGA');

-- =====================================================
-- 09. MÓDULOS: 6 registros
-- =====================================================

INSERT INTO modulos (sistema_id, nombre, orden_presentacion)
SELECT
    s.id,
    datos.nombre,
    datos.orden
FROM (
    VALUES
        ('SST', 'Planeación SST', 1),
        ('SST', 'Capacitación SST', 2),
        ('SST', 'Inspecciones SST', 3),
        ('PESV', 'Gestión de conductores', 1),
        ('PESV', 'Gestión de vehículos', 2),
        ('PESV', 'Seguimiento vial', 3)
) AS datos (sistema, nombre, orden)
JOIN sistemas s
    ON s.codigo = datos.sistema;

-- =====================================================
-- 10. ORGANIZACIONES Y SISTEMAS: 12 registros
-- =====================================================

INSERT INTO organizaciones_sistemas (
    organizacion_id,
    sistema_id,
    habilitado
)
SELECT
    o.id,
    s.id,
    datos.habilitado
FROM (
    VALUES
        ('Andes Logística', 'SST', TRUE),
        ('Andes Logística', 'PESV', TRUE),
        ('BioSalud', 'SST', TRUE),
        ('Carga Segura', 'SST', TRUE),
        ('Carga Segura', 'PESV', TRUE),
        ('Delta Industrial', 'SST', FALSE),
        ('Escuela Vial', 'PESV', TRUE),
        ('Gestión Integral', 'SST', TRUE),
        ('Gestión Integral', 'PESV', TRUE),
        ('Hotel Tranquilo', 'SST', TRUE),
        ('Innovar Servicios', 'SST', TRUE),
        ('Jardines Unidos', 'SST', TRUE)
) AS datos (organizacion, sistema, habilitado)
JOIN organizaciones o
    ON o.nombre = datos.organizacion
JOIN sistemas s
    ON s.codigo = datos.sistema;

-- =====================================================
-- 11. ORGANIZACIONES Y MÓDULOS: 17 registros
-- =====================================================

INSERT INTO organizaciones_modulos (
    organizacion_id,
    modulo_id,
    sistema_id,
    habilitado
)
SELECT
    o.id,
    m.id,
    s.id,
    datos.habilitado
FROM (
    VALUES
        ('Andes Logística', 'SST', 'Planeación SST', TRUE),
        ('Andes Logística', 'SST', 'Capacitación SST', TRUE),
        ('Andes Logística', 'PESV', 'Gestión de conductores', TRUE),
        ('Andes Logística', 'PESV', 'Gestión de vehículos', TRUE),

        ('BioSalud', 'SST', 'Planeación SST', TRUE),
        ('BioSalud', 'SST', 'Inspecciones SST', TRUE),

        ('Carga Segura', 'SST', 'Planeación SST', TRUE),
        ('Carga Segura', 'PESV', 'Gestión de conductores', TRUE),

        ('Escuela Vial', 'PESV', 'Gestión de conductores', TRUE),
        ('Escuela Vial', 'PESV', 'Gestión de vehículos', FALSE),

        ('Gestión Integral', 'SST', 'Planeación SST', TRUE),
        ('Gestión Integral', 'SST', 'Capacitación SST', TRUE),
        ('Gestión Integral', 'SST', 'Inspecciones SST', TRUE),
        ('Gestión Integral', 'PESV', 'Gestión de conductores', TRUE),
        ('Gestión Integral', 'PESV', 'Gestión de vehículos', TRUE),

        ('Innovar Servicios', 'SST', 'Capacitación SST', TRUE),

        ('Jardines Unidos', 'SST', 'Planeación SST', TRUE)
) AS datos (organizacion, sistema, modulo, habilitado)
JOIN organizaciones o
    ON o.nombre = datos.organizacion
JOIN sistemas s
    ON s.codigo = datos.sistema
JOIN modulos m
    ON m.sistema_id = s.id
   AND m.nombre = datos.modulo;

-- =====================================================
-- 12. ETAPAS PHVA: 4 registros
-- =====================================================

INSERT INTO etapas_phva (codigo, nombre, orden)
VALUES
    ('P', 'Planear', 1),
    ('H', 'Hacer', 2),
    ('V', 'Verificar', 3),
    ('A', 'Actuar', 4);

-- =====================================================
-- 13. PLANTILLAS: 8 registros
-- =====================================================

INSERT INTO plantillas (sistema_id, nombre, descripcion)
SELECT
    s.id,
    datos.nombre,
    datos.descripcion
FROM (
    VALUES
        (
            'SST',
            'Política SST',
            'Documento base para definir la política de SST'
        ),
        (
            'SST',
            'Plan de capacitación',
            'Programación de actividades de formación'
        ),
        (
            'SST',
            'Evaluación de estándares SST',
            'Instrumento para verificar los estándares de SST'
        ),
        (
            'PESV',
            'Plan de seguridad vial',
            'Documento base para la planeación del PESV'
        ),
        (
            'PESV',
            'Inspección de vehículos',
            'Modelo para registrar inspecciones de vehículos'
        ),
        (
            'PESV',
            'Evaluación PESV',
            'Instrumento para evaluar la gestión de seguridad vial'
        ),
        (
            'SST',
            'Acta de mejora SST',
            'Registro de acciones de mejora del sistema SST'
        ),
        (
            'PESV',
            'Acciones de mejora vial',
            'Registro de acciones de mejora de seguridad vial'
        )
) AS datos (sistema, nombre, descripcion)
JOIN sistemas s
    ON s.codigo = datos.sistema;

-- =====================================================
-- 14. ORGANIZACIONES Y PLANTILLAS: 18 registros
-- =====================================================

INSERT INTO organizaciones_plantillas (
    organizacion_id,
    plantilla_id,
    sistema_id,
    etapa_phva_id,
    estado,
    updated_at
)
SELECT
    o.id,
    p.id,
    s.id,
    e.id,
    datos.estado,
    datos.updated_at::TIMESTAMPTZ
FROM (
    VALUES
        (
            'Andes Logística', 'SST', 'Política SST',
            'P', 'activa', '2025-05-10 08:00:00-05'
        ),
        (
            'Andes Logística', 'SST', 'Plan de capacitación',
            'H', 'activa', '2025-05-11 08:00:00-05'
        ),
        (
            'Andes Logística', 'SST', 'Evaluación de estándares SST',
            'V', 'activa', '2025-05-12 08:00:00-05'
        ),
        (
            'Andes Logística', 'PESV', 'Plan de seguridad vial',
            'P', 'activa', NULL
        ),
        (
            'BioSalud', 'SST', 'Política SST',
            'P', 'activa', '2025-05-12 08:00:00-05'
        ),
        (
            'BioSalud', 'SST', 'Plan de capacitación',
            'H', 'activa', '2025-05-13 08:00:00-05'
        ),
        (
            'BioSalud', 'SST', 'Evaluación de estándares SST',
            'V', 'activa', '2025-05-14 08:00:00-05'
        ),
        (
            'BioSalud', 'SST', 'Acta de mejora SST',
            'A', 'activa', '2025-05-15 08:00:00-05'
        ),
        (
            'Carga Segura', 'SST', 'Política SST',
            'P', 'activa', '2025-05-20 08:00:00-05'
        ),
        (
            'Carga Segura', 'PESV', 'Plan de seguridad vial',
            'H', 'activa', '2025-05-20 08:00:00-05'
        ),
        (
            'Escuela Vial', 'PESV', 'Plan de seguridad vial',
            'P', 'activa', '2025-05-10 08:00:00-05'
        ),
        (
            'Escuela Vial', 'PESV', 'Inspección de vehículos',
            'H', 'activa', '2025-05-11 08:00:00-05'
        ),
        (
            'Gestión Integral', 'SST', 'Política SST',
            'P', 'activa', '2025-05-15 08:00:00-05'
        ),
        (
            'Gestión Integral', 'SST', 'Plan de capacitación',
            'H', 'activa', '2025-05-16 08:00:00-05'
        ),
        (
            'Gestión Integral', 'PESV', 'Evaluación PESV',
            'V', 'activa', '2025-05-17 08:00:00-05'
        ),
        (
            'Gestión Integral', 'SST', 'Acta de mejora SST',
            'A', 'inactiva', '2025-05-18 08:00:00-05'
        ),
        (
            'Innovar Servicios', 'SST', 'Plan de capacitación',
            'H', 'activa', NULL
        ),
        (
            'Jardines Unidos', 'SST', 'Política SST',
            'P', 'activa', '2025-05-10 08:00:00-05'
        )
) AS datos (
    organizacion,
    sistema,
    plantilla,
    etapa,
    estado,
    updated_at
)
JOIN organizaciones o
    ON o.nombre = datos.organizacion
JOIN sistemas s
    ON s.codigo = datos.sistema
JOIN plantillas p
    ON p.sistema_id = s.id
   AND p.nombre = datos.plantilla
JOIN etapas_phva e
    ON e.codigo = datos.etapa;

-- =====================================================
-- 15. DOCUMENTOS: 21 registros
-- =====================================================

INSERT INTO documentos (
    organizacion_id,
    organizacion_plantilla_id,
    titulo,
    estado,
    created_at,
    fecha_finalizacion
)
SELECT
    o.id,
    op.id,
    datos.titulo,
    datos.estado,
    datos.created_at::TIMESTAMPTZ,
    datos.fecha_finalizacion::TIMESTAMPTZ
FROM (
    VALUES
        (
            'Andes Logística', 'SST', 'Política SST',
            'Política SST 2025 - Andes', 'finalizado',
            '2025-02-01 08:00:00-05', '2025-04-01 10:00:00-05'
        ),
        (
            'Andes Logística', 'SST', 'Plan de capacitación',
            'Capacitación Andes', 'borrador',
            '2025-02-01 08:00:00-05', NULL
        ),
        (
            'Andes Logística', 'SST', 'Evaluación de estándares SST',
            'Evaluación Andes', 'no_iniciado',
            '2025-02-01 08:00:00-05', NULL
        ),
        (
            'Andes Logística', 'PESV', 'Plan de seguridad vial',
            'Plan vial Andes', 'borrador',
            '2025-02-01 08:00:00-05', NULL
        ),
        (
            'BioSalud', 'SST', 'Política SST',
            'Política BioSalud versión 1', 'finalizado',
            '2025-02-01 08:00:00-05', '2025-04-01 09:00:00-05'
        ),
        (
            'BioSalud', 'SST', 'Política SST',
            'Política BioSalud versión 2', 'finalizado',
            '2025-02-01 08:00:00-05', '2025-04-01 14:00:00-05'
        ),
        (
            'BioSalud', 'SST', 'Plan de capacitación',
            'Capacitación BioSalud', 'finalizado',
            '2025-02-01 08:00:00-05', '2025-04-02 09:00:00-05'
        ),
        (
            'BioSalud', 'SST', 'Evaluación de estándares SST',
            'Evaluación BioSalud', 'finalizado',
            '2025-02-01 08:00:00-05', '2025-04-03 09:00:00-05'
        ),
        (
            'BioSalud', 'SST', 'Acta de mejora SST',
            'Mejora BioSalud', 'borrador',
            '2025-02-01 08:00:00-05', NULL
        ),
        (
            'Carga Segura', 'SST', 'Política SST',
            'Política Carga Segura', 'finalizado',
            '2025-02-02 08:00:00-05', '2025-04-01 11:00:00-05'
        ),
        (
            'Carga Segura', 'SST', 'Política SST',
            'Actualización Carga Segura', 'borrador',
            '2025-02-02 08:00:00-05', NULL
        ),
        (
            'Carga Segura', 'PESV', 'Plan de seguridad vial',
            'Plan vial Carga Segura', 'finalizado',
            '2025-02-02 08:00:00-05', '2025-04-02 11:00:00-05'
        ),
        (
            'Carga Segura', 'PESV', 'Plan de seguridad vial',
            'Plan vial siguiente período', 'no_iniciado',
            '2025-02-02 08:00:00-05', NULL
        ),
        (
            'Escuela Vial', 'PESV', 'Plan de seguridad vial',
            'Plan Escuela Vial', 'finalizado',
            '2025-03-01 08:00:00-05', '2025-04-10 09:00:00-05'
        ),
        (
            'Escuela Vial', 'PESV', 'Inspección de vehículos',
            'Inspección Escuela Vial', 'finalizado',
            '2025-03-01 08:00:00-05', '2025-04-11 09:00:00-05'
        ),
        (
            'Gestión Integral', 'SST', 'Política SST',
            'Política Gestión Integral', 'finalizado',
            '2025-03-17 08:00:00-05', '2025-04-01 08:00:00-05'
        ),
        (
            'Gestión Integral', 'SST', 'Plan de capacitación',
            'Capacitación Gestión Integral', 'finalizado',
            '2025-03-17 08:00:00-05', '2025-04-02 08:00:00-05'
        ),
        (
            'Gestión Integral', 'PESV', 'Evaluación PESV',
            'Evaluación vial Gestión Integral', 'finalizado',
            '2025-03-17 08:00:00-05', '2025-04-03 08:00:00-05'
        ),
        (
            'Gestión Integral', 'PESV', 'Evaluación PESV',
            'Nueva evaluación vial Gestión Integral', 'borrador',
            '2025-03-17 08:00:00-05', NULL
        ),
        (
            'Gestión Integral', 'SST', 'Acta de mejora SST',
            'Mejora histórica Gestión Integral', 'no_iniciado',
            '2025-03-17 08:00:00-05', NULL
        ),
        (
            'Jardines Unidos', 'SST', 'Política SST',
            'Política Jardines Unidos', 'no_iniciado',
            '2025-05-03 08:00:00-05', NULL
        )
) AS datos (
    organizacion,
    sistema,
    plantilla,
    titulo,
    estado,
    created_at,
    fecha_finalizacion
)
JOIN organizaciones o
    ON o.nombre = datos.organizacion
JOIN sistemas s
    ON s.codigo = datos.sistema
JOIN plantillas p
    ON p.sistema_id = s.id
   AND p.nombre = datos.plantilla
JOIN organizaciones_plantillas op
    ON op.organizacion_id = o.id
   AND op.plantilla_id = p.id
   AND op.sistema_id = s.id;

-- =====================================================
-- 16. FORMATOS: 7 registros
-- =====================================================

INSERT INTO formatos (modulo_id, nombre, descripcion)
SELECT
    m.id,
    datos.nombre,
    datos.descripcion
FROM (
    VALUES
        (
            'SST', 'Planeación SST',
            'Matriz de riesgos',
            'Identificación de peligros y valoración de riesgos'
        ),
        (
            'SST', 'Planeación SST',
            'Plan anual SST',
            'Cronograma de actividades del sistema SST'
        ),
        (
            'SST', 'Planeación SST',
            'Política firmada',
            'Constancia de aprobación de la política SST'
        ),
        (
            'SST', 'Capacitación SST',
            'Registro de asistencia',
            'Registro de participantes en las capacitaciones'
        ),
        (
            'PESV', 'Gestión de conductores',
            'Hoja de vida del conductor',
            'Información del conductor'
        ),
        (
            'PESV', 'Gestión de conductores',
            'Evaluación del conductor',
            'Seguimiento de las competencias del conductor'
        ),
        (
            'PESV', 'Gestión de vehículos',
            'Inspección preoperacional',
            'Lista de verificación del vehículo antes de su operación'
        )
) AS datos (sistema, modulo, nombre, descripcion)
JOIN sistemas s
    ON s.codigo = datos.sistema
JOIN modulos m
    ON m.sistema_id = s.id
   AND m.nombre = datos.modulo;

-- =====================================================
-- 17. EVALUACIONES: 2 registros
-- =====================================================

INSERT INTO evaluaciones (
    plantilla_id,
    objetivo,
    puntaje_maximo
)
SELECT
    p.id,
    datos.objetivo,
    datos.puntaje_maximo
FROM (
    VALUES
        (
            'SST',
            'Evaluación de estándares SST',
            'Valorar el cumplimiento de los estándares de SST',
            100.00
        ),
        (
            'PESV',
            'Evaluación PESV',
            'Valorar la gestión de la seguridad vial',
            100.00
        )
) AS datos (
    sistema,
    plantilla,
    objetivo,
    puntaje_maximo
)
JOIN sistemas s
    ON s.codigo = datos.sistema
JOIN plantillas p
    ON p.sistema_id = s.id
   AND p.nombre = datos.plantilla;

-- =====================================================
-- 18. RECURSOS DE EDICIÓN: 4 registros
-- =====================================================

-- Tres recursos correspondientes a asignaciones de plantillas.

INSERT INTO recursos_edicion (
    organizacion_id,
    organizacion_plantilla_id
)
SELECT
    o.id,
    op.id
FROM (
    VALUES
        ('Andes Logística', 'SST', 'Política SST'),
        ('BioSalud', 'SST', 'Política SST'),
        ('Innovar Servicios', 'SST', 'Plan de capacitación')
) AS datos (organizacion, sistema, plantilla)
JOIN organizaciones o
    ON o.nombre = datos.organizacion
JOIN sistemas s
    ON s.codigo = datos.sistema
JOIN plantillas p
    ON p.sistema_id = s.id
   AND p.nombre = datos.plantilla
JOIN organizaciones_plantillas op
    ON op.organizacion_id = o.id
   AND op.plantilla_id = p.id
   AND op.sistema_id = s.id;

-- Un recurso correspondiente a un documento.

INSERT INTO recursos_edicion (
    organizacion_id,
    documento_id
)
SELECT
    d.organizacion_id,
    d.id
FROM documentos d
JOIN organizaciones o
    ON d.organizacion_id = o.id
WHERE o.nombre = 'Andes Logística'
  AND d.titulo = 'Capacitación Andes';

-- =====================================================
-- 19. BLOQUEOS DE EDICIÓN: 3 registros
-- =====================================================

-- Bloqueo vigente de Ana y bloqueo liberado de Laura.

INSERT INTO bloqueos_edicion (
    organizacion_id,
    recurso_id,
    persona_id,
    activo,
    created_at,
    vence_en,
    liberado_en
)
SELECT
    o.id,
    r.id,
    per.id,
    datos.activo,
    datos.created_at,
    datos.vence_en,
    datos.liberado_en
FROM (
    VALUES
        (
            'Andes Logística', 'SST', 'Política SST',
            'Ana', 'Gómez', TRUE,
            CURRENT_TIMESTAMP - INTERVAL '10 minutes',
            CURRENT_TIMESTAMP + INTERVAL '1 hour',
            NULL
        ),
        (
            'BioSalud', 'SST', 'Política SST',
            'Laura', 'Pérez', FALSE,
            CURRENT_TIMESTAMP - INTERVAL '3 hours',
            CURRENT_TIMESTAMP - INTERVAL '1 hour',
            CURRENT_TIMESTAMP - INTERVAL '2 hours'
        )
) AS datos (
    organizacion,
    sistema,
    plantilla,
    nombres,
    apellidos,
    activo,
    created_at,
    vence_en,
    liberado_en
)
JOIN organizaciones o
    ON o.nombre = datos.organizacion
JOIN sistemas s
    ON s.codigo = datos.sistema
JOIN plantillas p
    ON p.sistema_id = s.id
   AND p.nombre = datos.plantilla
JOIN organizaciones_plantillas op
    ON op.organizacion_id = o.id
   AND op.plantilla_id = p.id
JOIN recursos_edicion r
    ON r.organizacion_id = o.id
   AND r.organizacion_plantilla_id = op.id
JOIN personas per
    ON per.organizacion_id = o.id
   AND per.nombres = datos.nombres
   AND per.apellidos = datos.apellidos;

-- Bloqueo vencido de Luis, todavía marcado como activo.

INSERT INTO bloqueos_edicion (
    organizacion_id,
    recurso_id,
    persona_id,
    activo,
    created_at,
    vence_en,
    liberado_en
)
SELECT
    o.id,
    r.id,
    per.id,
    TRUE,
    CURRENT_TIMESTAMP - INTERVAL '2 hours',
    CURRENT_TIMESTAMP - INTERVAL '1 hour',
    NULL
FROM organizaciones o
JOIN documentos d
    ON d.organizacion_id = o.id
   AND d.titulo = 'Capacitación Andes'
JOIN recursos_edicion r
    ON r.organizacion_id = o.id
   AND r.documento_id = d.id
JOIN personas per
    ON per.organizacion_id = o.id
   AND per.nombres = 'Luis'
   AND per.apellidos = 'García'
WHERE o.nombre = 'Andes Logística';

-- =====================================================
-- 20. AUDITORÍA: 1 registro de prueba manual
-- =====================================================

-- Evento simulado.
-- La fecha corresponde al momento de esta carga,
-- no a la fecha histórica de creación de la asignación.

INSERT INTO auditoria (
    organizacion_id,
    entidad,
    registro_id,
    accion,
    datos_anteriores,
    datos_nuevos
)
SELECT
    om.organizacion_id,
    'organizaciones_modulos',
    om.id,
    'INSERT',
    NULL,
    jsonb_build_object(
        'origen', 'prueba_manual',
        'registro', to_jsonb(om)
    )
FROM organizaciones_modulos om
JOIN organizaciones o
    ON om.organizacion_id = o.id
JOIN modulos m
    ON om.modulo_id = m.id
JOIN sistemas s
    ON om.sistema_id = s.id
WHERE o.nombre = 'Andes Logística'
  AND s.codigo = 'SST'
  AND m.nombre = 'Planeación SST';

COMMIT;
```

 

- ### CONSULTAS BASICAS 

  1. Consulte los identificadores y nombres de las organizaciones, ordenados por nombre de forma descendente.

  ```postgresql
  
SELECT id, nombre
FROM organizaciones
ORDER BY nombre DESC;

  
  ```

  2. Liste las organizaciones que no tengan registrado un teléfono de contacto.

  ```postgresql
  SELECT id, nombre
  FROM organizaciones
  WHERE telefono IS NULL;
  ```

  3. Muestre los nombres, apellidos y correos de las personas cuyo correo no esté registrado.

  ```postgresql
SELECT nombres, apellidos, correo
FROM personas
WHERE correo IS NULL
ORDER BY apellidos, nombres;

  
  ```

  4. Consulte las personas inactivas y ordénelas alfabéticamente por apellido y nombre.

  ```postgresql
  SELECT id, apellidos, nombres
  FROM personas
  WHERE activa IS FALSE
  ORDER BY apellidos, nombres ASC;
  ```

5. Busque organizaciones cuyo nombre comience por un texto suministrado, sin distinguir mayúsculas de minúsculas.

```postgresql
  PREPARE buscar_organizaciones(text) AS
  SELECT id, nombre FROM organizaciones
  WHERE nombre ILIKE ($1 || '%') ORDER BY nombre;
  EXECUTE buscar_organizaciones('A');
  DEALLOCATE buscar_organizaciones;


```

6. Consulte los países cuyo nombre pertenezca a una lista de tres valores proporcionados.

```postgresql
SELECT id, nombre
FROM paises
WHERE nombre IN ('Colombia', 'Ecuador', 'Perú');
```

7. Liste los departamentos de un país indicado, ordenados por nombre en forma descendente.

```postgresql
  PREPARE departamentos_por_pais(text) AS
  SELECT d.nombre FROM departamentos AS d
JOIN paises AS p ON p.id = d.pais_id
  WHERE p.nombre = $1 ORDER BY d.nombre DESC;
  EXECUTE departamentos_por_pais('Colombia');
  DEALLOCATE departamentos_por_pais;


```

8. Consulte los municipios de un departamento indicado cuyos nombres contengan una secuencia de caracteres suministrada.

```postgresql
SELECT id, nombre, departamento_id 
FROM municipios
WHERE departamento_id = 1
AND nombre ILIKE '%ell%';
```

9. Obtenga los cargos cuya descripción contenga la palabra «coordinador», sin distinguir mayúsculas de minúsculas.

```postgresql
SELECT id, organizacion_id, nombre, descripcion FROM cargos
WHERE descripcion ILIKE '%coordinador%'
ORDER BY organizacion_id, nombre;


```

10. Liste las personas de una organización indicada cuyos apellidos comiencen por una letra suministrada.

```postgresql
SELECT id, apellidos, organizacion_id 
FROM personas
WHERE organizacion_id = 1
AND apellidos ILIKE 'G%';
```

11. Consulte las organizaciones inactivas y muestre sus datos de contacto disponibles.

```postgresql
SELECT id, nombre, telefono, correo FROM organizaciones
WHERE activa = FALSE ORDER BY nombre;


```

12. Obtenga las organizaciones creadas durante un intervalo de fechas indicado, incluidos sus límites.

```postgresql
SELECT id, nombre, created_at 
FROM organizaciones
WHERE created_at::DATE BETWEEN DATE '2025-01-01' AND DATE '2025-01-31';
```

13. Muestre los nombres de los tamaños de empresa sin repetir valores y en orden alfabético.

```postgresql
SELECT DISTINCT nombre FROM tamanos_empresa ORDER BY nombre;


```

14. Consulte los tipos de sistemas cuyo nombre contenga «SST» o «PESV».

```postgresql
SELECT id, nombre
FROM sistemas
WHERE nombre ILIKE '%SST%' OR nombre ILIKE'%PESV';
```

15. Muestre los primeros cinco módulos según su orden de presentación y use el identificador como criterio de desempate.

```postgresql
SELECT id, nombre, orden_presentacion FROM modulos
ORDER BY orden_presentacion, id LIMIT 5;


```



- ### CONSULTAS INTERMEDIAS

  1. Muestre las organizaciones y los nombres de sus personas activas, incluyendo las organizaciones sin personas activas.

     ```postgresql
     
SELECT o.id, o.nombre AS organizacion,
       p.nombres, p.apellidos
FROM organizaciones AS o
LEFT JOIN personas AS p
  ON p.organizacion_id = o.id AND p.activa = TRUE
ORDER BY o.nombre, p.apellidos, p.nombres;

     
     ```

  2. Liste las personas de una organización indicada junto con su cargo; incluya a quienes no tengan cargo asignado.

     ```postgresql
     SELECT personas.id, personas.nombres, personas.apellidos, cargos.nombre AS cargo 
     FROM personas
     JOIN organizaciones ON personas.organizacion_id = organizaciones.id
     LEFT JOIN cargos ON personas.cargo_id = cargos.id AND personas.organizacion_id = cargos.organizacion_id
     WHERE organizaciones.nombre ILIKE '%Andes Logística%';
     ```

  3. Cuente las organizaciones por tamaño de empresa, incluyendo tamaños sin organizaciones.

     ```postgresql
SELECT t.id, t.nombre AS tamano, COUNT(o.id)::integer AS organizaciones
FROM tamanos_empresa AS t LEFT JOIN organizaciones AS o ON o.tamano_empresa_id = t.id
GROUP BY t.id, t.nombre ORDER BY t.nombre;

     
     ```

  4. Muestre las organizaciones y su ubicación completa; incluya aquellas con datos geográficos incompletos.

     ```postgresql
     SELECT organizaciones.id,
         organizaciones.nombre AS organizacion,
         paises.nombre AS pais,
         departamentos.nombre AS departamento,
         municipios.nombre AS municipio
     FROM organizaciones
     LEFT JOIN paises
         ON organizaciones.pais_id = paises.id
     LEFT JOIN departamentos
         ON organizaciones.departamento_id = departamentos.id
     LEFT JOIN municipios
         ON organizaciones.municipio_id = municipios.id;
     ```

  5. Cuente por organización las personas activas e inactivas en columnas separadas.

     ```postgresql
SELECT o.id, o.nombre,
       COUNT(p.id) FILTER (WHERE p.activa)::integer AS activas,
       COUNT(p.id) FILTER (WHERE NOT p.activa)::integer AS inactivas
FROM organizaciones AS o LEFT JOIN personas AS p ON p.organizacion_id = o.id
GROUP BY o.id, o.nombre ORDER BY o.nombre;

     
     ```

  6. Identifique las organizaciones con una cantidad de personas dentro de un intervalo suministrado, incluidos sus extremos.

     ```postgresql
     SELECT organizaciones.id, organizaciones.nombre, COUNT(personas.id) AS cantidad_personas
     FROM organizaciones
     LEFT JOIN personas 
     		ON personas.organizacion_id = organizaciones.id 
     GROUP BY organizaciones.id, organizaciones.nombre
     HAVING COUNT(personas.id) >3;
     ```

  7. Muestre para cada organización los módulos que tiene habilitados y el sistema al que pertenece cada módulo.

     ```postgresql
SELECT o.nombre AS organizacion, s.nombre AS sistema, m.nombre AS modulo
FROM organizaciones AS o
JOIN organizaciones_modulos AS om ON om.organizacion_id = o.id AND om.habilitado
JOIN sistemas AS s ON s.id = om.sistema_id
JOIN modulos AS m ON m.id = om.modulo_id
ORDER BY o.nombre, s.nombre, m.orden_presentacion;

     
     ```

  8. Liste las organizaciones que tienen exactamente un número indicado de módulos habilitados, incluyendo las que tengan cero cuando corresponda.

     ```postgresql
     SELECT organizaciones.id, organizaciones.nombre, COUNT(organizaciones_modulos.id) AS cantidad_modulos
     FROM organizaciones
     LEFT JOIN organizaciones_modulos
     ON organizaciones_modulos.organizacion_id = organizaciones.id AND organizaciones_modulos.habilitado = TRUE 
     GROUP BY organizaciones.id , organizaciones.nombre 
     HAVING COUNT (organizaciones_modulos.id)= 2;
     ```

  9. Cuente cuántas organizaciones tienen habilitado cada tipo de sistema, incluyendo los tipos sin asignaciones.

     ```postgresql
SELECT s.id, s.nombre,
       COUNT(DISTINCT os.organizacion_id) FILTER (WHERE os.habilitado)::integer AS organizaciones_habilitadas
FROM sistemas AS s LEFT JOIN organizaciones_sistemas AS os ON os.sistema_id = s.id
GROUP BY s.id, s.nombre ORDER BY s.nombre;

     
     ```

  10. Liste los sistemas junto con sus módulos y muestre también los sistemas sin módulos asociados.

      ```postgresql
      SELECT sistemas.id, sistemas.nombre, modulos.nombre, modulos.orden_presentacion
      FROM sistemas
      LEFT JOIN modulos ON modulos.sistema_id = sistemas.id;
      ```

  11. Consulte los módulos que no tengan formatos registrados.

      ```postgresql
SELECT m.id, m.nombre AS modulo, s.nombre AS sistema
FROM modulos AS m JOIN sistemas AS s ON s.id = m.sistema_id
LEFT JOIN formatos AS f ON f.modulo_id = m.id
WHERE f.id IS NULL ORDER BY s.nombre, m.orden_presentacion;

      
      ```

  12. Identifique los módulos con más de una cantidad indicada de formatos asociados.

      ```postgresql
      SELECT modulos.id, modulos.nombre, COUNT (formatos.nombre)
      FROM modulos
      LEFT JOIN formatos ON formatos.modulo_id = modulos.id 
      GROUP BY modulos.id, modulos.nombre
      HAVING COUNT(formatos.nombre) > 2;
      ```

  13. Muestre las plantillas de una organización indicada junto con su etapa PHVA y sistema asociado.

      ```postgresql
SELECT o.nombre AS organizacion, p.nombre AS plantilla,
       e.nombre AS etapa_phva, s.nombre AS sistema
FROM organizaciones_plantillas AS op
JOIN organizaciones AS o ON o.id = op.organizacion_id
JOIN plantillas AS p ON p.id = op.plantilla_id
JOIN etapas_phva AS e ON e.id = op.etapa_phva_id
JOIN sistemas AS s ON s.id = op.sistema_id
WHERE o.nombre = 'Andes Logística'
ORDER BY s.nombre, e.orden, p.nombre;

      
      ```

  14. Cuente las plantillas asignadas por organización y sistema, evitando contar duplicados causados por otras relaciones.

      ```postgresql
      SELECT COUNT(DISTINCT organizaciones_plantillas.id), organizaciones.nombre, sistemas.nombre
      FROM organizaciones_plantillas
      LEFT JOIN sistemas ON organizaciones_plantillas.sistema_id = sistemas.id 
      LEFT JOIN organizaciones ON organizaciones_plantillas.organizacion_id = organizaciones.id
      GROUP BY organizaciones.nombre, sistemas.nombre;
      ```

  15. Liste las organizaciones que no tengan plantillas asignadas.

      ```postgresql
SELECT o.id, o.nombre FROM organizaciones AS o
WHERE NOT EXISTS (SELECT 1 FROM organizaciones_plantillas AS op WHERE op.organizacion_id = o.id)
ORDER BY o.nombre;

      
      ```

  16. Cuente por municipio las organizaciones activas e incluya los municipios sin organizaciones activas.

      ```postgresql
      SELECT COUNT (organizaciones.nombre), municipios.nombre
      FROM municipios
      LEFT JOIN organizaciones ON organizaciones.municipio_id = municipios.id AND organizaciones.activa = TRUE
      GROUP BY municipios.nombre; 
      ```

  17. Identifique los cargos que no estén asignados a ninguna persona dentro de su organización.

      ```postgresql
SELECT o.nombre AS organizacion, c.id AS cargo_id, c.nombre AS cargo
FROM cargos AS c JOIN organizaciones AS o ON o.id = c.organizacion_id
WHERE NOT EXISTS (SELECT 1 FROM personas AS p
                  WHERE p.organizacion_id = c.organizacion_id AND p.cargo_id = c.id)
ORDER BY o.nombre, c.nombre;

      
      ```

  18. Muestre cada etapa PHVA y la cantidad de organizaciones distintas que tienen al menos una plantilla en ella.

      ```postgresql
      SELECT COUNT (DISTINCT organizaciones_plantillas.organizacion_id), etapas_phva.nombre
      FROM etapas_phva
      LEFT JOIN organizaciones_plantillas ON organizaciones_plantillas.etapa_phva_id = etapas_phva.id
      GROUP BY etapas_phva.nombre;
      ```

  19. Liste las organizaciones que tengan habilitados dos tipos de sistema indicados.

      ```postgresql
SELECT o.id, o.nombre FROM organizaciones AS o
JOIN organizaciones_sistemas AS os ON os.organizacion_id = o.id
JOIN sistemas AS s ON s.id = os.sistema_id
WHERE os.habilitado AND s.codigo IN ('SST', 'PESV')
GROUP BY o.id, o.nombre HAVING COUNT(DISTINCT s.codigo) = 2
ORDER BY o.nombre;

      
      ```

  20. Para cada organización y cargo, calcule la cantidad de personas activas; incluya cargos sin personas activas.

      ```postgresql
      SELECT COUNT (personas.id), organizaciones.nombre, cargos.nombre
      FROM cargos 
      LEFT JOIN personas ON personas.cargo_id = cargos.id 
      LEFT JOIN organizaciones ON cargos.organizacion_id = organizaciones.id 
      GROUP BY organizaciones.nombre, cargos.nombre;
      ```

- ### CONSULTAS AVANZADAS

  1. Identifique las organizaciones con la menor cantidad de personas, incluidas las que no tienen personas; muestre todos los empates.

  ```postgresql
  
WITH personas_por_org AS (
    SELECT o.id, o.nombre, COUNT(p.id)::integer AS cantidad_personas
    FROM organizaciones AS o
    LEFT JOIN personas AS p ON p.organizacion_id = o.id
    GROUP BY o.id, o.nombre
)
SELECT id, nombre, cantidad_personas
FROM personas_por_org
WHERE cantidad_personas = (SELECT MIN(cantidad_personas) FROM personas_por_org)
ORDER BY nombre;

  
  ```

  2. Consulte las organizaciones cuya cantidad de módulos habilitados sea superior al promedio de módulos habilitados por organización.

  ```postgresql
  SELECT organizaciones.id,
         organizaciones.nombre,
         COUNT(organizaciones_modulos.id) AS cantidad_modulos
  FROM organizaciones
  LEFT JOIN organizaciones_modulos
  ON organizaciones_modulos.organizacion_id = organizaciones.id
  AND organizaciones_modulos.habilitado = TRUE
  GROUP BY organizaciones.id, organizaciones.nombre
  HAVING COUNT(organizaciones_modulos.id) > ( 
        SELECT AVG(conteo.cantidad_modulos)
      FROM (
          SELECT organizaciones.id,
          COUNT(organizaciones_modulos.id) AS cantidad_modulos
          FROM organizaciones
          LEFT JOIN organizaciones_modulos
          ON organizaciones_modulos.organizacion_id = organizaciones.id
          AND organizaciones_modulos.habilitado = TRUE
          GROUP BY organizaciones.id
      ) AS conteo
  );
  ```

  3. Identifique las organizaciones a las que les falte al menos un módulo de un sistema indicado; indique cuáles módulos faltan.

  ```postgresql
SELECT o.nombre AS organizacion, m.nombre AS modulo_faltante
FROM organizaciones AS o CROSS JOIN sistemas AS s
JOIN modulos AS m ON m.sistema_id = s.id
WHERE s.codigo = 'SST' AND NOT EXISTS (
    SELECT 1 FROM organizaciones_modulos AS om
    WHERE om.organizacion_id = o.id AND om.modulo_id = m.id AND om.habilitado
)
ORDER BY o.nombre, m.orden_presentacion;

  
  ```

  4. Encuentre las organizaciones con personas registradas que no tengan ningún sistema habilitado.

  ```postgresql
  SELECT DISTINCT organizaciones.id, organizaciones.nombre
  FROM organizaciones 
  INNER JOIN personas ON personas.organizacion_id = organizaciones.id
  LEFT JOIN organizaciones_sistemas ON organizaciones_sistemas.organizacion_id = organizaciones.id AND organizaciones_sistemas.habilitado = TRUE 
  WHERE organizaciones_sistemas.organizacion_id IS NULL;
  ```

  5. Identifique las organizaciones que tengan plantillas en exactamente tres de las cuatro etapas PHVA.

  ```postgresql
SELECT o.id, o.nombre
FROM organizaciones AS o
WHERE (SELECT COUNT(DISTINCT op.etapa_phva_id)
       FROM organizaciones_plantillas AS op WHERE op.organizacion_id = o.id) = 3
ORDER BY o.nombre;

  
  ```

  6. Calcule, por sistema y etapa PHVA, la cantidad de organizaciones distintas con plantillas asignadas.

  ```postgresql
  SELECT sistemas.nombre AS sistema,
         etapas_phva.nombre AS etapa,
         COUNT(DISTINCT organizaciones_plantillas.organizacion_id)
             AS cantidad_organizaciones
  FROM organizaciones_plantillas
  LEFT JOIN sistemas
  ON organizaciones_plantillas.sistema_id = sistemas.id
  LEFT JOIN etapas_phva
  ON organizaciones_plantillas.etapa_phva_id = etapas_phva.id
  GROUP BY sistemas.nombre, etapas_phva.nombre;
  ```

  7. Presente por organización columnas independientes con el número de personas activas, personas inactivas y total de personas.

  ```postgresql
SELECT o.id, o.nombre,
       COUNT(p.id) FILTER (WHERE p.activa)::integer AS activas,
       COUNT(p.id) FILTER (WHERE NOT p.activa)::integer AS inactivas,
       COUNT(p.id)::integer AS total
FROM organizaciones AS o LEFT JOIN personas AS p ON p.organizacion_id = o.id
GROUP BY o.id, o.nombre ORDER BY o.nombre;

  
  ```

  8. Calcule qué porcentaje de los módulos habilitados de cada organización corresponde a cada sistema.

  ```postgresql
  SELECT organizaciones.nombre AS organizacion,
         sistemas.nombre AS sistema,
         100.0 * COUNT(organizaciones_modulos.id) / NULLIF((
             SELECT COUNT(*)
             FROM organizaciones_modulos AS total
             WHERE total.organizacion_id = organizaciones.id
               AND total.habilitado = TRUE
         ), 0) AS porcentaje
  FROM organizaciones
  LEFT JOIN organizaciones_modulos
  ON organizaciones_modulos.organizacion_id = organizaciones.id
  AND organizaciones_modulos.habilitado = TRUE
  LEFT JOIN sistemas
  ON organizaciones_modulos.sistema_id = sistemas.id
  GROUP BY organizaciones.id,
           organizaciones.nombre,
           sistemas.nombre;
  ```

  9. Determine la etapa PHVA con menor cantidad de plantillas por organización; incluya las etapas sin plantillas y todos los empates.

  ```postgresql
WITH conteos AS (
    SELECT o.id AS organizacion_id, o.nombre AS organizacion,
           e.id AS etapa_id, e.nombre AS etapa, COUNT(op.id)::integer AS cantidad
    FROM organizaciones AS o CROSS JOIN etapas_phva AS e
    LEFT JOIN organizaciones_plantillas AS op
      ON op.organizacion_id = o.id AND op.etapa_phva_id = e.id
    GROUP BY o.id, o.nombre, e.id, e.nombre
), minimos AS (
    SELECT organizacion_id, MIN(cantidad) AS minimo FROM conteos GROUP BY organizacion_id
)
SELECT c.organizacion, c.etapa, c.cantidad
FROM conteos AS c JOIN minimos AS m USING (organizacion_id)
WHERE c.cantidad = m.minimo ORDER BY c.organizacion, c.etapa;

  
  ```

  10. Calcule por organización el porcentaje de documentos pendientes sobre el total de documentos considerados, utilizando las vistas de resumen disponibles.

  ```postgresql
  -- creacion vista 
  
  CREATE VIEW resumen_documentos_organizacion AS
  SELECT organizaciones.id AS organizacion_id,
         organizaciones.nombre AS organizacion,
         COUNT(documentos.id) FILTER (
             WHERE documentos.estado IN ('borrador', 'no_iniciado')
         ) AS documentos_pendientes,
         COUNT(documentos.id) AS total_documentos
  FROM organizaciones
  LEFT JOIN documentos
      ON documentos.organizacion_id = organizaciones.id
  GROUP BY organizaciones.id, organizaciones.nombre;
  
  -- 10 ejercicio consulta	
  
  SELECT organizacion,
         100.0 * documentos_pendientes
         / NULLIF(total_documentos, 0) AS porcentaje_pendientes
  FROM resumen_documentos_organizacion;
  ```

  11. Identifique las organizaciones cuyo porcentaje de documentos pendientes supere el promedio de las organizaciones con datos.

  ```postgresql
WITH porcentajes AS (
    SELECT organizacion_id, organizacion,
           100.0 * documentos_pendientes / NULLIF(total_documentos, 0) AS porcentaje
    FROM resumen_documentos_organizacion WHERE total_documentos > 0
)
SELECT organizacion_id, organizacion, porcentaje FROM porcentajes
WHERE porcentaje > (SELECT AVG(porcentaje) FROM porcentajes)
ORDER BY porcentaje DESC;

  
  ```

  12. Clasifique las organizaciones según su porcentaje de documentos finalizados: bajo para menos de 50 %, medio desde 50 % hasta menos de 80 %, y alto desde 80 %; identifique «sin información» cuando no haya documentos.

  ```postgresql
  SELECT organizacion,
  CASE
  WHEN total_documentos = 0 THEN 'sin información'
  WHEN 100.0 * (total_documentos - documentos_pendientes)
  / total_documentos < 50 THEN 'bajo'
  WHEN 100.0 * (total_documentos - documentos_pendientes)
  / total_documentos < 80 THEN 'medio'
  ELSE 'alto' 
  END AS clasificacion
  FROM resumen_documentos_organizacion;
  ```

  13. Genere un ranking de organizaciones por cantidad de documentos finalizados, asignando la misma posición a los empates.

  ```postgresql
SELECT o.id, o.nombre,
       COUNT(d.id) FILTER (WHERE d.estado = 'finalizado')::integer AS finalizados,
       RANK() OVER (ORDER BY COUNT(d.id) FILTER (WHERE d.estado = 'finalizado') DESC) AS puesto
FROM organizaciones AS o LEFT JOIN documentos AS d ON d.organizacion_id = o.id
GROUP BY o.id, o.nombre ORDER BY puesto, o.nombre;

  
  ```

  14. Muestre el porcentaje de cumplimiento de cada organización y la diferencia frente al promedio de las organizaciones de su mismo tamaño.

  ```postgresql
  SELECT organizaciones.nombre AS organizacion,
         100.0 * (
             resumen.total_documentos - resumen.documentos_pendientes
         ) / NULLIF(resumen.total_documentos, 0)
             AS porcentaje_cumplimiento,
         100.0 * (
             resumen.total_documentos - resumen.documentos_pendientes
         ) / NULLIF(resumen.total_documentos, 0)
         - AVG(
             100.0 * (
                 resumen_comparadas.total_documentos
                 - resumen_comparadas.documentos_pendientes
             ) / NULLIF(resumen_comparadas.total_documentos, 0)
         ) AS diferencia_frente_al_promedio
  FROM organizaciones
  JOIN resumen_documentos_organizacion AS resumen
  ON resumen.organizacion_id = organizaciones.id
  JOIN organizaciones AS comparadas
  ON comparadas.tamano_empresa_id = organizaciones.tamano_empresa_id
  JOIN resumen_documentos_organizacion AS resumen_comparadas
  ON resumen_comparadas.organizacion_id = comparadas.id
  GROUP BY organizaciones.id,
           organizaciones.nombre,
           resumen.total_documentos,
           resumen.documentos_pendientes;
  ```

  15. Obtenga la cantidad acumulada de documentos finalizados por organización y fecha de finalización. Si no existe esa fecha, documente la extensión necesaria.

  ```postgresql
SELECT o.nombre AS organizacion, d.fecha_finalizacion,
       COUNT(*) OVER (PARTITION BY o.id ORDER BY d.fecha_finalizacion, d.id
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS acumulado
FROM documentos AS d JOIN organizaciones AS o ON o.id = d.organizacion_id
WHERE d.estado = 'finalizado' AND d.fecha_finalizacion IS NOT NULL
ORDER BY o.nombre, d.fecha_finalizacion, d.id;

  
  ```

  16. Identifique pares de organizaciones diferentes ubicadas en el mismo municipio y con el mismo tamaño empresarial, sin repetir pares.

  ```postgresql
  SELECT primera.nombre AS organizacion_1,
         segunda.nombre AS organizacion_2
  FROM organizaciones AS primera
  JOIN organizaciones AS segunda
  ON primera.municipio_id = segunda.municipio_id 
  AND primera.tamano_empresa_id = segunda.tamano_empresa_id
  AND primera.id < segunda.id;
  ```

  17. Encuentre los cargos cuya ocupación supere el promedio de ocupación de los cargos de su propia organización, incluidos los cargos sin personas.

  ```postgresql
WITH ocupacion AS (
    SELECT c.organizacion_id, c.id, c.nombre,
           COUNT(p.id)::numeric AS personas
    FROM cargos AS c LEFT JOIN personas AS p
      ON p.organizacion_id = c.organizacion_id AND p.cargo_id = c.id
    GROUP BY c.organizacion_id, c.id, c.nombre
), promedios AS (
    SELECT organizacion_id, AVG(personas) AS promedio FROM ocupacion GROUP BY organizacion_id
)
SELECT o.nombre AS organizacion, x.nombre AS cargo, x.personas, pr.promedio
FROM ocupacion AS x JOIN promedios AS pr USING (organizacion_id)
JOIN organizaciones AS o ON o.id = x.organizacion_id
WHERE x.personas > pr.promedio ORDER BY o.nombre, x.nombre;

  
  ```

  18. Utilice un CTE para calcular el número de plantillas por organización y seleccionar las que superen el promedio general.

  ```postgresql
  WITH conteo_plantillas AS (
      SELECT organizaciones.nombre AS organizacion,
      COUNT(organizaciones_plantillas.id) AS cantidad_plantillas
      FROM organizaciones
      LEFT JOIN organizaciones_plantillas
      ON organizaciones_plantillas.organizacion_id = organizaciones.id
      GROUP BY organizaciones.id, organizaciones.nombre
  )
  SELECT organizacion, cantidad_plantillas
  FROM conteo_plantillas
  WHERE cantidad_plantillas > (
      SELECT AVG(cantidad_plantillas)
      FROM conteo_plantillas
  );
  ```

  19. Utilice CTE para calcular por separado personas, módulos y plantillas por organización y consolidar los resultados sin multiplicar registros.

  ```postgresql
WITH per AS (SELECT organizacion_id, COUNT(*)::integer AS personas FROM personas GROUP BY organizacion_id),
mods AS (SELECT organizacion_id, COUNT(*)::integer AS modulos FROM organizaciones_modulos WHERE habilitado GROUP BY organizacion_id),
plans AS (SELECT organizacion_id, COUNT(*)::integer AS plantillas FROM organizaciones_plantillas GROUP BY organizacion_id)
SELECT o.id, o.nombre, COALESCE(per.personas,0) AS personas,
       COALESCE(mods.modulos,0) AS modulos, COALESCE(plans.plantillas,0) AS plantillas
FROM organizaciones AS o LEFT JOIN per ON per.organizacion_id=o.id
LEFT JOIN mods ON mods.organizacion_id=o.id LEFT JOIN plans ON plans.organizacion_id=o.id
ORDER BY o.nombre;

  
  ```

  20. Liste por organización cada etapa PHVA que aún no tenga plantillas asignadas.

  ```postgresql
  SELECT organizaciones.nombre AS organizacion,
         etapas_phva.nombre AS etapa_sin_plantillas
  FROM organizaciones
  JOIN etapas_phva ON TRUE
  LEFT JOIN organizaciones_plantillas
  ON organizaciones_plantillas.organizacion_id = organizaciones.id
  AND organizaciones_plantillas.etapa_phva_id = etapas_phva.id
  WHERE organizaciones_plantillas.id IS NULL;
  ```

  21. Obtenga la plantilla actualizada más recientemente por organización, mostrando todos los empates y considerando solo fechas no nulas.

  ```postgresql
WITH ordenadas AS (
    SELECT o.nombre AS organizacion, p.nombre AS plantilla, op.updated_at,
           RANK() OVER (PARTITION BY o.id ORDER BY op.updated_at DESC) AS r
    FROM organizaciones AS o JOIN organizaciones_plantillas AS op ON op.organizacion_id=o.id
    JOIN plantillas AS p ON p.id=op.plantilla_id WHERE op.updated_at IS NOT NULL
)
SELECT organizacion, plantilla, updated_at FROM ordenadas WHERE r=1
ORDER BY organizacion, plantilla;

  
  ```

  22. A partir de `vm_template_pesv_docs_summary` y `vm_template_sst_docs_summary`, identifique las organizaciones que tengan documentos pendientes en ambos sistemas.

  ```postgresql
  --creacion vista materializada 
  
  CREATE MATERIALIZED VIEW vm_template_sst_docs_summary AS
  SELECT documentos.organizacion_id,
         COUNT(documentos.id) AS documentos_pendientes
  FROM documentos
  JOIN organizaciones_plantillas
  ON documentos.organizacion_plantilla_id = organizaciones_plantillas.id
  JOIN sistemas
  ON organizaciones_plantillas.sistema_id = sistemas.id
  WHERE sistemas.codigo = 'SST'
  AND documentos.estado IN ('borrador', 'no_iniciado')
  GROUP BY documentos.organizacion_id;
  
  CREATE MATERIALIZED VIEW vm_template_pesv_docs_summary AS
  SELECT documentos.organizacion_id,
         COUNT(documentos.id) AS documentos_pendientes
  FROM documentos
  JOIN organizaciones_plantillas
  ON documentos.organizacion_plantilla_id = organizaciones_plantillas.id
  JOIN sistemas
  ON organizaciones_plantillas.sistema_id = sistemas.id
  WHERE sistemas.codigo = 'PESV'
  AND documentos.estado IN ('borrador', 'no_iniciado')
  GROUP BY documentos.organizacion_id;
  
  --consulta 20 
  SELECT organizaciones.nombre AS organizacion
  FROM organizaciones
  JOIN vm_template_sst_docs_summary
      ON vm_template_sst_docs_summary.organizacion_id = organizaciones.id
  JOIN vm_template_pesv_docs_summary
      ON vm_template_pesv_docs_summary.organizacion_id = organizaciones.id;
  ```

  23. Consolide por organización y sistema los documentos finalizados, en borrador, no iniciados y el total considerado; identifique las categorías no presentes en las vistas disponibles.

  ```postgresql
-- Las vistas del ejercicio 22 solo cuentan pendientes; se consultan documentos para separar estados.
SELECT o.nombre AS organizacion, s.codigo AS sistema,
       COUNT(d.id) FILTER (WHERE d.estado='finalizado')::integer AS finalizados,
       COUNT(d.id) FILTER (WHERE d.estado='borrador')::integer AS borradores,
       COUNT(d.id) FILTER (WHERE d.estado='no_iniciado')::integer AS no_iniciados,
       COUNT(d.id)::integer AS total
FROM organizaciones AS o JOIN organizaciones_plantillas AS op ON op.organizacion_id=o.id
JOIN sistemas AS s ON s.id=op.sistema_id
LEFT JOIN documentos AS d ON d.organizacion_id=op.organizacion_id AND d.organizacion_plantilla_id=op.id
GROUP BY o.id, o.nombre, s.codigo ORDER BY o.nombre, s.codigo;

  
  ```

  24. Compare el porcentaje de cumplimiento de SST y PESV para cada organización y muestre primero las diferencias absolutas más altas; indique los casos sin información para alguno de los sistemas.

  ```postgresql
  SELECT porcentajes.organizacion,
         porcentajes.cumplimiento_sst,
         porcentajes.cumplimiento_pesv,
         ABS(
             porcentajes.cumplimiento_sst
             - porcentajes.cumplimiento_pesv
         ) AS diferencia_absoluta
  FROM (
    		SELECT organizaciones.nombre AS organizacion,
             AVG(
                 CASE
                     WHEN sistemas.codigo = 'SST'
                          AND documentos.estado = 'finalizado' THEN 100.0
                     WHEN sistemas.codigo = 'SST' THEN 0.0
                 END
             ) AS cumplimiento_sst,
             AVG(
                 CASE
                     WHEN sistemas.codigo = 'PESV'
                          AND documentos.estado = 'finalizado' THEN 100.0
                     WHEN sistemas.codigo = 'PESV' THEN 0.0
                 END
             ) AS cumplimiento_pesv
      FROM organizaciones
      LEFT JOIN documentos
      ON documentos.organizacion_id = organizaciones.id
      LEFT JOIN organizaciones_plantillas
      ON documentos.organizacion_plantilla_id = organizaciones_plantillas.id
      LEFT JOIN sistemas
      ON organizaciones_plantillas.sistema_id = sistemas.id
      GROUP BY organizaciones.id, organizaciones.nombre
  ) AS porcentajes
  ORDER BY diferencia_absoluta DESC NULLS LAST;
  ```

  25. Construya una vista que indique, por organización y etapa PHVA, la cantidad de plantillas y la participación porcentual de esa etapa respecto al total de plantillas de la organización.

  ```postgresql
CREATE OR REPLACE VIEW vw_plantillas_por_etapa_phva AS
WITH conteos AS (
    SELECT o.id AS organizacion_id, o.nombre AS organizacion,
           e.id AS etapa_id, e.nombre AS etapa, e.orden,
           COUNT(op.id)::integer AS cantidad
    FROM organizaciones AS o CROSS JOIN etapas_phva AS e
    LEFT JOIN organizaciones_plantillas AS op ON op.organizacion_id=o.id AND op.etapa_phva_id=e.id
    GROUP BY o.id, o.nombre, e.id, e.nombre, e.orden
), totales AS (
    SELECT organizacion_id, SUM(cantidad) AS total FROM conteos GROUP BY organizacion_id
)
SELECT c.organizacion_id, c.organizacion, c.etapa, c.cantidad,
       t.total AS total_plantillas,
       ROUND(100.0*c.cantidad/NULLIF(t.total,0),2) AS porcentaje
FROM conteos AS c JOIN totales AS t USING (organizacion_id);

  
  ```

- ### CONSULTAS ORIENTADAS A VISTAS Y VISTAS MATERIALIZADAS

  1. Cree una vista que muestre las personas activas con su organización y cargo, incluyendo personas sin cargo.

  ```postgresql
  
CREATE OR REPLACE VIEW vw_personas_activas AS
SELECT p.id AS persona_id, o.id AS organizacion_id, o.nombre AS organizacion,
       p.nombres, p.apellidos, p.correo, c.nombre AS cargo
FROM personas AS p
JOIN organizaciones AS o ON o.id = p.organizacion_id
LEFT JOIN cargos AS c
  ON c.id = p.cargo_id AND c.organizacion_id = p.organizacion_id
WHERE p.activa = TRUE;

  
  ```

  2. Cree una vista que relacione país y departamento con la cantidad de organizaciones registradas en cada departamento.

  ```postgresql
  CREATE VIEW organizaciones_por_departamento AS
  SELECT paises.nombre AS pais,
         departamentos.nombre AS departamento,
         COUNT(organizaciones.id) AS cantidad_organizaciones
  FROM departamentos
  JOIN paises
  ON departamentos.pais_id = paises.id
  LEFT JOIN organizaciones
  ON organizaciones.departamento_id = departamentos.id
  GROUP BY paises.nombre, departamentos.nombre;
  ```

  3. Cree una vista que muestre, por organización, los sistemas habilitados y el número de módulos habilitados en cada sistema.

  ```postgresql
CREATE OR REPLACE VIEW vw_sistemas_modulos_habilitados AS
SELECT o.id AS organizacion_id, o.nombre AS organizacion,
       s.id AS sistema_id, s.nombre AS sistema,
       COUNT(om.id) FILTER (WHERE om.habilitado)::integer AS modulos_habilitados
FROM organizaciones AS o
JOIN organizaciones_sistemas AS os ON os.organizacion_id=o.id AND os.habilitado
JOIN sistemas AS s ON s.id=os.sistema_id
LEFT JOIN organizaciones_modulos AS om
  ON om.organizacion_id=o.id AND om.sistema_id=s.id
GROUP BY o.id, o.nombre, s.id, s.nombre;

  
  ```

  4. Cree una vista que identifique, para cada organización, las etapas PHVA sin plantillas asignadas.

  ```postgresql
  CREATE VIEW organizaciones_etapas_sin_plantillas AS
  SELECT organizaciones.nombre AS organizacion,
         etapas_phva.nombre AS etapa_sin_plantillas
  FROM organizaciones
  JOIN etapas_phva ON TRUE
  LEFT JOIN organizaciones_plantillas
  ON organizaciones_plantillas.organizacion_id = organizaciones.id
  AND organizaciones_plantillas.etapa_phva_id = etapas_phva.id
  WHERE organizaciones_plantillas.id IS NULL;
  ```

  5. Cree una vista que muestre los cargos de cada organización y el número de personas activas e inactivas asociadas.

  ```postgresql
CREATE OR REPLACE VIEW vw_cargos_personas_estado AS
SELECT o.id AS organizacion_id, o.nombre AS organizacion,
       c.id AS cargo_id, c.nombre AS cargo,
       COUNT(p.id) FILTER (WHERE p.activa)::integer AS activas,
       COUNT(p.id) FILTER (WHERE NOT p.activa)::integer AS inactivas
FROM organizaciones AS o JOIN cargos AS c ON c.organizacion_id=o.id
LEFT JOIN personas AS p ON p.organizacion_id=c.organizacion_id AND p.cargo_id=c.id
GROUP BY o.id, o.nombre, c.id, c.nombre;

  
  ```

  6. Cree una vista materializada con el total de plantillas por organización, sistema y etapa PHVA.

  ```postgresql
  CREATE MATERIALIZED VIEW vm_plantillas_organizacion_sistema_etapa AS
  SELECT organizacion_id,
         sistema_id,
         etapa_phva_id,
         COUNT(*) AS cantidad_plantillas
  FROM organizaciones_plantillas
  GROUP BY organizacion_id, sistema_id, etapa_phva_id;
  ```

  7. Agregue o modifique una asignación de plantilla, consulte la vista materializada anterior, ejecute `REFRESH MATERIALIZED VIEW` y compare los resultados antes y después.

  ```postgresql
SELECT * FROM vm_plantillas_organizacion_sistema_etapa
ORDER BY organizacion_id, sistema_id, etapa_phva_id;
BEGIN;
UPDATE organizaciones_plantillas
SET etapa_phva_id = CASE WHEN etapa_phva_id=(SELECT MIN(id) FROM etapas_phva)
                         THEN (SELECT MAX(id) FROM etapas_phva)
                         ELSE (SELECT MIN(id) FROM etapas_phva) END
WHERE id=(SELECT MIN(id) FROM organizaciones_plantillas);
REFRESH MATERIALIZED VIEW vm_plantillas_organizacion_sistema_etapa;
SELECT * FROM vm_plantillas_organizacion_sistema_etapa
ORDER BY organizacion_id, sistema_id, etapa_phva_id;
ROLLBACK;
REFRESH MATERIALIZED VIEW vm_plantillas_organizacion_sistema_etapa;

  
  ```

  8. Proponga un índice para consultar la vista materializada por organización y etapa; compruebe su utilidad mediante `EXPLAIN` y explique el resultado.

  ```postgresql
  CREATE INDEX idx_vm_plantillas_organizacion_etapa
  ON vm_plantillas_organizacion_sistema_etapa (
      organizacion_id,
      etapa_phva_id
  );
  
  EXPLAIN
  SELECT *
  FROM vm_plantillas_organizacion_sistema_etapa
  WHERE organizacion_id = 1
    AND etapa_phva_id = 1;
  ```

- ### Procedimientos Almacenados 

  1. Desarrolle un procedimiento que actualice los datos de contacto de una organización, verificando que exista y que el correo cumpla las reglas definidas en el modelo.

  ```postgresql
  
CREATE OR REPLACE PROCEDURE actualizar_contacto_organizacion(
    p_organizacion_id integer, p_telefono varchar, p_correo varchar)
LANGUAGE plpgsql AS $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM organizaciones WHERE id = p_organizacion_id) THEN
        RAISE EXCEPTION 'La organización % no existe', p_organizacion_id;
    END IF;
    IF p_correo IS NOT NULL AND p_correo !~* '^[A-Z0-9._%+%-]+@[A-Z0-9.-]+\.[A-Z]{2,}$' THEN
        RAISE EXCEPTION 'El correo no tiene un formato válido';
    END IF;
    UPDATE organizaciones SET telefono = p_telefono, correo = p_correo
    WHERE id = p_organizacion_id;
END;
$$;

  
  ```

  2. Desarrolle un procedimiento que cambie el estado de una persona, validando que pertenezca a la organización indicada.

  ```postgresql
  CREATE OR REPLACE PROCEDURE cambiar_estado_persona(
      p_organizacion_id INTEGER,
      p_persona_id INTEGER,
      p_activa BOOLEAN
  )
  LANGUAGE plpgsql
  AS $$
  BEGIN
      UPDATE personas
      SET activa = p_activa
      WHERE id = p_persona_id
      AND organizacion_id = p_organizacion_id;
  
      IF NOT FOUND THEN
          RAISE EXCEPTION
              'La persona % no existe en la organización %',
              p_persona_id, p_organizacion_id;
      END IF;
  END;
  $$;
  ```

  3. Desarrolle un procedimiento que reactive una organización y registre la fecha del cambio si el esquema dispone de ella.

  ```postgresql
CREATE OR REPLACE PROCEDURE reactivar_organizacion(p_organizacion_id integer)
LANGUAGE plpgsql AS $$
BEGIN
    UPDATE organizaciones SET activa=TRUE, fecha_cambio_estado=CURRENT_TIMESTAMP
    WHERE id=p_organizacion_id;
    IF NOT FOUND THEN RAISE EXCEPTION 'La organización % no existe', p_organizacion_id; END IF;
END;
$$;

  
  ```

  4. Desarrolle un procedimiento que asigne varios módulos indicados a una organización activa, evitando duplicados y revirtiendo la operación si alguno no es válido.

  ```postgresql
  CREATE OR REPLACE PROCEDURE asignar_modulos_organizacion(
      p_organizacion_id INTEGER,
      p_modulos INTEGER[]
  )
  LANGUAGE plpgsql
  AS $$
  DECLARE
      i INTEGER;
      v_sistema_id INTEGER;
  BEGIN
      IF NOT EXISTS (
          SELECT 1
          FROM organizaciones
          WHERE id = p_organizacion_id
            AND activa = TRUE
      ) THEN
          RAISE EXCEPTION
              'La organización % no existe o no está activa',
              p_organizacion_id;
      END IF;
  
      FOR i IN 1..array_length(p_modulos, 1) LOOP
          SELECT sistema_id
          INTO v_sistema_id
          FROM modulos
          WHERE id = p_modulos[i];
  
          IF NOT FOUND THEN
              RAISE EXCEPTION 'El módulo % no existe', p_modulos[i];
          END IF;
  
          IF NOT EXISTS (
              SELECT 1
              FROM organizaciones_modulos
              WHERE organizacion_id = p_organizacion_id
                AND modulo_id = p_modulos[i]
          ) THEN
              INSERT INTO organizaciones_modulos (
                  organizacion_id, modulo_id, sistema_id, habilitado
              )
              VALUES (
                  p_organizacion_id, p_modulos[i], v_sistema_id, TRUE
              );
          END IF;
      END LOOP;
  END;
  $$;
  ```

  5. Desarrolle un procedimiento que deshabilite un sistema de una organización solo cuando no existan dependencias activas que lo impidan.

  ```postgresql
CREATE OR REPLACE PROCEDURE deshabilitar_sistema_organizacion(
    p_organizacion_id integer, p_sistema_id integer)
LANGUAGE plpgsql AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM organizaciones_modulos
      WHERE organizacion_id=p_organizacion_id AND sistema_id=p_sistema_id AND habilitado) THEN
        RAISE EXCEPTION 'No se puede deshabilitar: existen módulos habilitados';
    END IF;
    UPDATE organizaciones_sistemas SET habilitado=FALSE
    WHERE organizacion_id=p_organizacion_id AND sistema_id=p_sistema_id;
    IF NOT FOUND THEN RAISE EXCEPTION 'No existe esa asignación de sistema'; END IF;
END;
$$;

  
  ```

  6. Desarrolle un procedimiento que reasigne una plantilla a otra etapa PHVA, verificando su pertenencia a la organización indicada.

  ```postgresql
  CREATE OR REPLACE PROCEDURE reasignar_etapa_plantilla(
      p_organizacion_id INTEGER,
      p_plantilla_id INTEGER,
      p_etapa_phva_id INTEGER
  )
  LANGUAGE plpgsql
  AS $$
  BEGIN
      UPDATE organizaciones_plantillas
      SET etapa_phva_id = p_etapa_phva_id
      WHERE organizacion_id = p_organizacion_id
        AND plantilla_id = p_plantilla_id;
  
      IF NOT FOUND THEN
          RAISE EXCEPTION
              'La plantilla % no está asignada a la organización %',
              p_plantilla_id, p_organizacion_id;
      END IF;
  END;
  $$;
  ```

  7. Desarrolle un procedimiento que actualice la descripción de un cargo, verificando su pertenencia a la organización.

  ```postgresql
CREATE OR REPLACE PROCEDURE actualizar_descripcion_cargo(
    p_organizacion_id integer, p_cargo_id integer, p_descripcion text)
LANGUAGE plpgsql AS $$
BEGIN
    IF p_descripcion IS NULL OR btrim(p_descripcion)='' THEN RAISE EXCEPTION 'La descripción no puede estar vacía'; END IF;
    UPDATE cargos SET descripcion=p_descripcion
    WHERE organizacion_id=p_organizacion_id AND id=p_cargo_id;
    IF NOT FOUND THEN RAISE EXCEPTION 'El cargo no pertenece a la organización'; END IF;
END;
$$;

  
  ```

  8. Desarrolle un procedimiento que cambie el municipio de una organización, validando la existencia y coherencia de su departamento y país.

  ```postgresql
  CREATE OR REPLACE PROCEDURE cambiar_municipio_organizacion(
      p_organizacion_id INTEGER,
      p_municipio_id INTEGER
  )
  LANGUAGE plpgsql
  AS $$
  DECLARE
      v_departamento_id INTEGER;
      v_pais_id INTEGER;
  BEGIN
      SELECT departamentos.id, paises.id
      INTO v_departamento_id, v_pais_id
      FROM municipios
      JOIN departamentos
      ON municipios.departamento_id = departamentos.id
      JOIN paises
      ON departamentos.pais_id = paises.id
      WHERE municipios.id = p_municipio_id;
  
      IF NOT FOUND THEN
          RAISE EXCEPTION
              'El municipio % no existe o su ubicación no es válida',
              p_municipio_id;
      END IF;
  
      UPDATE organizaciones
      SET municipio_id = p_municipio_id,
          departamento_id = v_departamento_id,
          pais_id = v_pais_id
      WHERE id = p_organizacion_id;
  
      IF NOT FOUND THEN
          RAISE EXCEPTION
              'La organización % no existe',
              p_organizacion_id;
      END IF;
  END;
  $$;
  ```

  9. Desarrolle un procedimiento que desactive una persona y libere sus bloqueos de edición activos, si el modelo permite asociarlos a ella.

  ```postgresql
CREATE OR REPLACE PROCEDURE desactivar_persona_y_liberar_bloqueos(
    p_organizacion_id integer, p_persona_id integer)
LANGUAGE plpgsql AS $$
BEGIN
    UPDATE personas SET activa=FALSE WHERE organizacion_id=p_organizacion_id AND id=p_persona_id;
    IF NOT FOUND THEN RAISE EXCEPTION 'Persona no encontrada en esa organización'; END IF;
    UPDATE bloqueos_edicion SET activo=FALSE,
        liberado_en=GREATEST(CURRENT_TIMESTAMP, created_at)
    WHERE organizacion_id=p_organizacion_id AND persona_id=p_persona_id AND activo;
END;
$$;

  
  ```

  10. Desarrolle un procedimiento que retire una plantilla asignada a una organización únicamente si no tiene documentos dependientes que deban conservarse.

  ```postgresql
  CREATE OR REPLACE PROCEDURE retirar_plantilla_organizacion(
      p_organizacion_id INTEGER,
      p_plantilla_id INTEGER
  )
  LANGUAGE plpgsql
  AS $$
  BEGIN
      IF EXISTS (
          SELECT 1
          FROM documentos
          JOIN organizaciones_plantillas
          ON documentos.organizacion_plantilla_id =
                 organizaciones_plantillas.id
          WHERE organizaciones_plantillas.organizacion_id =
                p_organizacion_id
          AND organizaciones_plantillas.plantilla_id = p_plantilla_id
      ) THEN
          RAISE EXCEPTION
              'La plantilla % de la organización % tiene documentos asociados',
              p_plantilla_id, p_organizacion_id;
      END IF;
  
      DELETE FROM organizaciones_plantillas
      WHERE organizacion_id = p_organizacion_id
      AND plantilla_id = p_plantilla_id;
  
      IF NOT FOUND THEN
          RAISE EXCEPTION
              'La plantilla % no está asignada a la organización %',
              p_plantilla_id, p_organizacion_id;
      END IF;
  END;
  $$;
  ```

  11. Desarrolle un procedimiento que reciba una organización y muestre mediante `RAISE NOTICE` el número de personas activas e inactivas.

  ```postgresql
CREATE OR REPLACE PROCEDURE mostrar_estado_personas(p_organizacion_id integer)
LANGUAGE plpgsql AS $$
DECLARE v_activas bigint; v_inactivas bigint;
BEGIN
    IF NOT EXISTS (SELECT 1 FROM organizaciones WHERE id=p_organizacion_id) THEN
        RAISE EXCEPTION 'La organización % no existe', p_organizacion_id;
    END IF;
    SELECT COUNT(*) FILTER (WHERE activa), COUNT(*) FILTER (WHERE NOT activa)
    INTO v_activas, v_inactivas FROM personas WHERE organizacion_id=p_organizacion_id;
    RAISE NOTICE 'Personas activas: %, inactivas: %', v_activas, v_inactivas;
END;
$$;

  
  ```

  12. Desarrolle un procedimiento que reciba una organización y muestre su porcentaje de documentos pendientes y el total considerado.

  ```postgresql
  CREATE OR REPLACE PROCEDURE mostrar_pendientes_organizacion(
      p_organizacion_id INTEGER
  )
  LANGUAGE plpgsql
  AS $$
  DECLARE
      v_total BIGINT;
      v_porcentaje NUMERIC;
  BEGIN
      SELECT total_documentos,
             100.0 * documentos_pendientes
             / NULLIF(total_documentos, 0)
      INTO v_total, v_porcentaje
      FROM resumen_documentos_organizacion
      WHERE organizacion_id = p_organizacion_id;
  
      IF NOT FOUND THEN
          RAISE EXCEPTION
              'La organización % no existe',
              p_organizacion_id;
      END IF;
  
      RAISE NOTICE
          'Porcentaje de documentos pendientes: %; total considerado: %',
          v_porcentaje, v_total;
  END;
  $$;
  ```

  13. Desarrolle un procedimiento que reciba una organización y un sistema y muestre el número de módulos habilitados para esa combinación.

  ```postgresql
CREATE OR REPLACE PROCEDURE mostrar_modulos_habilitados(
    p_organizacion_id integer, p_sistema_id integer)
LANGUAGE plpgsql AS $$
DECLARE v_total bigint;
BEGIN
    SELECT COUNT(*) INTO v_total FROM organizaciones_modulos
    WHERE organizacion_id=p_organizacion_id AND sistema_id=p_sistema_id AND habilitado;
    RAISE NOTICE 'Organización %, sistema %, módulos habilitados: %',
      p_organizacion_id, p_sistema_id, v_total;
END;
$$;

  
  ```

  14. Desarrolle un procedimiento que actualice los datos básicos y la ubicación de una organización de forma atómica, aplicando validaciones.

  ```postgresql
  CREATE OR REPLACE PROCEDURE actualizar_datos_organizacion(
      p_organizacion_id INTEGER,
      p_nombre VARCHAR,
      p_telefono VARCHAR,
      p_correo VARCHAR,
      p_pais_id INTEGER,
      p_departamento_id INTEGER,
      p_municipio_id INTEGER
  )
  LANGUAGE plpgsql
  AS $$
  BEGIN
      IF p_pais_id IS NOT NULL AND NOT EXISTS (
          SELECT 1
          FROM paises
          WHERE id = p_pais_id
      ) THEN
          RAISE EXCEPTION 'El país % no existe', p_pais_id;
      END IF;
  
      IF p_departamento_id IS NOT NULL AND NOT EXISTS (
          SELECT 1
          FROM departamentos
          WHERE id = p_departamento_id
            AND pais_id = p_pais_id
      ) THEN
          RAISE EXCEPTION
              'El departamento no existe o no pertenece al país indicado';
      END IF;
  
      IF p_municipio_id IS NOT NULL AND NOT EXISTS (
          SELECT 1
          FROM municipios
          WHERE id = p_municipio_id
            AND departamento_id = p_departamento_id
      ) THEN
          RAISE EXCEPTION
              'El municipio no existe o no pertenece al departamento indicado';
      END IF;
  
      UPDATE organizaciones
      SET nombre = p_nombre,
          telefono = p_telefono,
          correo = p_correo,
          pais_id = p_pais_id,
          departamento_id = p_departamento_id,
          municipio_id = p_municipio_id
      WHERE id = p_organizacion_id;
  
      IF NOT FOUND THEN
          RAISE EXCEPTION
              'La organización % no existe',
              p_organizacion_id;
      END IF;
  END;
  $$;
  ```

  15. Desarrolle un procedimiento de asignación de módulos que maneje explícitamente errores de clave foránea y de duplicidad, sin ocultar errores inesperados.

  ```postgresql
CREATE OR REPLACE PROCEDURE asignar_modulos_validando_errores(
    p_organizacion_id integer, p_sistema_id integer, p_modulos integer[])
LANGUAGE plpgsql AS $$
DECLARE v_modulo integer;
BEGIN
    IF NOT EXISTS (SELECT 1 FROM organizaciones WHERE id=p_organizacion_id AND activa) THEN
        RAISE EXCEPTION 'Organización inexistente o inactiva';
    END IF;
    IF NOT EXISTS (SELECT 1 FROM organizaciones_sistemas
      WHERE organizacion_id=p_organizacion_id AND sistema_id=p_sistema_id AND habilitado) THEN
        RAISE EXCEPTION 'Sistema no habilitado para la organización';
    END IF;
    BEGIN
        FOREACH v_modulo IN ARRAY p_modulos LOOP
            IF NOT EXISTS (SELECT 1 FROM modulos WHERE id=v_modulo AND sistema_id=p_sistema_id) THEN
                RAISE EXCEPTION 'El módulo % no existe o no pertenece al sistema', v_modulo;
            END IF;
            INSERT INTO organizaciones_modulos(organizacion_id, modulo_id, sistema_id, habilitado)
            VALUES (p_organizacion_id, v_modulo, p_sistema_id, TRUE);
        END LOOP;
    EXCEPTION
        WHEN foreign_key_violation THEN RAISE EXCEPTION 'Error de clave foránea al asignar los módulos';
        WHEN unique_violation THEN RAISE EXCEPTION 'Uno de los módulos ya estaba asignado';
    END;
END;
$$;

  
  ```

- ### FUNCIONES ALMACENADAS 

  1. Implemente una función que retorne la cantidad de personas activas de una organización indicada.

  ```postgresql
  
CREATE OR REPLACE FUNCTION contar_personas_activas(p_organizacion_id integer)
RETURNS bigint LANGUAGE sql STABLE AS $$
    SELECT COUNT(*) FROM personas
    WHERE organizacion_id = p_organizacion_id AND activa = TRUE
$$;

  
  ```

  2. Implemente una función que retorne el porcentaje de documentos pendientes de una organización o `NULL` si no hay documentos considerados.

  ```postgresql
  CREATE OR REPLACE FUNCTION porcentaje_documentos_pendientes(
      p_organizacion_id INTEGER
  )
  RETURNS NUMERIC
  LANGUAGE plpgsql
  AS $$
  DECLARE
      v_porcentaje NUMERIC;
  BEGIN
      SELECT 100.0 * documentos_pendientes
             / NULLIF(total_documentos, 0)
      INTO v_porcentaje
      FROM resumen_documentos_organizacion
      WHERE organizacion_id = p_organizacion_id;
  
      RETURN v_porcentaje;
  END;
  $$;
  ```

  3. mplemente una función booleana que indique si una organización tiene al menos una plantilla en una etapa PHVA indicada.

  ```postgresql
CREATE OR REPLACE FUNCTION organizacion_tiene_plantilla_etapa(
    p_organizacion_id integer, p_etapa_phva_id integer)
RETURNS boolean LANGUAGE sql STABLE AS $$
    SELECT EXISTS (SELECT 1 FROM organizaciones_plantillas
      WHERE organizacion_id=p_organizacion_id AND etapa_phva_id=p_etapa_phva_id)
$$;

  
  ```

  4. Implemente una función que reciba el identificador de una organización y retorne el número de módulos habilitados.

  ```postgresql
  CREATE OR REPLACE FUNCTION cantidad_modulos_habilitados(
      p_organizacion_id INTEGER
  )
  RETURNS BIGINT
  LANGUAGE plpgsql
  AS $$
  DECLARE
      v_cantidad BIGINT;
  BEGIN
      SELECT COUNT(*)
      INTO v_cantidad
      FROM organizaciones_modulos
      WHERE organizacion_id = p_organizacion_id
        AND habilitado = TRUE;
  
      RETURN v_cantidad;
  END;
  $$;
  ```

  5. Implemente una función que retorne la cantidad de formatos asociados a un módulo indicado.

  ```postgresql
CREATE OR REPLACE FUNCTION contar_formatos_modulo(p_modulo_id integer)
RETURNS bigint LANGUAGE sql STABLE AS $$
    SELECT COUNT(*) FROM formatos WHERE modulo_id=p_modulo_id
$$;

  
  ```

  6. Implemente una función tabular que liste las etapas PHVA y la cantidad de plantillas de una organización en cada etapa, incluidas las etapas sin plantillas.

  ```postgresql
  CREATE OR REPLACE FUNCTION plantillas_por_etapa(
      p_organizacion_id INTEGER
  )
  RETURNS TABLE (
      etapa VARCHAR,
      cantidad_plantillas BIGINT
  )
  LANGUAGE plpgsql
  AS $$
  BEGIN
      RETURN QUERY
      SELECT etapas_phva.nombre,
             COUNT(organizaciones_plantillas.id)
      FROM etapas_phva
      LEFT JOIN organizaciones_plantillas
          ON organizaciones_plantillas.etapa_phva_id = etapas_phva.id
         AND organizaciones_plantillas.organizacion_id = p_organizacion_id
      GROUP BY etapas_phva.id, etapas_phva.nombre;
  END;
  $$;
  ```

  7. Implemente una función tabular que retorne los cargos de una organización junto con el número de personas asignadas a cada cargo.

  ```postgresql
CREATE OR REPLACE FUNCTION cargos_y_personas_organizacion(p_organizacion_id integer)
RETURNS TABLE(cargo_id integer, cargo varchar, personas_asignadas bigint)
LANGUAGE sql STABLE AS $$
    SELECT c.id, c.nombre, COUNT(p.id)
    FROM cargos AS c LEFT JOIN personas AS p
      ON p.organizacion_id=c.organizacion_id AND p.cargo_id=c.id
    WHERE c.organizacion_id=p_organizacion_id
    GROUP BY c.id, c.nombre ORDER BY c.nombre
$$;

  
  ```

  8. Implemente una función que clasifique un porcentaje como bajo, medio o alto utilizando los umbrales del ejercicio avanzado 12 y retorne «sin información» para `NULL`.

  ```postgresql
  CREATE OR REPLACE FUNCTION clasificar_porcentaje(
      p_porcentaje NUMERIC
  )
  RETURNS TEXT
  LANGUAGE plpgsql
  AS $$
  BEGIN
      IF p_porcentaje IS NULL THEN
          RETURN 'sin información';
      ELSIF p_porcentaje < 50 THEN
          RETURN 'bajo';
      ELSIF p_porcentaje < 80 THEN
          RETURN 'medio';
      ELSE
          RETURN 'alto';
      END IF;
  END;
  $$;
  ```

- ### TRIGGERS

  1. Implemente un trigger que actualice `updated_at` al modificar un cargo, si el campo existe o después de proponerlo.

  ```postgresql
  
CREATE OR REPLACE FUNCTION fijar_updated_at_cargo()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN NEW.updated_at := CURRENT_TIMESTAMP; RETURN NEW; END;
$$;
CREATE TRIGGER trg_cargos_updated_at
BEFORE UPDATE ON cargos FOR EACH ROW EXECUTE FUNCTION fijar_updated_at_cargo();

  
  ```

  2. Implemente un trigger que registre la fecha de actualización al modificar la asignación de un módulo a una organización.

  ```postgresql
  CREATE OR REPLACE FUNCTION actualizar_fecha_asignacion_modulo()
  RETURNS TRIGGER
  LANGUAGE plpgsql
  AS $$
  BEGIN
      NEW.updated_at := CURRENT_TIMESTAMP;
      RETURN NEW;
  END;
  $$;
  
  CREATE TRIGGER trg_fecha_asignacion_modulo
  BEFORE UPDATE ON organizaciones_modulos
  FOR EACH ROW
  EXECUTE FUNCTION actualizar_fecha_asignacion_modulo();
  ```

  3. Implemente un trigger que impida activar una persona perteneciente a una organización inactiva.

  ```postgresql
CREATE OR REPLACE FUNCTION validar_activacion_persona()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    IF NEW.activa AND NOT EXISTS (SELECT 1 FROM organizaciones
      WHERE id=NEW.organizacion_id AND activa) THEN
        RAISE EXCEPTION 'No se puede activar una persona de una organización inactiva';
    END IF;
    RETURN NEW;
END;
$$;
CREATE TRIGGER trg_validar_activacion_persona
BEFORE INSERT OR UPDATE OF activa, organizacion_id ON personas
FOR EACH ROW EXECUTE FUNCTION validar_activacion_persona();

  
  ```

  4. Implemente un trigger que impida habilitar un módulo si la organización no tiene habilitado el sistema al que pertenece.

  ```postgresql
  CREATE OR REPLACE FUNCTION validar_sistema_modulo_habilitado()
  RETURNS TRIGGER
  LANGUAGE plpgsql
  AS $$
  BEGIN
      IF NEW.habilitado = TRUE AND NOT EXISTS (
          SELECT 1
          FROM organizaciones_sistemas
          WHERE organizacion_id = NEW.organizacion_id
            AND sistema_id = NEW.sistema_id
            AND habilitado = TRUE
      ) THEN
          RAISE EXCEPTION
              'El sistema % no está habilitado para la organización %',
              NEW.sistema_id, NEW.organizacion_id;
      END IF;
  
      RETURN NEW;
  END;
  $$;
  
  CREATE TRIGGER trg_validar_sistema_modulo
  BEFORE INSERT OR UPDATE ON organizaciones_modulos
  FOR EACH ROW
  EXECUTE FUNCTION validar_sistema_modulo_habilitado();
  ```

  5. Implemente un trigger que impida asignar una plantilla a una etapa PHVA inexistente; compleméntelo con la clave foránea correspondiente.

  ```postgresql
-- La FK fk_org_plantillas_etapa del DDL ya referencia etapas_phva(id) con ON DELETE RESTRICT.
CREATE OR REPLACE FUNCTION validar_etapa_plantilla()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM etapas_phva WHERE id=NEW.etapa_phva_id) THEN
        RAISE EXCEPTION 'La etapa PHVA % no existe', NEW.etapa_phva_id;
    END IF;
    RETURN NEW;
END;
$$;
CREATE TRIGGER trg_validar_etapa_plantilla
BEFORE INSERT OR UPDATE OF etapa_phva_id ON organizaciones_plantillas
FOR EACH ROW EXECUTE FUNCTION validar_etapa_plantilla();

  
  ```

  6. Implemente un trigger que impida cambiar el cargo de una persona por otro perteneciente a una organización diferente.

  ```postgresql
  CREATE OR REPLACE FUNCTION validar_cargo_persona()
  RETURNS TRIGGER
  LANGUAGE plpgsql
  AS $$
  BEGIN
      IF NEW.cargo_id IS NOT NULL AND NOT EXISTS (
          SELECT 1
          FROM cargos
          WHERE id = NEW.cargo_id
            AND organizacion_id = NEW.organizacion_id
      ) THEN
          RAISE EXCEPTION
              'El cargo % no pertenece a la organización %',
              NEW.cargo_id, NEW.organizacion_id;
      END IF;
  
      RETURN NEW;
  END;
  $$;
  
  CREATE TRIGGER trg_validar_cargo_persona
  BEFORE UPDATE ON personas
  FOR EACH ROW
  EXECUTE FUNCTION validar_cargo_persona();
  ```

  7. Implemente un trigger que registre en una tabla de auditoría la creación de una asignación de plantilla, con organización, plantilla y fecha.

  ```postgresql
CREATE OR REPLACE FUNCTION auditar_creacion_asignacion_plantilla()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO auditoria(organizacion_id, entidad, registro_id, accion, datos_nuevos)
    VALUES (NEW.organizacion_id, 'organizaciones_plantillas', NEW.id, 'INSERT',
      jsonb_build_object('plantilla_id', NEW.plantilla_id,
                         'fecha', CURRENT_TIMESTAMP));
    RETURN NEW;
END;
$$;
CREATE TRIGGER trg_auditar_creacion_plantilla
AFTER INSERT ON organizaciones_plantillas
FOR EACH ROW EXECUTE FUNCTION auditar_creacion_asignacion_plantilla();

  
  ```

  8. Implemente un trigger que impida desactivar un sistema de una organización mientras tenga módulos habilitados dependientes.

  ```postgresql
  CREATE OR REPLACE FUNCTION impedir_desactivar_sistema_con_modulos()
  RETURNS TRIGGER
  LANGUAGE plpgsql
  AS $$
  BEGIN
      IF OLD.habilitado = TRUE
         AND NEW.habilitado = FALSE
         AND EXISTS (
             SELECT 1
             FROM organizaciones_modulos
             WHERE organizacion_id = OLD.organizacion_id
               AND sistema_id = OLD.sistema_id
               AND habilitado = TRUE
         ) THEN
          RAISE EXCEPTION
              'No se puede deshabilitar el sistema % de la organización % porque tiene módulos habilitados',
              OLD.sistema_id, OLD.organizacion_id;
      END IF;
  
      RETURN NEW;
  END;
  $$;
  
  CREATE TRIGGER trg_impedir_desactivar_sistema
  BEFORE UPDATE ON organizaciones_sistemas
  FOR EACH ROW
  EXECUTE FUNCTION impedir_desactivar_sistema_con_modulos();
  ```

  9. Implemente un trigger que impida eliminar un cargo que tenga personas asociadas.

  ```postgresql
CREATE OR REPLACE FUNCTION impedir_borrar_cargo_con_personas()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM personas
      WHERE organizacion_id=OLD.organizacion_id AND cargo_id=OLD.id) THEN
        RAISE EXCEPTION 'No se puede eliminar el cargo %: tiene personas asociadas', OLD.nombre;
    END IF;
    RETURN OLD;
END;
$$;
CREATE TRIGGER trg_impedir_borrar_cargo
BEFORE DELETE ON cargos FOR EACH ROW EXECUTE FUNCTION impedir_borrar_cargo_con_personas();

  
  ```

  10. Implemente un trigger que impida eliminar una etapa PHVA mientras tenga plantillas relacionadas.

  ```postgresql
  CREATE OR REPLACE FUNCTION impedir_eliminar_etapa_con_plantillas()
  RETURNS TRIGGER
  LANGUAGE plpgsql
  AS $$
  BEGIN
      IF EXISTS (
          SELECT 1
          FROM organizaciones_plantillas
          WHERE etapa_phva_id = OLD.id
      ) THEN
          RAISE EXCEPTION
              'No se puede eliminar la etapa % porque tiene plantillas relacionadas',
              OLD.nombre;
      END IF;
  
      RETURN OLD;
  END;
  $$;
  
  CREATE TRIGGER trg_impedir_eliminar_etapa
  BEFORE DELETE ON etapas_phva
  FOR EACH ROW
  EXECUTE FUNCTION impedir_eliminar_etapa_con_plantillas();
  ```

  11. Si el porcentaje se almacena, implemente un trigger que impida guardar valores fuera del rango de 0 a 100; compleméntelo con `CHECK`. Si es calculado, explique por qué debe validarse en su cálculo.

  ```postgresql
-- El porcentaje no se almacena en este modelo: se calcula a partir de documentos.
-- NULLIF(denominador, 0) evita dividir por cero; con conteos válidos, finalizados
-- y pendientes no negativos y cuya suma es el total, el porcentaje queda entre 0 y 100.
-- Si se persiste, la columna debe incluir CHECK (porcentaje BETWEEN 0 AND 100).

  
  ```

  12. Implemente un trigger de auditoría para registrar inserciones y eliminaciones de asignaciones de módulos a organizaciones.

  ```postgresql
  CREATE OR REPLACE FUNCTION auditar_asignacion_modulo()
  RETURNS TRIGGER
  LANGUAGE plpgsql
  AS $$
  BEGIN
      IF TG_OP = 'INSERT' THEN
          INSERT INTO auditoria (
              organizacion_id, entidad, registro_id, accion
          )
          VALUES (
              NEW.organizacion_id,
              'organizaciones_modulos',
              NEW.id,
              TG_OP
          );
  
          RETURN NEW;
      ELSE
          INSERT INTO auditoria (
              organizacion_id, entidad, registro_id, accion
          )
          VALUES (
              OLD.organizacion_id,
              'organizaciones_modulos',
              OLD.id,
              TG_OP
          );
  
          RETURN OLD;
      END IF;
  END;
  $$;
  
  CREATE TRIGGER trg_auditar_asignacion_modulo
  AFTER INSERT OR DELETE ON organizaciones_modulos
  FOR EACH ROW
  EXECUTE FUNCTION auditar_asignacion_modulo();
  ```

  13. Implemente un trigger que registre los valores anterior y nuevo del cargo cuando cambie el cargo de una persona.

  ```postgresql
CREATE OR REPLACE FUNCTION auditar_cambio_cargo_persona()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    IF OLD.cargo_id IS DISTINCT FROM NEW.cargo_id THEN
        INSERT INTO auditoria(organizacion_id, entidad, registro_id, accion,
                              datos_anteriores, datos_nuevos)
        VALUES (NEW.organizacion_id, 'personas', NEW.id, 'UPDATE',
          jsonb_build_object('cargo_id', OLD.cargo_id),
          jsonb_build_object('cargo_id', NEW.cargo_id));
    END IF;
    RETURN NEW;
END;
$$;
CREATE TRIGGER trg_auditar_cambio_cargo_persona
AFTER UPDATE OF cargo_id ON personas
FOR EACH ROW EXECUTE FUNCTION auditar_cambio_cargo_persona();

  
  ```

  14. Implemente un trigger que registre fecha y usuario de base de datos al cambiar el estado de una plantilla asignada.

  ```postgresql
  CREATE OR REPLACE FUNCTION auditar_estado_plantilla()
  RETURNS TRIGGER
  LANGUAGE plpgsql
  AS $$
  BEGIN
      IF NEW.estado <> OLD.estado THEN
          INSERT INTO auditoria (
              organizacion_id,
              entidad,
              registro_id,
              accion,
              fecha,
              usuario_bd
          )
          VALUES (
              NEW.organizacion_id,
              'organizaciones_plantillas',
              NEW.id,
              'UPDATE',
              CURRENT_TIMESTAMP,
              CURRENT_USER
          );
      END IF;
  
      RETURN NEW;
  END;
  $$;
  
  CREATE TRIGGER trg_auditar_estado_plantilla
  AFTER UPDATE ON organizaciones_plantillas
  FOR EACH ROW
  EXECUTE FUNCTION auditar_estado_plantilla();
  ```

  15. Implemente un trigger sobre la creación o actualización de bloqueos que impida mantener dos bloqueos activos y no vencidos para el mismo recurso; complemente con una estrategia segura ante concurrencia y explique cómo se tratan los bloqueos vencidos.

  ```postgresql
CREATE OR REPLACE FUNCTION validar_bloqueo_recurso()
RETURNS trigger LANGUAGE plpgsql AS $$
DECLARE v_recurso integer;
BEGIN
    IF NOT NEW.activo THEN RETURN NEW; END IF;
    PERFORM pg_advisory_xact_lock(7283, NEW.recurso_id);
    SELECT id INTO v_recurso FROM recursos_edicion
    WHERE id=NEW.recurso_id AND organizacion_id=NEW.organizacion_id FOR UPDATE;
    IF v_recurso IS NULL THEN RAISE EXCEPTION 'El recurso no pertenece a la organización'; END IF;
    IF NEW.vence_en <= clock_timestamp() THEN RAISE EXCEPTION 'El vencimiento debe ser futuro'; END IF;
    UPDATE bloqueos_edicion SET activo=FALSE,
      liberado_en=GREATEST(clock_timestamp(), created_at)
    WHERE recurso_id=NEW.recurso_id AND activo AND vence_en <= clock_timestamp();
    IF EXISTS (SELECT 1 FROM bloqueos_edicion
      WHERE recurso_id=NEW.recurso_id AND activo AND vence_en > clock_timestamp()
        AND id <> COALESCE(NEW.id, -1)) THEN
        RAISE EXCEPTION 'El recurso ya tiene un bloqueo activo y vigente';
    END IF;
    RETURN NEW;
END;
$$;
CREATE TRIGGER trg_validar_bloqueo_recurso
BEFORE INSERT OR UPDATE OF activo, recurso_id, organizacion_id, vence_en
ON bloqueos_edicion FOR EACH ROW EXECUTE FUNCTION validar_bloqueo_recurso();

  
  ```

  