# Calibre

> La versión mantenida de Calibre vive en [jeftezmont/calibre](https://github.com/jeftezmont/calibre). Este repositorio conserva la versión anterior.

Skill para identificar hardware, comprobar compatibilidad y preparar cotizaciones. Reúne **Atlas de Refacciones**, **Atlas Repuestos** y **Atlas Mac**. El nombre anterior de la skill unificada era Workbench.

## Qué abarca

| Módulo | Qué resuelve |
| --- | --- |
| Números de parte | N/P, MPN, FRU, Spare, DP/N, SKU y revisiones; diferencia pieza, ensamble y kit. |
| Refacciones y alternos | Baterías, pantallas, cargadores, palmrests, tarjetas, puertos, impresoras, almacenamiento, servidores y accesorios. Distingue repuestos exactos, variantes OEM, genéricos verificados y candidatos. |
| Mac | Axxxx, EMC, identificador y año; RAM oficial y comprobada, macOS original/máximo, pantalla, batería y parches no oficiales. |
| Cotización y compra | Descripción para cliente en español, mayúsculas y una línea; investigación interna de ofertas, cantidades, entrega, condición, garantía y costo. |
| Propuestas y licencias | Separa equipos, accesorios, derechos de uso, puesta en marcha y exclusiones. |
| Impuesto Laredo | Modo de conversación para Sales Tax fijo de 8.25% en USD; admite operaciones, importes separados y Markdown. |

La [skill de fichas técnicas PDF](https://github.com/jeftezmont/fichas-tecnicas-pdf) permanece aparte. Calibre puede localizar documentación oficial, pero no reemplaza el creador de fichas.

## Flujo

```mermaid
flowchart TD
    A["Entrada: modelo, código, foto, enlace o importe"] --> B{"¿Modo impuesto Laredo activo o solicitado?"}
    B -->|Sí| T{"¿Importe u operación?"}
    T -->|Sí| U["Subtotal, impuesto 8.25% y total en USD"]
    T -->|No| V["Devuelve el texto o código intacto"]
    B -->|No| C{"Tipo de consulta"}
    C -->|Mac| D["Identifica revisión: Axxxx, EMC, modelo y año"]
    C -->|Refacción o equipo| E["Distingue N/P, kit, variante y contenido"]
    C -->|Licencia o propuesta| F["Verifica edición, alcance y dependencias"]
    D --> G["Contrasta fuentes y compatibilidad"]
    E --> G
    F --> G
    G --> H["Descripción limpia para el cliente"]
    G -->|Solo si se solicita| I["Alternos, precio y disponibilidad para uso interno"]
    G -->|Si se pide crear PDF| J["Skill independiente de fichas técnicas"]
```

## Instalar en Codex

```bash
git clone https://github.com/jeftezmont/calibre.git
mkdir -p ~/.agents/skills
cp -R calibre/skills/calibre ~/.agents/skills/
```

Copia la carpeta completa: las referencias forman parte de la skill. Las versiones anteriores siguen disponibles; activa Calibre para las nuevas consultas.

## Ejemplos de comandos en Codex

Teclea estos ejemplos **en el chat de Codex**, no en la terminal del sistema. `$calibre` selecciona la skill.

```text
$calibre Verifica el N/P P64848-B21. Dame descripción y dime qué incluye.
$calibre Busca alternos para 400-BHKM; distingue disco, charola, adaptador y soporte SED.
$calibre Identifica MacBookPro9,1. Dame RAM oficial y probada, macOS, pantalla y batería.
$calibre Busca una batería original y una genérica verificable para ThinkPad T480s en México.
$calibre Describe este palmrest, con conectores por lado y aclara qué no incluye.
$calibre Arma una solicitud de cotización para 10 piezas, lista para copiar y pegar; no la envíes.
$calibre Compara estas dos ofertas por costo total y plazo; separa flete, impuestos y garantía.
$calibre Activa el modo impuesto Laredo.
```

En esa misma conversación, manda `305`, `165.06+20`, `189 y 99` o `859K07317`. El último se devuelve intacto. Para salir, escribe «sal del modo impuesto Laredo». Por ejemplo, `165.06+20` devuelve:

Subtotal: $185.06 USD\
Impuesto (8.25%): $15.27 USD\
**Total: $200.33 USD**

La calculadora usa una tasa fija configurada por el usuario; no consulta tasas vigentes ni sustituye un cálculo fiscal para otra dirección.

## Versiones anteriores

- Números de parte: [versión anterior](skills/consultar-numeros-de-parte).
- [Atlas Repuestos](https://github.com/jeftezmont/atlas-repuestos).
- [Atlas Mac](https://github.com/jeftezmont/atlas-mac).
