# PIETZI — Dirección visual y flujo de cotizaciones

## Decisión de experiencia aprobada
- El Inicio usa fondo claro y jerarquía de red social automotriz.
- Se conservan el lenguaje fotográfico automotriz, los módulos visuales y la navegación de Inicio, Videos, Repuestos, Comunidad y Mi Garaje.
- Los espacios de contenido pueden usar fotografía cinematográfica; las experiencias de compra, formularios, catálogo, Garaje y comparación permanecen claras y funcionales.
- Identidad: negro #08090D, azul #10294D, rojo #E50920, plata #BFC4CC, blanco #FFFFFF.
- El logotipo oficial debe incorporarse desde su archivo original cuando esté disponible. No redibujarlo ni sustituirlo por una marca CSS en producción.

## Flujo principal: solicitud de repuesto con múltiples ofertas
Inspirado en el modelo de solicitudes y propuestas de Uber / inDrive, adaptado a repuestos:
1. El comprador selecciona un vehículo de Mi Garaje (opcional cuando corresponda), describe el repuesto, añade OEM, fotos, condición aceptada y zona de entrega.
2. El backend enruta la solicitud a vendedores pertinentes por categoría, compatibilidad, ubicación y disponibilidad.
3. Los vendedores reciben notificaciones y responden con ofertas individuales.
4. El comprador compara precio, marca, condición, compatibilidad y su nivel de verificación, disponibilidad y fecha de actualización, garantía ofrecida, ubicación, entrega y reputación.
5. El comprador selecciona la oferta que prefiere. La selección no debe confirmar automáticamente pago ni entrega si esos servicios aún no están implementados.

## Principios obligatorios
- No inventar stock, compatibilidad, garantías, verificaciones, precios ni actividad real.
- Diferenciar compatibilidad verificada, declarada por vendedor y pendiente de confirmar.
- No compartir VIN completo ni número de motor con vendedores sin autorización expresa.
- No usar contadores o urgencia artificial.
- Los ejemplos del prototipo deben identificarse como ilustrativos.
- Notificaciones, enrutamiento, ofertas en tiempo real, autenticación, carga de fotos y persistencia requieren backend; el prototipo HTML no los implementa.

## Estado de esta entrega
Prototipo front-end responsive en `index.html`, con demostración navegable del formulario de solicitud, pantalla comparativa de ofertas y selección ilustrativa. No está conectado a inventarios ni envía solicitudes reales.

## Próximos pasos de ingeniería
1. Definir esquema de solicitudes, destinatarios, ofertas y estados.
2. Implementar reglas de enrutamiento con filtros de categoría, compatibilidad y cobertura geográfica.
3. Implementar notificaciones push / in-app y suscripciones a cambios de ofertas.
4. Añadir estados de solicitud: borrador, enviada, distribuida, con ofertas, seleccionada, cerrada, expirada o cancelada.
5. Implementar permisos backend y privacidad de identificadores del vehículo.
6. Validar el flujo completo con tiendas piloto en Honduras.
