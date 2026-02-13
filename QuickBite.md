
# Diagrama de clases QuickBite

<img width="1000" height="900" alt="image" src="https://github.com/user-attachments/assets/02e9f2f1-38b5-4d0f-a499-baa40f63715a" />

# 📌 Justificación de las Decisiones de Diseño

## 1️⃣ Separación de Responsabilidades

El modelo divide el sistema en entidades claras: `Usuario`, `Carrito`, `Pedido`, `Pago`, `Producto`, `DetallePedido` e `ItemCarrito`.

Esto permite:

- Alta cohesión  
- Bajo acoplamiento  
- Mayor mantenibilidad  

Se aplica el principio **Single Responsibility Principle (SRP)**.

---

## 2️⃣ Clases Intermedias (DetallePedido e ItemCarrito)

Se usan clases intermedias para modelar la relación entre:

- `Pedido` y `Producto`
- `Carrito` y `Producto`

Estas permiten almacenar cantidad, precio unitario y subtotal, además de resolver correctamente relaciones muchos-a-muchos y conservar el historial de precios.

---

## 3️⃣ Uso de Enumeraciones

Se implementaron `EstadoPedido` y `MetodoPago` como `enum` para:

- Evitar valores inválidos
- Mejorar seguridad del modelo
- Aumentar claridad y control del dominio

---

## 4️⃣ Composición

Existe composición entre:

- `Pedido` y `DetallePedido`
- `Pedido` y `Pago`
- `Usuario` y `Carrito`

Esto garantiza que los objetos dependientes desaparezcan si el objeto principal se elimina, reflejando correctamente el ciclo de vida del sistema.

---

## 5️⃣ Separación entre Carrito y Pedido

El `Carrito` es temporal y editable, mientras que el `Pedido` es una transacción formal y persistente.  
Esta separación mejora la claridad del flujo de negocio.

---

## 6️⃣ Encapsulamiento de Lógica

Las entidades contienen su propia lógica (`calcular_total()`, `validar_stock()`, `procesar_pago()`), aplicando un modelo de dominio rico y evitando código disperso.

---

# 🎯 Conclusión

El diseño prioriza:

- Claridad estructural  
- Correcto modelado del dominio  
- Escalabilidad  
- Aplicación de principios SOLID  
- Alta cohesión y bajo acoplamiento  
