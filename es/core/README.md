# core — Estándares de Backend

> Estándares para servicios backend: APIs, workers, jobs ETL, cualquier cosa que corra del lado del servidor y toque una base de datos, una frontera HTTP, o datos de usuario.

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable

## Qué cubre este track

Estás construyendo un servicio que:

- Expone endpoints HTTP (REST, RPC) o jobs en background.
- Lee y escribe en una base de datos.
- Maneja autenticación, autorización y datos de usuario.
- Necesita ser desplegable, debuggeable, y sobrevivir a la rotación de devs.

Si eso eres tú, este track es para ti. Los ejemplos por defecto son Node.js + Express + Sequelize + Postgres porque ese es el stack en el que las reglas se probaron, pero cada regla generaliza.

## Qué NO cubre este track

- **Código frontend** → ver [`../client/`](../client/).
- **Infraestructura como código** (Terraform, manifiestos de Kubernetes) — fuera de alcance para v1.
- **Pipelines de entrenamiento ML** — forma totalmente diferente.

## Índice

| #  | Estándar | Estado | Qué responde |
|----|----------|--------|--------------|
| 01 | [Estructura del Proyecto](./01-project-structure.md) | Estable | ¿Dónde vive cada tipo de código? ¿Qué carpetas pueden importar de cuáles? |
| 02 | [Estilo de Código](./02-code-style.md) | Estable | ¿Cómo nombro las cosas? ¿Qué va en qué orden dentro de un archivo? |
| 03 | [Capa de Datos](./03-data-layer.md) | Estable | ¿Cómo modelo la base de datos? ¿Cómo consulto seguro? |
| 04 | [Contrato de API](./04-api-contract.md) | Estable | ¿Qué forma toman mis respuestas? ¿Cómo versiono endpoints? |
| 05 | [Seguridad](./05-security.md) | Estable | ¿Qué redacto? ¿Cómo guardo secretos? ¿Cómo funcionan los tokens? |
| 06 | [Operaciones](./06-operations.md) | Estable | ¿Cómo despliego, logueo, hago backup, y recupero? |
| 07 | [Git y Docs](./07-git-and-docs.md) | Estable | ¿Cómo es un buen commit? ¿Dónde viven las decisiones? |

## Checklist de adopción

Tu proyecto cumple `core` cuando:

- [ ] La estructura de carpetas matchea `01`.
- [ ] El nombrado y forma de archivos matchean `02`.
- [ ] El acceso a base de datos pasa por la capa descrita en `03`.
- [ ] Cada endpoint devuelve una de las formas en `04`.
- [ ] Secretos, tokens y PII se manejan según `05`.
- [ ] Puedes responder "¿cómo despliego esto?" y "¿cómo restauro un backup?" según `06`.
- [ ] Commits y registros de decisión siguen `07`.

Tienes derecho a excepciones, pero cada una necesita una nota de un párrafo en `docs/decisions/`.

## Por qué existen estas reglas

Cada regla `[RIGID]` está acá porque alguien fue mordido por su ausencia. No agregamos reglas especulativamente. Si lees una y piensas "esto es exagerado", el doc usualmente explica el bug que previene en la sección **Excepciones**.

## Cómo extender

¿Encontraste un estándar faltante? Abre un PR agregando `08-algo.md` con la misma forma:

```
# 08. <Título>

Versión: 0.1.0
Última actualización: <fecha>
Estado: Borrador
Aplica a: <alcance>

## Propósito
## El estándar
## Ejemplos
## Excepciones
## Chequeo rápido
```

Márcalo `Borrador` hasta que al menos dos proyectos lo hayan usado en producción por un mes.
