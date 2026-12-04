# Jurisprudenciator

El conector Jurisprudenciator para Claude y la guía de sus herramientas: jurisprudencia oficial española
(Tribunal Supremo, Audiencia Nacional, TSJ, Audiencias Provinciales, juzgados, Tribunal Constitucional y
TJUE) con su párrafo literal y su ECLI, texto vigente de cualquier artículo, verificación de las citas de
un escrito, BOE y BORME, Registro Mercantil, doctrina de Hacienda y del TEAC, ordenanzas municipales,
Catastro y convenios colectivos. La skill `jurisprudenciator` explica qué herramienta usar para cada
cosa y detiene el trabajo si el conector no responde: nunca se cita de memoria.

## Skills: cuándo consulta Claude a Jurisprudenciator

No hace falta pedirlo. Cada skill se activa sola cuando la conversación toca su materia y lleva a
Claude a la herramienta que corresponde:

| Si preguntas… | Skill |
|---|---|
| Cualquier duda jurídica: «¿puedo…?», «¿qué plazo tengo…?», «¿es legal…?» | `consulta-juridica` |
| Sentencias, doctrina del Supremo, de una Audiencia, del TC o del TJUE; un informe de jurisprudencia | `buscar-jurisprudencia` |
| Si las sentencias y los artículos de un escrito existen y dicen eso | `verificar-citas` |
| Qué dice hoy un artículo, qué ley regula algo, cuándo se reformó | `consultar-legislacion` |
| Qué ha salido en el BOE o el BORME, edictos, subastas, convocatorias | `vigilar-boe` |
| Cómo tributa algo, consultas de la DGT, resoluciones del TEAC | `doctrina-tributaria` |
| Qué convenio se aplica, tablas, jornada, vigencia; criterios de la Inspección | `convenios-e-inspeccion` |
| Referencia catastral, superficie o uso de un inmueble | `datos-catastro` |
| Administrador, domicilio o situación de una sociedad; doctrina registral | `sociedades-y-registros` |
| La ordenanza de un ayuntamiento: terrazas, ruido, ZBE, IBI, plusvalía | `ordenanzas-municipales` |

Además: `jurisprudenciator` (mapa de todas las herramientas) y `perfil-de-estilo` (tu forma de
escribir).

## Primer uso: tu estilo

La primera vez que se vaya a redactar, Claude te pedirá entre 3 y 5 escritos tuyos de referencia y
aprenderá tu forma de escribir con la skill `perfil-de-estilo`. El perfil lo usan todos los plugins de
Jurisprudenciator.

## Conector

El plugin trae un único conector, Jurisprudenciator. Si ya lo tienes conectado en Claude, se usa ese; si no,
conecta el del plugin e inicia sesión con tu cuenta (https://jurisprudenciator.com/instalacion).

Todas sus herramientas son de consulta: buscan y leen sentencias, artículos, publicaciones del BOE y del BORME,
consultas y resoluciones tributarias, ordenanzas, convenios, datos catastrales y registrales. Ninguna envía
mensajes, publica, borra, paga ni cambia permisos.

## Qué datos envía

Las consultas jurídicas se envían al conector de Jurisprudenciator
(`https://mcp.jurisprudenciator.lexiaipro.org/mcp`) con tu cuenta. Busca por la cuestión jurídica, nunca
por los datos personales del cliente.

## Ejemplos para la revisión

Usar datos ficticios y una cuenta de Jurisprudenciator autorizada. No utilizar expedientes reales para pruebas.

1. Comprueba que Jurisprudenciator responde y explícame qué herramientas tengo.
2. Busca jurisprudencia del Tribunal Supremo sobre la cláusula de gastos hipotecarios y cítame el párrafo clave con su ECLI.
3. ¿Qué dice hoy el artículo 394 de la Ley de Enjuiciamiento Civil?

## Resolución de problemas

Si no aparecen las herramientas, conecta Jurisprudenciator en Claude y comprueba `estado`. Si la cuenta no tiene acceso o ha agotado su cuota, revisa su estado en la web. Si falta una fuente imprescindible, la skill se detiene: no se completa con citas inventadas. Para un problema persistente, usa [Soporte](https://jurisprudenciator.lexiaipro.org/incidencias), indicando el plugin y el error sin adjuntar credenciales ni datos de clientes.

[Privacidad de este plugin](PRIVACY.md): datos tratados, conservación.
