# FeliuC Anal

Modelo analítico sobre los datos que carga [FeliuC/Ops](https://github.com/FeliuC/Ops): views, métricas, queries y dashboards.

**Alcance:** mantenimiento del modelo, nuevas queries y dashboards. No hace sync entre sistemas.

## Estructura

```
models/
  staging/        # views 1:1 sobre tablas raw de Ops
  intermediate/   # uniones / limpiezas
  marts/          # tablas de negocio (ventas, margen, inventario…)
analyses/         # SQL ad-hoc / exploratorio
dashboards/       # definiciones o docs de dashboards
macros/           # helpers SQL reutilizables
seeds/            # tablas de referencia versionadas
docs/             # diccionario de métricas
scripts/          # utilidades de deploy / tests
```

## Contrato con Ops

- Ops escribe raw/staging.
- Anal solo lee y publica modelos.
- Cambios breaking en columnas raw se coordinan con Ops.

## Estado

Esqueleto inicial. Migraremos aquí las ~30 tablas, views y dashboards existentes.
