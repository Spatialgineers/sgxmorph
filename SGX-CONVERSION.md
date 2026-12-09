# SGX Morph VTuber - SGX.System

## Qué hace esta app

SGX Morph VTuber (SGX Heuristic VTuber Pro) es una herramienta de VTubing inverso: en vez de animar un avatar propio desde cero, carga el modelo 3D (GLB) que el usuario elija desde su equipo y lo anima con su propia cara.

Sus funciones principales, según su código:

- Carga de modelos GLB locales con el botón "SELECCIONAR MODELO LOCAL", renderizados en Three.js (WebGL).
- Rastreo facial con MediaPipe FaceMesh sobre la cámara: la cara del usuario mueve el modelo en vivo, con un motor de lipsync basado en el estado de la boca (su estado base es "boca abierta").
- Detección heurística de morphs: al cargar un modelo, la app escanea todos sus morph targets (blendshapes) y genera automáticamente la interfaz para controlarlos.
- Override manual ("Morpher"): un slider por cada morph detectado, botones de disparo (trigger) para activar expresiones puntuales y modo de morph aislado para probar un solo morph.
- Presets de IA por expresión (SMILE, SAD, CLOSED, entre otros) y un HUD de telemetría con terminal de registro que muestra el estado del rastreo y de la IA.
- La interfaz se puede ocultar por completo para dejar solo el modelo a cuadro.

## Conversión SGX (qué se le hizo)

Conversión aplicada el 9 de diciembre de 2026, commit `84f16c11`.

- **CSS oficial del MCP incluido:** bloque con el CSS exacto del SGX Design System (tokens `:root` y componentes `.sgx-*`) en el head, antes del CSS propio de la app, con la importación oficial de fuentes. Sin bloques `@theme` de Tailwind v4.
- **CSS propio migrado a tokens (mismos selectores, valores SGX):** su cian propio `#00FFFF` pasó a `#00DDFF`, el token oficial, que también alimenta los valores que el JavaScript inyecta en su markup generado; el cuerpo pasó a fondo `var(--SGX_Black_Base)`, texto `var(--SGX_Cream)` y fuente Chakra Petch (`var(--font-hud)`, porque la UI de la app es un HUD), conservando el título en Orbitron vía `var(--font-display)`; la terminal y el panel de morphs pasaron de `rgba(10,10,10,0.9)` a `rgba(26,26,26,0.9)` (metal oficial); los datos del HUD pasaron de `#aaa` a `#A3A3A3` y el fondo de sus sliders de `#333` a `var(--SGX_Dark_Grey)`. La app ya definía sus propias clases `.sgx-btn` y `.sgx-range` con valores casi oficiales: se conservaron y se corrigieron sus valores (fuente oficial de botón).
- **Encabezado HUD del MCP integrado** sobre el título en su capa de UI: índice `05`, LED con el color del pilar System (#888888), `SGX.System // SGX Morph VTuber` en Chakra Petch y línea de escaneo animada con el keyframes oficial.
- **Clases `sgx-*` añadidas sin quitar ninguna existente:** la terminal y el panel de morphs ganaron `sgx-panel` y sus títulos `sgx-panel__title`; el estado del HUD ganó `sgx-readout`; el texto de carga ganó `sgx-type-telemetry`; el botón principal (SELECCIONAR MODELO LOCAL) quedó envuelto en `sgx-glow`.
- **Cambios de render y valores visuales en JavaScript (antes -> después):** la luz direccional de la escena pasó de `0xffffff` a `0xFFF9E2` (crema oficial); el color de error de carga del modelo y el mensaje de "sin morphs" pasaron de rojos (`#ff4444`, `#ff5555`) a `#FFBB00`, la alerta oficial, y el botón de disparo generado pasó de fondo `#ff4444` con texto blanco a fondo `#FFBB00` con texto negro; la etiqueta "[Manual]" del registro pasó de `#555` a `#888888`; el estado OFF de los toggles pasó de `#444`/`#aaa` a `#333333`/`#A3A3A3`; el aviso de IA desactivada pasó de `#ff4444` a `#FFBB00`.
- **Identidad:** título `SGX.System // SGX Morph VTuber`, favicon oficial `sgx-gear.svg` y theme-color #050505.
- Sistema: SGX Design System v2026.10 (MCP de Spatialgineers). La lógica de la app no se modificó; los cambios en JavaScript fueron solo valores visuales, listados en el reporte de campaña.

## Qué quedó sin migrar

- La luz ambiental se dejó en blanco neutro (`0xffffff`) a propósito: ilumina el modelo GLB que carga el usuario, con materiales desconocidos; teñirla habría alterado el modelo cargado, no la identidad de la app. La identidad de render entra por la luz direccional crema, el fondo negro base y toda la interfaz.
- El renderer no se tocó: trabaja con `alpha: true` y sin color de fondo propio, así que el fondo visible es el del cuerpo, ya migrado a `--SGX_Black_Base`.

## Cómo revertir

El estado previo a la conversión está en el commit anterior de este repo; la conversión es un solo commit.
