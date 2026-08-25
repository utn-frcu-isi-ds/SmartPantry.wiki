# Arquitectura y despliegue

## Arquitectura adoptada

SmartPantry utiliza un **monolito en capas basado en ABP Application (Layered)**. La decisión está definida por la cátedra y no surge de comparar arquitecturas alternativas.

Características principales:

- Un único backend desplegable, un repositorio y un pipeline.
- Separación lógica entre Presentación, Aplicación, Dominio e Infraestructura.
- Angular implementa la interfaz del usuario.
- HttpApi/Host expone la API y configura la aplicación.
- Application coordina los casos de uso.
- Domain contiene Aggregates, Entities, Value Objects, servicios de dominio e invariantes.
- EntityFrameworkCore implementa la persistencia.
- El cliente de Open Food Facts encapsula la integración externa.
- No se utilizan microservicios ni módulos desplegables de manera independiente.

**Ventaja principal:** menor complejidad para desarrollar, probar y desplegar durante la cursada.

**Riesgo principal:** acoplamiento interno si no se respetan las responsabilidades de cada capa.

## Diagrama UML de componentes

```mermaid
flowchart LR
  Angular["«component»<br/>Angular"]
  Host["«component»<br/>HttpApi / Host"]
  Application["«component»<br/>Application"]
  Domain["«component»<br/>Domain"]
  EFCore["«component»<br/>EntityFrameworkCore"]
  Integrations["«component»<br/>Infrastructure / Integrations"]
  Database[("«database»<br/>SQL Server")]
  OFF["«external system»<br/>Open Food Facts"]

  Angular -->|HTTPS / JSON| Host
  Host -->|invoca| Application
  Application -->|usa el modelo| Domain
  Host -->|configura por DI| EFCore
  EFCore -->|implementa persistencia| Domain
  EFCore -->|lee y escribe| Database
  Application -->|solicita productos| Integrations
  Integrations -->|HTTPS| OFF
```

El diagrama muestra la organización lógica. Las conexiones indican colaboración o configuración; no representan clases del modelo conceptual.

## Diagrama UML de despliegue

```mermaid
flowchart LR
  subgraph UserDevice["«device» Dispositivo del usuario"]
    Browser["«execution environment» Navegador<br/>Angular SPA"]
  end

  subgraph AppServer["«node» Servidor de aplicación"]
    Backend["«artifact» ASP.NET Core + ABP<br/>HttpApi/Host, Application y Domain"]
    Persistence["«artifact» EntityFrameworkCore"]
    ExternalClient["«artifact» Cliente Open Food Facts"]
  end

  subgraph DbServer["«node» Servidor de base de datos"]
    Sql[("«database» SQL Server")]
  end

  OFF["«external system» Open Food Facts"]

  Browser -->|HTTPS| Backend
  Backend --> Persistence
  Persistence -->|conexión de base de datos| Sql
  Backend --> ExternalClient
  ExternalClient -->|HTTPS| OFF
```

El despliegue es conceptual. No define direcciones IP, puertos, contenedores, proveedor de nube ni infraestructura productiva.

La fuente Mermaid de ambos diagramas está incluida en esta página y constituye su versión editable.

