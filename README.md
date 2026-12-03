# DL PRECIO JUSTO · Vende al precio que es

App de **DL COMPANY -TECHNOLOGY-** para que emprendedores y negocios (comidas, postres, artesanías, belleza…) sepan cuánto les cuesta de verdad lo que hacen y a cuánto venderlo para ganar.

**Enlace:** https://dl-company-technology.github.io/DL-Precio-Justo/

## Qué hace
- **Insumos:** lo que se compra con su cantidad y precio (g, kg, libra de 500 g, arroba, ml, litro, galón, unidad, docena, ciento). Calcula el costo por kilo, litro o unidad. Al cambiar un precio, **todos los productos se recalculan** y avisa si alguno queda ganando poco.
- **Productos:** cuántos salen de una tanda, ingredientes con cantidad (acepta decimales con punto o coma), minutos de trabajo (a un valor por hora), gas/luz/otros por tanda, empaque por unidad y comisión % (datáfono, apps de domicilios). Muestra el desglose por unidad, el **costo real**, el **precio sugerido** según la ganancia deseada (barra de 10 % a 80 %, redondeado a $50/$100/$500/$1.000) y, si se escribe el precio actual, si **gana bien, poco o pierde** (🟢 ≥30 %, 🟡 15–30 %, 🔴 <15 %, ⛔ pérdida). Duplicar producto. Ejemplo de empanadas para empezar.
- **Meta:** ganancia deseada al mes, días de trabajo y gastos fijos (arriendo, servicios…). Dice cuántos vender al día de cada producto y, con PRO, un **plan de ventas** mezclando productos con barra de avance hacia la meta.
- **Inicio:** ganancia promedio, alertas de productos con precio bajo o en pérdida, botones rápidos.
- **Más:** nombre, valor de la hora, ganancia por defecto, redondeo, copia en archivo y restaurar, tema claro/oscuro, soporte.
- Todo queda en el celular y funciona sin internet (PWA instalable). Sin cuenta.

## Planes
- **Gratis:** hasta 3 productos y 15 insumos.
- **PRO:** pago único de $20.000 COP o US$7: productos e insumos ilimitados, plan de ventas, lista de precios y ficha de costos para compartir por WhatsApp; código para hasta 3 celulares.

## Nube (Supabase, proyecto de DL COMANDA PRO)
Solo para los códigos PRO y las visitas: tablas `precio_codigos` y `precio_fallos`; funciones `precio_canjear`, `precio_verificar`, `precio_generar`, `precio_codigos_lista`, `precio_nota`, `precio_liberar`, `precio_desactivar`, `precio_admin_pro`, `precio_admin_resumen`; visitas con `p_app = 'precio'`. `pago_tarjeta_registrar` ya acepta `precio`.

## Panel de administrador
5 toques al logo de la app (encabezado) o al de DL COMPANY (pie), con `?admin`, o el botón 🛠️ que aparece en el celular del dueño. Ingreso con correo y contraseña de DL COMPANY: resumen de ventas, códigos (generar y enviar por WhatsApp) y visitas.

## ARIA
Cargada con `DL_CHAT_APP = "precio"`, con planes y respuestas propias en la configuración de ARIA.

## Pendiente
- Crear el producto "DL PRECIO JUSTO PRO" (US$7) en Dodo Payments, pegar el enlace en `CFG.DODO_LINK` y su id en la función de pagos.
- Publicarla en Play Store (empaquetar la PWA como app Android con TWA/Bubblewrap).

## Publicar cambios
Sube la versión de `CACHE` en `sw.js` cada vez que cambies la app.
