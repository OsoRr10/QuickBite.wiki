# Implementación del Patrón Creacional

## 1. Descripción General

En el módulo de procesamiento de pedidos se implementó el **Patrón Creacional Builder** para encapsular la construcción de objetos complejos del tipo `Order`.

La creación de un pedido no consiste únicamente en instanciar un objeto, sino que implica:

- Validar usuario
- Validar stock disponible
- Crear la entidad `Order`
- Crear múltiples `OrderItem`
- Actualizar inventario
- Ejecutar notificación

Para evitar que esta lógica estuviera en la Vista, se implementó una arquitectura en capas compuesta por:

- Vista (Presentation Layer)
- Servicio (Application Layer)
- Builder (Domain Layer)

---

## 2. Diagrama de Interacción

La interacción entre los componentes es la siguiente:

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/d88c8477-c736-40ae-a597-f7cc45a5ba73" />


---

## 3. Flujo de Interacción

1. La **Vista** recibe la solicitud HTTP.
2. La Vista delega la lógica de negocio al **OrderService**.
3. El Servicio instancia el **OrderBuilder**.
4. El Builder valida los datos y construye el objeto `Order`.
5. El Builder crea los objetos `OrderItem` asociados.
6. El objeto `Order` es retornado al Servicio.
7. El Servicio ejecuta la notificación correspondiente.

---

## 4. Responsabilidades de Cada Componente

### Vista (CreateOrderView)

- Recibe la petición HTTP.
- Extrae datos del request.
- Invoca el servicio.
- No contiene lógica de negocio.

### OrderService

- Orquesta el flujo de creación del pedido.
- Instancia el Builder.
- Ejecuta notificación.
- Mantiene la lógica fuera de la Vista.

### OrderBuilder (Patrón Creacional)

- Construye el objeto `Order`.
- Valida reglas de negocio.
- Crea objetos asociados (`OrderItem`).
- Actualiza inventario.
- Garantiza consistencia antes de persistir.

---

## 5. Justificación del Uso del Patrón Builder

Se eligió el patrón Builder porque:

- La construcción del objeto `Order` es compleja.
- Requiere múltiples validaciones.
- Involucra la creación de objetos dependientes.
- Permite una construcción paso a paso.
- Reduce el acoplamiento entre la Vista y el Modelo.

Este enfoque mejora:

- Mantenibilidad
- Escalabilidad
- Separación de responsabilidades
- Testabilidad

---

## 6. Beneficios Obtenidos

- La Vista queda limpia y ligera.
- La lógica de negocio se centraliza.
- La creación del pedido es controlada y validada.
- Se cumple el principio de Responsabilidad Única (SRP).
- El sistema es extensible para futuras reglas (descuentos, impuestos, cupones).

