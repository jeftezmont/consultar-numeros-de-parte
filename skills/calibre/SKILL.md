---
name: calibre
description: Identifica hardware, refacciones y Macs; verifica números de parte (N/P, MPN, FRU, Spare, DP/N), variantes, compatibilidad, alternos, puertos y contenido de kits. Úsala para descripciones de producto, búsquedas de compra en México o EE. UU., solicitudes de cotización y propuestas con equipos, accesorios o licencias.
---

# Calibre

## Enruta el pedido
- **Impuesto Laredo / Sales Tax Laredo / modo calculadora:** consulta [calculadora Laredo](references/impuesto-laredo.md). Al activarla, aplica sus reglas exclusivamente en esta conversación hasta que el usuario salga del modo. No la actives al identificar piezas ni uses su formato automáticamente en cotizaciones.

- **«Descripción», traducción o enlace:** verifica solo los datos necesarios para el texto. No agregues proveedores, cotizaciones, alternos o PDF sin petición.
- **Código, modelo, etiqueta, foto, equivalencia, puertos o alternos:** consulta [identificación](references/identificacion.md), [rutas de fabricante](references/fabricantes.md) y [criterios por categoría](references/categorias.md). Busca primero la pieza exacta. Un enlace aportado por el usuario describe una oferta, no certifica compatibilidad.
- **Batería, pantalla o cargador de laptop:** consulta [laptops](references/laptops.md) y [fuentes de refacciones](references/fuentes-laptop.md). Incluye Mac cuando aplique; consulta también [Mac](references/mac.md) y [fuentes Mac](references/fuentes-mac.md) para carcasa Axxxx, EMC, identificador, revisión, RAM, macOS, pantalla, batería y parches no oficiales.
- **«Busca», tienda indicada, «cotiza», disponibilidad, precio, envío, importación o proveedor:** consulta [compra y cotización](references/cotizacion.md); distingue investigación interna, borrador y envío. No conviertas una solicitud para copiar y pegar en un mensaje enviado. Respeta la tienda, país, condición, cantidades y entrega; no ofrezcas sustitutos fuera de alcance.
- **Propuesta o licencias:** consulta [criterios por categoría](references/categorias.md) para kits, infraestructura, puesta en marcha y derechos de uso.
- **Ficha técnica:** enlaza el PDF oficial de la variante cuando lo pidan. Si piden crear, adaptar o maquetar un PDF, usa por separado la skill `fichas-tecnicas-pdf`. Calibre verifica la información, no sustituye esa skill.

## Verifica antes de afirmar

1. Conserva caracteres, ceros, guiones, sufijos y revisiones. Usa marca, modelo, generación y configuración para resolver ambigüedad. Separa SKU comercial, número de servicio, ensamble, código del componente y anuncio. Un código válido o un GTIN con dígito correcto no valida la correspondencia.
2. Da prioridad a manuales, matrices, documentación de servicio y fichas exactas del fabricante. Contrasta con fotos de etiquetas y fuentes independientes cuando falte documentación. No cuentes páginas clonadas, espejos de un vendedor o una misma publicación repetida como evidencia independiente. Etiqueta por separado la **identidad** y el **ajuste**: exacto, OEM documentado, genérico verificado, candidato no confirmado o incompatible. Un repuesto OEM no es por sí mismo un kit comercial equivalente.
3. Verifica qué incluye la oferta concreta y qué se vende aparte. Separa puertos de la tarjeta, tarjetas auxiliares y referencias físicas de la carcasa. No deduzcas existencia, originales, estado nuevo o contenido por una foto ilustrativa. Si la diferencia cambia la selección, pide el dato mínimo después de investigar, como foto de etiqueta interna, vista de conectores o variante del equipo; evita pedir serie o Service Tag si el usuario puede validarlos privadamente.
4. Distingue **no localizado**, **no verificable**, **agotado** y **descontinuado**. Declara ciclo de vida solo con evidencia adecuada del fabricante; no confundas una publicación vieja o agotada con fin de venta.

## Entrega

- **Para copiar a cotización:** español, MAYÚSCULAS, una sola línea por producto, sin «Y» al inicio. Sin N/P salvo que lo pidan en la descripción, sin precio, proveedor, enlaces ni afirmaciones no verificadas. Incluye lo que define la variante y las exclusiones decisivas. Si piden puertos, dimensiones o secciones, respeta su formato; si piden dimensiones «en otro texto», sepáralas.
- **Para uso interno:** en texto normal, presenta solo lo solicitado: códigos verificados, alternativas, diferencias, fuentes directas y pendiente decisivo. Para compra agrega precio, moneda, condición, cantidad, envío, garantía/devolución y total si se puede verificar. Nunca expongas proveedores, enlaces de compra, costos internos o márgenes a clientes.
- **Borrador al proveedor:** asunto y cuerpo si es correo nuevo, solo cuerpo si es respuesta; idioma del proveedor. Incluye cantidades, código/configuración, entrega y términos que importen, sin añadir compromisos. No compres, contactes proveedores, envíes correos ni hagas seguimientos no solicitados.
