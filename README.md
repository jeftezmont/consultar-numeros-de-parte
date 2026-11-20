# Consulta de números de parte

Habilidad para identificar números de parte de hardware y verificar especificaciones, compatibilidad y reemplazos con documentación del fabricante. Distingue un número comercial de un repuesto, un ensamble o un SKU del distribuidor.

Al consultar una pieza, devuelve una descripción en español, **en mayúsculas y en una sola línea**, lista para cotizar. No incluye el número de parte en esa descripción, salvo que lo pidas. Después añade una explicación breve, aclara qué incluye o qué falta confirmar y enlaza la fuente oficial que respalda el resultado.

## Instalar en Codex

Este repositorio es privado. Para clonarlo o descargarlo necesitas acceso autorizado en GitHub. En una terminal, después de autenticarte con tu cuenta de GitHub:

```bash
git clone https://github.com/jeftezmont/consultar-numeros-de-parte.git
mkdir -p ~/.agents/skills
cp -R consultar-numeros-de-parte/skills/consultar-numeros-de-parte ~/.agents/skills/
```

Copia la carpeta completa, no solo `SKILL.md`, para conservar la referencia de fabricantes. En Codex, prueba: «Usa $consultar-numeros-de-parte para verificar este N/P y decirme qué incluye».
