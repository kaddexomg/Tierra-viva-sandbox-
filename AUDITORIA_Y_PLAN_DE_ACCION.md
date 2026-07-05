# AUDITORÍA TÉCNICA — Tierra Viva Sandbox
### Documento de diagnóstico y plan de reconstrucción para el siguiente agente

**Contexto:** Este proyecto lleva 4 iteraciones fallidas. Cada iteración corrigió un bug puntual (WebGL no renderizaba, cámara mal encuadrada, audio que se colgaba, agua inestable) pero nunca se resolvió el problema de fondo: **la arquitectura del mundo es un "corte transversal" 1D artesanal, no un sandbox 2D real**. Parchear bugs individuales en esta arquitectura no va a producir el resultado pedido. Se necesita decidir conscientemente si se repara la base o se reconstruye.

---

## 1. QUÉ EXISTE HOY (diagnóstico honesto)

El "mundo" es una función `baseProfile(x)` que devuelve UNA altura `y` para cada posición horizontal `x`, en un dominio fijo de 5200×940 píxeles. Es literalmente una curva 1D (una línea), no un mundo 2D con terreno deformable en volumen. Sobre esa curva se dibuja todo: océano, fosa, volcán, montañas, edificios.

Consecuencias directas de esa decisión de diseño, que explican **todos** los síntomas reportados:

- **"Hay partes que están abajo, el escenario está disperso"**: como `baseProfile` es una función a trozos con más de 10 tramos cosidos con `if/else` (línea 39-52 de `physics-terrain.js`), cada zona (dorsal, fosa, volcán, falla, colisión) tiene su propia escala vertical hardcodeada (300, 312, 340, 560, 656...) sin relación geométrica real entre sí. No hay un sistema de coordenadas único y coherente — es un collage de tramos.
- **"No se ve con naturalidad"**: no hay textura, no hay iluminación real, no hay perspectiva; es relleno de color plano con un gradiente.
- **"No entiende cuándo es modo libre vs. 24 de junio"**: `currentScenario` (main.js línea 20) se declara pero el estado del mundo (`TerrainSim.faults`, tensiones, réplicas activas vía `SeismicStats`) es un singleton global compartido — no existe aislamiento de estado entre "escenario libre" y "escenario real". Cambiar de escena solo mueve la cámara (`flyTo`) y en el mejor caso llama `resetWorld()`, pero cualquier secuencia de réplicas ya disparada (`SeismicStats.active`) o tensión acumulada de un escenario puede seguir corriendo en el otro si no se limpia en el momento exacto.
- **"Los edificios se caen con un simple toque"**: `BuildingSim.tick()` (physics-water.js línea 204+) usa un oscilador masa-resorte de 1 grado de libertad con `damage += 0.02*driftRatio` por tick — no hay noción de norma sismorresistente real, umbral de magnitud mínima de daño, ni curva de fragilidad. El daño se acumula con cualquier sacudida, sin piso.
- **"El agua no tiene masa real / no hay tsunamis desde la costa"**: el solver de agua (`physics-water.js`) tras 4 reescrituras distintas (Lax-Friedrichs simple → Audusse mal implementado → relajación amortiguada) terminó en una versión de **difusión amortiguada**, que es estable mate máticamente pero **NO es una ecuación de onda real** — no conserva momentum de forma física, así que no puede producir una ola que viaje con energía cinética real y arrase algo proporcionalmente a su magnitud. Es una aproximación cosmética, no la simulación real que se pidió desde el inicio.
- **"Las placas no separan/unen para formar fosas y montañas de verdad"**: `rift.open` y `faults.coll.mtnHeight` (physics-terrain.js) son dos variables escalares que deforman la curva `baseProfile` con una campana gaussiana (`Math.exp(-Math.pow(...))`). No hay una malla de terreno con nodos independientes que puedan moverse, fracturarse o apilarse — es un efecto visual parametrizado, no una simulación de deformación de corteza.
- **"Se sigue colgando"**: cada motor (agua, audio, partículas, edificios, sismos) tiene su propio sistema de sub-stepping con límites puestos a mano y ajustados por prueba y error en esta conversación (`MAX_STEP_YEARS=50`, `substeps<=120`, `MAX_BUSES=10`, `MAX_PARTICLES=900`...). Son parches de emergencia, no un presupuesto de rendimiento por frame diseñado desde el principio. Bajo combinaciones no probadas (ej. tiempo acelerado + tsunami + varios sismos en cadena + muchos edificios) es probable que los costos se sumen y superen el frame budget de un móvil.

**Diagnóstico de una frase:** no es un mundo simulado con física 2D real; es una animación paramétrica con muchas variables acopladas a mano, y cada vez que se ajusta una variable para arreglar un síntoma, se generan efectos secundarios en las demás porque no hay una capa de física central que las gobierne a todas de forma consistente.

---

## 2. LO QUE EL USUARIO REALMENTE PIDIÓ (relectura de todos los mensajes)

1. Un **sandbox de mundo abierto** de tamaño acotado, cámara libre, con control total del usuario sobre la simulación.
2. **Terreno deformable de verdad**: las placas se separan (crean fosas/rifts) o colisionan (crean montañas) como consecuencia de una física real de deformación, no de una fórmula gaussiana parametrizada a mano.
3. **Agua con masa y momentum reales**: que un tsunami se origine en la costa, viaje, y arrase estructuras en proporción a su energía real (altura × velocidad², no un umbral arbitrario).
4. **Edificios con física de colapso creíble**: no deben caer con cualquier toque; deben resistir hasta que la magnitud/aceleración del suelo supere un umbral real de norma sismorresistente, y colapsar progresivamente (piso por piso), no de golpe.
5. **Separación clara entre modo libre y escenario real (24 de junio 2026, Venezuela)**: estados de simulación completamente aislados, sin fugas de una hacia la otra.
6. **Control de tiempo real** (pausa, avance, retroceso, escalas de segundos a millones de años) que ya funciona conceptualmente pero debe integrarse sin romper la física cuando se acelera.
7. **Poder construir una ciudad y luego destruirla** como flujo de juego central.
8. Que corra **fluido en un navegador móvil** sin librerías pesadas si es posible, pero el usuario mismo abrió la puerta a "quizás necesitamos otra lógica, otras librerías" — ya no exige que sea artesanal.

---

## 3. DECISIÓN QUE HAY QUE TOMAR ANTES DE ESCRIBIR UNA SOLA LÍNEA

### Opción A — Reparar la arquitectura actual (NO recomendada)
Seguir parcheando `baseProfile`, el solver de agua y el oscilador de edificios. **Ya se intentó 4 veces con este mismo patrón y cada arreglo rompió o dejó insatisfecho otro punto.** El riesgo de repetir el ciclo es alto porque el problema es estructural, no puntual.

### Opción B — Reconstruir sobre una malla de terreno real + motor de física de cuerpo rígido/partículas ligero (RECOMENDADA)
Reemplazar `baseProfile(x)` por una **grilla de alturas (heightmap) de N columnas independientes** (ej. 200-300 columnas para todo el mundo), donde:
- Cada columna tiene una altura de roca real, actualizable individualmente.
- Las fallas se simulan como **desplazamiento relativo entre bloques de columnas** (un lado sube/baja respecto al otro), lo cual automáticamente puede crear fosas (un lado baja) o montañas (un lado sube y se apila material), sin fórmulas gaussianas ad-hoc.
- El agua se simula sobre esa MISMA grilla con un solver shallow-water estándar y ya probado (ver sección 5), no uno derivado a mano.
- Los edificios son cuerpos simples (rectángulos con centro de masa) apoyados en columnas de la grilla; su colapso depende de la aceleración pico del suelo bajo su base (PGA — peak ground acceleration) comparada contra un umbral configurable por "código sismorresistente" vs "sin reforzar", que es como se mide daño sísmico en la vida real.

Esto es más trabajo inicial pero es la única vía que no vuelve a generar el mismo ciclo de parches. Cada sistema (terreno, agua, edificios) pasa a depender de UNA fuente de verdad (la grilla), eliminando los acoples cruzados actuales.

### Opción C — Usar un motor de físicas 2D existente (Matter.js o Box2D vía WASM)
Para los edificios y escombros, en vez de reinventar un oscilador masa-resorte a mano, usar **Matter.js** (librería JS de física 2D, ~90KB, sin dependencias, funciona perfecto en móvil vía CDN o embebida) para cuerpos rígidos: edificios como pilas de rectángulos apilados que colapsan con física real de contacto y gravedad cuando se supera un umbral de fuerza. Esto resuelve "no deben caer con un simple toque, pero si el sismo es fuerte deben caer de verdad" de forma mucho más creíble que un oscilador 1D, porque el colapso emerge de la física de contacto, no de una fórmula de daño acumulado.

**Recomendación concreta: combinar B + C.** Grilla de terreno propia (es simple, no necesita librería) + Matter.js solo para los edificios/escombros (donde una librería probada gana por mucho a la física artesanal actual).

---

## 4. PLAN DE ACCIÓN PASO A PASO

### Fase 0 — Preparación (no tocar el archivo actual)
- Partir de cero en un archivo nuevo. El HTML/CSS del HUD (controles, menú, panel de datos del 24J) puede reutilizarse casi tal cual — el problema no está en la UI, está en la simulación.
- Decidir el tamaño del "mundo abierto": se recomienda un dominio más pequeño y manejable que los 5200px actuales, por ejemplo 3000×1200, con posibilidad real de scroll/zoom, pero con menos tramos hardcodeados.

### Fase 1 — Terreno como grilla real
- Reemplazar `baseProfile(x)` por un array `terrainHeight[col]` de ~250-300 columnas.
- Las "fallas" pasan a ser: un índice de columna donde el terreno puede tener un salto vertical relativo entre el bloque izquierdo y derecho.
- Separación de placas = el salto se vuelve negativo y crece (se forma una fosa/rift; se puede rellenar de agua o lava según profundidad).
- Colisión de placas = el salto se vuelve positivo y las columnas cercanas al límite ganan altura acumulada (se forma una cordillera), con un límite de altura máxima físicamente razonable.
- Esto reemplaza TODAS las fórmulas gaussianas actuales por una sola operación: mover/acumular altura en un rango de columnas.

### Fase 2 — Agua sobre la misma grilla
- Usar un solver shallow-water estándar y **verificado contra una fuente conocida**, no derivado desde cero en el chat. Referencias recomendadas para el siguiente agente:
  - Método de "virtual pipes" (Kass & Miller, 1990) — muy usado en simuladores de erosión/agua en tiempo real, estable por diseño, fácil de implementar en <100 líneas.
  - O usar una malla de altura de agua acoplada a la MISMA grilla de terreno de la Fase 1, para que un rift/fosa recién formado se llene de agua automáticamente sin código adicional.
- Criterio de aceptación: un test automatizado (en Node, sin navegador) que confirme que el agua en reposo sobre terreno irregular permanece con velocidad ~0 durante 30+ segundos simulados, ANTES de integrarlo al resto del juego. Este test ya existe parcialmente en esta conversación (ver `/tmp/test_ocean.js` como referencia de qué medir) y debe pasar limpio antes de seguir.

### Fase 3 — Edificios con Matter.js
- Cargar Matter.js desde CDN (o embeberlo inline para que el HTML siga siendo portable offline).
- Cada edificio = una pila de 3-6 rectángulos (uno por "piso") unidos por constraints, apoyados en el terreno de la grilla.
- El "sismo" se traduce en una aceleración horizontal aplicada al mundo físico de Matter.js (`Matter.Body.applyForce` en cada piso, proporcional a la magnitud real del sismo).
- Umbral de colapso: los constraints entre pisos se rompen (`Matter.Constraint` con límite de tensión) solo si la fuerza supera un umbral realista — esto da gratis el comportamiento de "no cae con un toque, sí cae con un sismo fuerte", porque es física de materiales, no una fórmula de daño inventada.

### Fase 4 — Separación de estados: Modo Libre vs Escenario Real
- Refactorizar para que exista un objeto `SimulationState` completo (terreno + agua + edificios + tensión + réplicas activas) que se pueda instanciar dos veces de forma totalmente independiente.
- Cambiar de escena = destruir el estado actual y crear uno nuevo desde cero con los parámetros del escenario elegido. Nunca reutilizar/mutar el estado anterior.
- El escenario real 24J debe cargar sus datos (ya investigados y correctos en `engine.js`: M7.2 + M7.5, profundidades, falla San Sebastián) como condición inicial fija de ESE estado únicamente.

### Fase 5 — Presupuesto de rendimiento explícito (para que no vuelva a colgarse)
Antes de sumar efectos, definir por escrito (y respetar en código) un presupuesto de milisegundos por frame para gama media móvil (asumir 33ms/frame = 30fps como mínimo aceptable, no 60fps):
- Física de terreno: ≤3ms
- Física de agua: ≤6ms
- Física de edificios (Matter.js hace esto internamente, configurar sus límites de iteración): ≤8ms
- Render: ≤12ms
- Margen de seguridad: ≤4ms
Cualquier sistema que exceda su presupuesto en pruebas debe reducir resolución/cantidad de elementos automáticamente (LOD), no seguir intentando hacer todo siempre al detalle máximo.

### Fase 6 — Pruebas antes de entregar
- Cada fase (terreno, agua, edificios) debe tener una prueba aislada en Node ANTES de integrarse, igual que se hizo parcialmente en esta conversación pero de forma sistemática y completa, no reactiva a cada queja.
- Prueba de estrés final obligatoria: escenario real 24J + tiempo acelerado a "días/seg" + 5 sismos M7+ en cadena + tsunami simultáneo, medir tiempo de frame promedio y máximo antes de considerar terminado.

---

## 5. REFERENCIAS TÉCNICAS CONCRETAS PARA EL SIGUIENTE AGENTE

- **Matter.js**: https://brm.io/matter-js/ — física 2D de cuerpos rígidos, ideal para edificios/escombros.
- **Shallow water "virtual pipes" method**: buscar "Kass Miller 1990 rapid stable fluid dynamics for computer graphics" — es el método estándar en gráficos por computadora para agua estable en tiempo real, mucho más simple y robusto que resolver las ecuaciones de Saint-Venant a mano (que fue lo que falló repetidamente en esta conversación).
- Considerar **p5.js** o mantener Canvas2D puro (ya confirmado que funciona en el dispositivo del usuario, a diferencia de WebGL que falló) para el render final.

---

## 6. LO QUE NO HAY QUE REPETIR

- No seguir editando `physics-water.js` con parches sucesivos de la ecuación de shallow-water derivada a mano — ya se intentó 4 veces en esta misma conversación con distintos enfoques (Lax-Friedrichs simple, well-balanced de Audusse mal implementado, relajación amortiguada) y cada uno trajo un problema nuevo. Usar un método publicado y verificado.
- No seguir ajustando constantes mágicas de límites (`MAX_STEP_YEARS`, `substeps`, `MAX_BUSES`, etc.) por prueba y error dentro del chat sin un presupuesto de rendimiento definido de antemano.
- No prometer "esto ya debería funcionar" sin haber podido ejecutar y ver el resultado en un navegador real — este agente no tiene esa capacidad en este entorno, y afirmarlo repetidamente sin poder verificarlo fue el origen de la frustración a lo largo de esta conversación.
