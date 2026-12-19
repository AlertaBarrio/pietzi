# PIETZI — Sistema de diseño y experiencia de producto

## 1. Identidad visual aprobada
- Marca: PIETZI. Eslogan: **Un pedido. Múltiples ofertas. Tú decides.**
- Logotipo oficial: usar el recurso original transparente `assets/pietzi-logo-transparent.webp`. No recrear el símbolo con CSS, no recortarlo, no estirarlo y no agregarle fondos grises. Mantener proporción con `object-fit: contain`.
- Barra superior: azul marino profundo `#071A33`, con logotipo oficial completo y campana de notificaciones SVG en blanco.
- Superficie principal: blanco `#FFFFFF`. Separadores y campos en grises muy claros.
- Botón largo de cotización y acciones principales de formulario: grafito `#242A33`, texto blanco.
- Rojo `#D9273B`: reservado para acciones pequeñas y acentos puntuales (por ejemplo, el botón compacto Buscar), no para botones anchos o bloques grandes.
- Estados activos de filtros: navy; no usar pastillas rojas intensas.
- Texto principal: `#172333`; texto secundario: `#6D7887`; bordes: `#E7EBF0`.
- Dirección artística: premium automotive technology, fotografía realista/cinematográfica, contraste limpio, tipografía legible y animación sobria.

## 2. Jerarquía de Inicio
La página debe sentirse como una red social automotriz profesional, pero la búsqueda y venta de repuestos siguen siendo el centro comercial:
1. Cabecera navy con logotipo oficial y campana.
2. Buscador protagonista: “¿Qué repuesto buscas?” y acción compacta Buscar.
3. Acción ancha “Cotización en vivo”, en grafito.
4. Categorías de repuestos representadas por fotografías, no iconos: Motor, Frenos, Suspensión, Transmisión, Eléctrico, Accesorios, Lubricantes y filtros, Aire acondicionado, etc.
5. **Destacados**: carrusel horizontal desplazable de tarjetas compactas, con filtros Para ti, Ofertas, Consejos y Talleres. En móvil el tamaño de referencia es 142 × 178 px; no convertirlo en una cuadrícula de tarjetas altas.
6. Comunidad PIETZI: publicaciones, reacciones, comentarios, compartir y guardar.
7. Comparador, Mi Garaje, Favoritos y Tiendas como módulos accesibles.
8. El contenido orgánico y patrocinado debe distinguirse con claridad. Las promociones de pago dependen del plan y de la configuración editorial del panel administrativo.

## 3. Navegación móvil
Orden fijo:
1. Inicio
2. Cotizar
3. Comparar
4. Favoritos
5. Mi Garaje

Mi Garaje va al extremo derecho y utiliza icono de automóvil. Notificaciones usan campana, nunca trébol. Los destinos y acciones deben ser funcionales; no añadir pestañas de relleno.

## 4. Marketplace y cotización multi-oferta
Modelo inspirado en Uber / inDrive, adaptado a repuestos:
1. El usuario escribe qué repuesto necesita o abre Cotización en vivo.
2. Solo perfiles registrados y verificados pueden emitir solicitudes en vivo.
3. El usuario selecciona uno de sus vehículos guardados en Mi Garaje. Los datos técnicos se toman del perfil del vehículo; no se vuelven a pedir manualmente en el formulario.
4. La ciudad del perfil aparece seleccionada por defecto, pero el usuario puede elegir otra ciudad.
5. El usuario indica repuesto, OEM opcional, condición aceptada, detalles/fotografías y modalidad de entrega.
6. El backend distribuye la solicitud a tiendas pertinentes según categoría, compatibilidad, cobertura geográfica y disponibilidad.
7. Cada tienda responde con su propia oferta. El comprador compara precio, marca, condición, compatibilidad y nivel de verificación, disponibilidad/actualización, garantía, ubicación, entrega y reputación.
8. El comprador elige la oferta que más le conviene. Elegir una oferta no debe confirmar pago o entrega si esos servicios aún no están implementados.

## 5. Tiendas, inventario y administración
- Cada comercio tiene perfil de tienda y herramientas para cargar y mantener su inventario.
- Separar catálogo maestro de piezas e inventario particular de cada vendedor.
- El panel administrativo controla usuarios, tiendas, categorías, publicaciones, moderación, videos, destacados, campañas y permisos por plan o convenio privado.
- La visibilidad de publicaciones y Reels promocionales depende de plan contratado o autorización administrativa.
- No permitir que un comercio publique contenido promocional fuera de los permisos de su plan.
- Los datos de demostración no deben presentarse como comercios, inventario, ventas o usuarios reales.

## 6. Seguridad y privacidad
- El backend valida autenticación, verificación, roles y permisos.
- No divulgar VIN completo ni número de motor a las tiendas. Compartir solo lo necesario para verificar compatibilidad y únicamente según política autorizada.
- No inventar stock, compatibilidades, garantías, verificaciones ni precios.
- Diferenciar compatibilidad verificada, declarada por vendedor y pendiente de confirmar.
- No usar contadores o urgencia artificial.

## 7. Estado real del prototipo publicado
El repositorio contiene un prototipo front-end responsive. El flujo visual de cotización, las ofertas de ejemplo, las notificaciones de muestra y las interacciones locales son demostrativas. **Todavía no está conectado** a Firebase/Auth, inventarios reales, distribución de solicitudes, notificaciones push, pagos, ni panel administrativo operativo. No presentar estas funciones como activas hasta implementarlas y probarlas de extremo a extremo.

## 8. Próximas fases de ingeniería
1. Arquitectura y modelo de datos: usuarios, verificación, vehículos, catálogo maestro, tiendas, inventario, solicitudes, distribución, ofertas, órdenes y comisiones.
2. Auth y perfiles; registro de vehículos y privacidad de VIN.
3. Catálogo e inventarios; búsqueda y compatibilidad.
4. Enrutamiento de solicitudes y notificaciones en tiempo real.
5. Recepción, comparación y selección de ofertas.
6. Panel administrativo con planes, convenios, permisos editoriales y moderación.
7. Feed social, perfiles, seguidores, reacciones y comentarios.
8. Videos/Reels con almacenamiento, transcodificación, reproductor y analítica.
9. Pruebas de seguridad, accesibilidad, rendimiento y flujos completos antes de lanzamiento.

## 9. Criterio de aceptación visual
No aprobar una pantalla por el simple hecho de cargar. Verificar en móvil y escritorio: logo completo, jerarquía clara, legibilidad, tamaños reales, carruseles desplazables, imágenes cargadas, botones correctos, navegación y estados de interacción. Revisar la página publicada después de cada despliegue; no asumir que un commit equivale a una validación visual.
