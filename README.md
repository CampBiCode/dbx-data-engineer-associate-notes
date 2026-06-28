# dbx-data-engineer-associate-notes

Notas de estudio para la certificacion **Databricks Certified Data Engineer Associate**.

## Como usar estas notas

Las notas estan escritas en formato Markdown con enlaces internos entre archivos (formato `[[nombre-de-nota]]`). Para navegar correctamente entre ellas se debe usar **[Obsidian](https://obsidian.md/)**.

### Pasos para abrir el vault en Obsidian

1. Descarga e instala [Obsidian](https://obsidian.md/) si aun no lo tienes.
2. Abre Obsidian y selecciona **Open folder as vault**.
3. Navega hasta la raiz de este repositorio: `dbx-data-engineer-associate-notes`.
4. Confirma la apertura. Obsidian reconocera automaticamente todos los archivos Markdown.
5. Comienza por el archivo `Databricks/Databricks index.md` para ver el indice general de temas.

> **Nota:** No abras solo la subcarpeta `Databricks/`; abre la raiz del repositorio para que Obsidian resuelva correctamente todos los enlaces internos y las imagenes de la carpeta `Images/`.

## Estructura de las notas

```
Databricks/
├── Databricks index.md                  <- Punto de entrada principal
├── Databricks architecture.md
├── Databricks data lakehouse.md
├── Databricks magic commands and utilities.md
│
├── CI-CD/
│   └── Declarative automation bundles.md
├── Data governance/
│   ├── access controls, constraints, delta sharing
│   ├── identities, permissions, quality, system tables
│   └── PII / PHI / Encryption and privacy
├── Data processing/
│   ├── Spark SQL (read, write, views, UDFs, functions, JSON, metadata)
│   └── Python (read, write, profiling, run SQL)
├── Delta lake/
│   ├── Introduction, transaction log
│   ├── COPY INTO and MERGE, insert overwrite, partitioning
│   ├── Compaction, OPTIMIZE, Z-Order, VACUUM
│   └── Table properties
├── Lakehouse/
│   └── Lakehouse federation
├── Lakeflow jobs/
│   └── Introduction, task values
├── Spark declarative pipelines (SDP)/
│   ├── Introduction, architecture, expectations
│   ├── Materialized views, compute config
│   ├── Apply Changes API, multi-catalog/schema
├── Spark structured streaming/
│   ├── Introduction, checkpointing
│   ├── Auto Loader (introduction, pipeline)
│   └── Create a streaming pipeline
├── SQL Warehouse/
│   ├── Introduction, caching, parameters, snippets
└── Unity Catalog/
    ├── Architecture, catalogs, schemas, volumes
    ├── External locations, bindings
    ├── Lakehouse monitoring
    └── Configure connections to external data systems
```

## Tecnologias cubiertas

- **Delta Lake** — formato de tabla transaccional sobre el lakehouse
- **Unity Catalog** — gobernanza y control de acceso unificado
- **Spark SQL y PySpark** — procesamiento de datos a escala
- **Spark Structured Streaming y Auto Loader** — ingesta de datos en tiempo real
- **Spark Declarative Pipelines (SDP)** — pipelines declarativos (antes DLT)
- **Lakeflow Jobs** — orquestacion de flujos de trabajo
- **Databricks SQL Warehouse** — motor de consultas SQL
- **CI/CD con Asset Bundles** — automatizacion y despliegue declarativo
