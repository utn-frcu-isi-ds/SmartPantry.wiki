# SmartPantry

SmartPantry es la aplicación integradora de la cátedra Desarrollo de Software 2026. Su objetivo es ayudar a una persona a registrar los productos de su despensa, conocer las cantidades disponibles y anticipar vencimientos. La información de productos puede consultarse en Open Food Facts.

## Documentación del TP03

- [[Modelo de dominio]]
- [[Arquitectura y despliegue]]

## Arquitectura adoptada

El proyecto utiliza un **monolito en capas basado en ABP Application (Layered)**. El backend se despliega como una única unidad y separa responsabilidades entre Presentación, Aplicación, Dominio e Infraestructura.

Esta decisión reduce la complejidad de desarrollo, pruebas y despliegue durante la cursada. Su principal riesgo es el acoplamiento interno si las capas mezclan responsabilidades.

## Alcance de esta documentación

La Wiki contiene tres vistas complementarias:

1. El diagrama conceptual de clases muestra qué objetos y responsabilidades existen.
2. El diagrama de componentes muestra cómo se organiza lógicamente la solución.
3. El diagrama de despliegue muestra dónde se ejecuta cada parte.

Los diagramas son conceptuales y se actualizarán a medida que el equipo obtenga nuevo conocimiento del dominio.
