# Modelo de dominio

Este modelo es conceptual. Permite reconocer objetos, límites de consistencia y responsabilidades antes de diseñar métodos o detalles de implementación.

## Operaciones principales

1. Buscar un producto por su código de barras.
2. Agregar un producto a la despensa.
3. Registrar el consumo de una cantidad.
4. Consultar productos próximos a vencer.
5. Actualizar las preferencias alimentarias del usuario.
6. Evaluar la compatibilidad de un producto con esas preferencias.

## Diagrama conceptual de clases

Cada bloque Mermaid representa el límite visual de un Aggregate. Las relaciones y multiplicidades se muestran únicamente entre objetos del dominio.

### Aggregate Pantry

```mermaid
classDiagram
direction LR

class Pantry {
  <<AggregateRoot>>
  +Guid Id
  +Guid OwnerId
}
class PantryItem {
  <<Entity>>
  +Guid Id
  +Date ExpirationDate
  +bool IsActive
}
class Quantity {
  <<ValueObject>>
  +decimal Value
  +string Unit
}
class ProductReference {
  <<ValueObject>>
  +string Barcode
  +string Name
}

Pantry "1" *-- "0..*" PantryItem : contiene
PantryItem "1" *-- "1" Quantity : cantidad
PantryItem "1" *-- "1" ProductReference : producto
```

### Aggregate UserProfile

```mermaid
classDiagram
direction LR

class UserProfile {
  <<AggregateRoot>>
  +Guid Id
  +Guid UserId
}
class DietaryPreference {
  <<ValueObject>>
  +string Code
}

UserProfile "1" *-- "0..*" DietaryPreference : preferencias
```

### Servicios y repositorios

```mermaid
classDiagram
direction LR

class PantryAppService {
  <<ApplicationService>>
}
class UserProfileAppService {
  <<ApplicationService>>
}
class DietaryCompatibilityService {
  <<DomainService>>
}
class PantryRepository {
  <<Repository>>
}
class UserProfileRepository {
  <<Repository>>
}
```

La fuente Mermaid de los tres bloques está incluida en esta página y constituye la versión editable del diagrama conceptual.

### Decisión sobre el Domain Service

`DietaryCompatibilityService` se justifica porque evalúa una regla que combina las preferencias de un perfil con la información de un producto. Esa responsabilidad no pertenece naturalmente a una sola Entity o Aggregate Root.

Los Application Services, el Domain Service y los repositorios aparecen sin atributos, métodos ni flechas de dependencia porque en este TP sólo interesa reconocer su existencia conceptual.

## Invariantes iniciales

- Una despensa tiene un único propietario y sólo ese usuario puede modificarla.
- La cantidad disponible de un ítem nunca puede ser negativa.
- Una misma despensa no puede tener dos ítems activos con igual producto y fecha de vencimiento.
- Un `PantryItem` pertenece a una sola despensa.
- Un perfil no puede contener dos preferencias alimentarias con el mismo código.
- Después de cada operación válida, todos los objetos del Aggregate deben continuar cumpliendo estas reglas.

