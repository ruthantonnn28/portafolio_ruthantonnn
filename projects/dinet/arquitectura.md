# Arquitectura tecnológica — Dinet

Resumen del modelo editable de Archi revisado para este portafolio. Es una propuesta académica, no una implementación real.

## Vista conceptual

```mermaid
flowchart LR
 A["WMS-D / ERP-POS / TMS-D"] --> B["Integración API y EDI"]
 B --> C["Procesamiento de eventos"]
 C --> D["Data Lakehouse"]
 D --> E["Modelo predictivo"]
 E --> F["Alertas e incidencias"]
 D --> G["Dashboard KPI"]
```

Vista simplificada, no exportación literal del modelo.

| Dominio | Componentes identificados en Archi |
| --- | --- |
| Integración | API Gateway, Transfer Family, Lambda, SQS, Kinesis |
| Datos | S3, Glue, Athena, RDS PostgreSQL |
| Analítica | SageMaker, QuickSight |
| Seguridad y monitoreo | VPC, WAF, IAM, KMS, CloudWatch |
| Continuidad | AWS Backup, alta disponibilidad y recuperación |

## Roadmap

El modelo representa una línea base (AS IS), una transición de integración y gobierno, una transición de analítica predictiva y una arquitectura objetivo (TO BE), junto con brechas, paquetes de trabajo y entregables.

El documento Word recibido contiene las instrucciones del curso, no el informe final. Los aportes individuales y las exportaciones de diagramas deben confirmarse antes de publicarlos.

[Volver al proyecto](README.md)
