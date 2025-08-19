## Objetivo:
Implementar el método de pago con MercadoPago en la app Android, ya que anteriormente solo se mostraba un mensaje indicando al usuario que debía ir a la web.

## Issue:
**Título:** Implementar método de pago con MercadoPago en Android

**Problema detectado:**
- No se podía completar la compra desde la app.
- La redirección a la web desde Android rompía la vista en el emulador.

**Solución implementada:**
- Flujo de pago implementado dentro de la app:
  - Conexión con backend Django mediante Retrofit.
  - Creación de orden y obtención de la URL de pago de MercadoPago.
  - Apertura de la URL en `PaymentWebViewActivity`.
  - Retorno a la app mostrando la pantalla de pago exitoso.

Estado: Completado  
Asignado a: Estela Margarita Bravo