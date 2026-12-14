# Zotero Hook

**Conecta tus lecturas. Construye tu criterio.**

Zotero Hook es una extensión en español para practicar la lectura crítica dentro de Zotero. Puedes explorar una fuente, poner a prueba tu interpretación y volver a los pasajes que respaldan cada respuesta.

**Versión 0.5.0 experimental · Zotero 10.0.x**

[**Descargar Zotero Hook (.xpi)**](https://github.com/tmarquez-mx/zotero-hook-releases/releases/latest/download/zotero-hook.xpi) · [Descargar la guía rápida sin conexión (.html)](https://github.com/tmarquez-mx/zotero-hook-releases/releases/latest/download/zotero-hook-guia-rapida.html) · [Novedades de la 0.5.0](https://github.com/tmarquez-mx/zotero-hook-releases/releases/tag/v0.5.0)

## Instalar o actualizar

1. Descarga **zotero-hook.xpi**. Los archivos «Source code» que genera GitHub no sirven para instalar la extensión.
2. En Zotero, abre **Herramientas → Plugins** o **Extensiones**, según el idioma.
3. Abre el menú del engranaje, elige **Instalar desde archivo…** y selecciona el archivo descargado. Reinicia Zotero si te lo pide.
4. Abre un PDF o selecciona una lectura en la biblioteca. Pulsa el icono de **Zotero Hook** en el panel derecho y comprueba que indique **0.5.0**.

Si tienes la versión pública **0.4.25** o una posterior, Zotero puede actualizar Hook automáticamente si lo permites en los ajustes del complemento. Para comprobarlo ahora, abre **Herramientas → Plugins → ⚙ → Buscar actualizaciones**.

Si usas una versión anterior a la 0.4.25 o probaste una copia local de la 0.5.0, instala el archivo nuevo sobre el anterior sin desinstalarlo. Guarda primero como notas las respuestas que quieras conservar. El historial es temporal.

## Probar sin clave de IA

Al abrir Hook por primera vez, elige **Explorar Zotero Hook gratis**. El recorrido de cinco pasos usa tres lecturas ficticias y respuestas de ejemplo. Al terminar, pulsa **Probar en la demo** y **Comprobar**. Abre los pasajes y reformula la afirmación con tus palabras.

Puedes repetir la práctica desde **Recorrido**. Al cerrar la ventana se descartan los cambios de la demo. La **Guía rápida** también está disponible en el panel.

## ¿Por dónde empezar?

| Si quieres… | Abre | Qué hacer |
|---|---|---|
| Orientar tu primera lectura | **Estudio → Explorar** | Identifica el argumento y los conceptos que necesitas aclarar. |
| Revisar lo que entendiste | **Estudio → Profundizar** | Explica tu interpretación o crea un **Mapa de argumentos** y comprueba su evidencia. |
| Decidir qué leer primero | **Investigación → Valorar** | Escribe tu pregunta. Cinco estrellas indican «Léela inmediatamente» y una, «Puedes prescindir de ella». La prioridad depende de tu pregunta. |
| Comprobar una afirmación | **Investigación → Examinar → ¿Puedo afirmar esto?** | Escribe una frase, revisa qué la respalda y reformúlala. Si discrepas de una respuesta, pulsa **Cuestionar a la IA**. |
| Comparar fuentes | **Investigación → Contrastar** | Añade entre dos y seis lecturas. Examina acuerdos, diferencias o una síntesis. |
| Conservar tu reflexión | **Mis notas → Mi bitácora** | Registra tus ideas antes, durante y después de leer. Elige qué incluir en el **Reporte**. |

### Trabajar con una guía de curso

- **Docente** · En **Estudio → Preparar → Clase** crea una guía con o sin IA. Comparte el archivo `.zhg` para trabajar en Hook o exporta la versión imprimible en Word `.docx`. Comparte las lecturas por separado.
- **Estudiante** · En **Mis notas → Importar guía** abre el `.zhg`, vincula tus lecturas y responde con evidencia. Retoma el trabajo en **Mis guías**. Revisa tus aportaciones y la ayuda recibida antes de exportar el reporte en Word.

El reporte apoya la evaluación formativa. Se recomienda complementarlo con una conversación oral sobre la interpretación y los pasajes elegidos. Hook no asigna calificaciones ni envía el reporte al docente.

## Comprobar el alcance de una respuesta

Si aparece **Solo el resumen**, la IA usó el resumen registrado en Zotero y no analizó el texto del PDF. En **Qué se leyó y qué quedó fuera** puedes revisar el alcance de cada fuente. Hook trabaja con texto extraíble y no realiza reconocimiento óptico de caracteres (OCR).

Usa **Abrir fuente** para leer el pasaje en contexto. En las notas, los números entre corchetes remiten a **Referencias y fragmentos**. El número de citas de una obra sirve como contexto para investigar su recepción y no determina su credibilidad.

## Conectar un modelo

Abre **Cambiar conexión**, elige el servicio y pulsa **Consultar modelos**. Selecciona uno y usa el botón de prueba para activar la conexión.

- **OpenAI** utiliza una clave directa de la API de OpenAI. **OpenRouter** requiere una clave de OpenRouter, incluso si eliges un modelo de OpenAI. **Groq** utiliza su propia clave.
- **LM Studio** y **Ollama** requieren un servidor local activo con un modelo compatible.
- **Laboratorio IBERO** requiere una llave del laboratorio y acceso a la red institucional o su VPN.

Revisa los costos antes de probar una conexión de paga. Las claves se mantienen en memoria durante la sesión. El servicio elegido recibe tu consulta y el contexto preparado para esa tarea. Revisa las lecturas, los fragmentos y las notas elegidas antes de enviar. La consulta opcional de citas comparte el DOI con OpenAlex.

## Ayuda

[Informar un problema](https://github.com/tmarquez-mx/zotero-hook-releases/issues) · [Todas las versiones](https://github.com/tmarquez-mx/zotero-hook-releases/releases) · [Condiciones de uso](LICENSE)

Indica las versiones de Zotero y Hook, tu sistema operativo y los pasos para reproducir el problema. Omite las claves y los textos privados.

Proyecto de **Teresa Márquez**. Este repositorio distribuye los instaladores y la documentación de uso. El repositorio de desarrollo se mantiene privado.
