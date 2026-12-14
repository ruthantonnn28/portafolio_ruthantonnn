# SmartRent — Plataforma inmobiliaria Full Stack

Proyecto académico colaborativo de desarrollo web para la consulta y gestión de propiedades inmobiliarias.

## Arquitectura

```mermaid
flowchart TD
  U[Usuario] --> F[Angular / TypeScript]
  F <-->|API REST / JSON| B[Java / Spring Boot]
  B <-->|Spring Data JPA| D[(PostgreSQL)]
```

## Stack del equipo

Angular 20, TypeScript, Angular Material, RxJS, Java 17, Spring Boot, Maven, PostgreSQL, Spring Data JPA, Spring Security, JWT, Swagger/OpenAPI, Docker, Firebase y Render. La lista describe las tecnologías del proyecto, no un dominio individual de todas ellas.

## Mi participación

- Listado de propiedades, validaciones y correcciones de rutas, tipos y botones.
- Integración de servicios y configuración de la URL del backend.
- Modelamiento de entidades de propiedades, puntos de riesgo y modelos 3D.
- Operaciones CRUD de puntos de riesgo y consultas por ID de conversaciones y favoritos.
- Colaboración en ajustes de roles, seguridad, CORS y configuración de despliegue.

## Evidencias

| Aporte | Pull request |
|---|---|
| Listado de propiedades | [Frontend #2](https://github.com/LuisG1507/Frontend-Grupo-8/pull/2) |
| Validaciones | [Frontend #8](https://github.com/LuisG1507/Frontend-Grupo-8/pull/8) |
| URL del backend | [Frontend #11](https://github.com/LuisG1507/Frontend-Grupo-8/pull/11) |
| Entidades de propiedades | [Backend #2](https://github.com/LuisG1507/Backend-Grupo-8/pull/2) |
| Consultas por ID | [Backend #50](https://github.com/LuisG1507/Backend-Grupo-8/pull/50) |
| Avances de backend y configuración | [Backend #68](https://github.com/LuisG1507/Backend-Grupo-8/pull/68) |

## Código original

- [Frontend](https://github.com/LuisG1507/Frontend-Grupo-8)
- [Backend](https://github.com/LuisG1507/Backend-Grupo-8)

El código pertenece al proyecto colaborativo. Esta página documenta mi participación; no atribuye el trabajo completo a una sola persona. La disponibilidad del despliegue y las capturas están pendientes de verificación.

[Volver al portafolio](../../README.md)
