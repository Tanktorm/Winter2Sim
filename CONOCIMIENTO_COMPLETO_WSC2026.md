# WSC Simulation Challenge 2026: todo lo que se trabajó

Registro completo del trabajo de la ronda final (a ciegas) y de lo que se sabe de las
rondas anteriores: contexto, simulador, código, banco de pruebas, experimentos,
resultados, decisiones, problemas encontrados, repositorios, comandos y documentos
generados. Fechas en 2026.

---

## 1. Contexto general

### 1.1 La competencia

- **Evento:** Simulation Challenge 2026 de la Winter Simulation Conference (WSC).
- **Equipo:** Universidad del Valle de Guatemala (UVG).
- **Problema:** programar la respuesta de una red global de transporte marítimo de
  contenedores ante disrupciones (cierres de puertos y tramos más lentos).
- **Ronda final (a ciegas):** los organizadores avisaron que podían cambiar la red,
  los puertos, los tramos, las rutas, la flota, la demanda y las disrupciones. Pidieron
  el registro del desarrollo en Git. **Entrega: 23 de octubre de 2026.**
- **Situación al empezar** (8 de octubre): el equipo estaba fuera del top 10; el
  objetivo era entrar con margen.

### 1.2 Integrantes y personas mencionadas

- **Andrés Ortiz:** quien llevó esta sesión de trabajo y corrió las pruebas en su PC.
- **Alemanuel (AleM):** desarrolló en paralelo la línea de optimización con Optuna
  (v5, versión corregida, v6) y diseñó el banco de 7 casos.
- **Omar de Jesús Pérez Sapón (carné 24756):** aparece en la portada del documento
  para ASONAV.
- El informe de Investigación de Operaciones que sirvió de plantilla lista además a
  Diann Bautista, Rowland Hernández, Carlos Roldán y Claudio Arqueta (grupo del curso,
  no necesariamente del Winter).
- **ASONAV:** alguien ofreció "muéstrame el proyecto y lo socializo con ASONAV, pienso
  que habrá interesados"; de ahí el documento para patrocinadores.

### 1.3 Reglas que puso el equipo para este trabajo

1. No cambiar nada en las ramas de otros; solo analizarlas. Para experimentar, crear
   ramas nuevas, preferiblemente en Tanktorm.
2. Solo se entrega `response_strategies/user_strategy.py` y archivos nuevos dentro de
   `response_strategies/`. No tocar `main.py`, `simulation_model/`,
   `scenario_builders/`, `config/` ni `Input/`.
3. No redactar declaraciones de integridad que finjan desconocer hechos.
4. Preferencia de respuestas: ahorrar tokens; si falta algo esencial, una sola
   pregunta breve.
5. Siempre dar tutorial y comandos (uno a la vez) para correr en VS Code.

---

## 2. El simulador

### 2.1 Red base

20 puertos, 9 servicios (rutas circulares), 41 buques.

| Ruta | Buques | Recorrido |
|---|---|---|
| S1 | 8 | Shanghai › Shenzhen › Singapore › Colombo › Piraeus › Tanger Med › Rotterdam › Hamburg › Rotterdam › Tanger Med › Piraeus › Colombo › Singapore |
| S2 | 2 | Tianjin › Qingdao › Shanghai › Xiamen › Shenzhen › Kaohsiung › Busan |
| S3 | 2 | Singapore › Ho Chi Minh City › Laem Chabang |
| S4 | 4 | Shanghai › Kaohsiung › Los Angeles |
| S5 | 9 | Shanghai › Shenzhen › Singapore › Colombo › New Jersey › Colombo › Singapore |
| S6 | 5 | Hamburg › Rotterdam › Tanger Med › New Jersey › Cartagena › New Jersey › Tanger Med › Rotterdam |
| S7 | 5 | Singapore › Colombo › Jebel Ali › Piraeus › Jebel Ali › Colombo |
| S8 | 1 | Singapore › Jakarta |
| S9 | 5 | Tianjin › Qingdao › Busan › Los Angeles › Busan |

Muelles: Shanghai 3, Singapore 3, Rotterdam 3, Shenzhen 2, Qingdao 2, Busan 2,
Kaohsiung 2, Colombo 2, Jebel Ali 2, Hamburg 2, Piraeus 2, Los Angeles 2,
New Jersey 2, Tanger Med 2; Tianjin, Xiamen, Laem Chabang, Ho Chi Minh City,
Jakarta y Cartagena 1.

### 2.2 Las cuatro decisiones (`UserStrategy`)

| Función | Cuándo se llama | Qué decide |
|---|---|---|
| `select_vessel_for_berth` | Hay buques esperando y un muelle libre | Qué buque atraca |
| `create_alternative_service_routes` | Al llegar el buque (antes de asignar muelle) y al salir (después de descargar, antes de avanzar de segmento) | Rutas variantes y cambio de ruta del buque |
| `assign_associated_bookings` | Al generarse un embarque | Sus reservas (servicio, segmento de salida y de llegada, transbordos) |
| `adjust_bookings_before_cargo_handling` | Al asignar muelle (inicio del servicio y de la carga) | Reprogramar reservas |

Si una función devuelve `None`, decide `DefaultStrategy`.

### 2.3 Detalles del simulador que importaron

- **Liberación de buques:** cada 7 días por ruta, sin importar la duración del ciclo
  (`VesselAwaitingInstructions`, `_headway = 7 días`). Por eso los intervalos entre
  buques quedan desparejos: en la Ronda 2, de 0.4 a 7 días en la misma ruta.
- **Navegación:** la duración se fija al zarpar = distancia ÷ velocidad × multiplicador
  del tramo ese día × ruido ±5%.
- **DisruptionManager:** revisión diaria en días enteros; si varios planes tocan el
  mismo tramo o muelle, gana el último de la lista. Un puerto está cerrado solo si
  todos sus muelles lo están (un cierre parcial no lo cierra).
- **Carga:** se sube al iniciar el servicio en el muelle (`attempt_start`) y se baja
  al terminar (`attempt_finish`). Al zarpar, `vessel.carried_shipments` es la carga a
  bordo para el siguiente tramo. Utilización de capacidad ≈ 3.5%.
- **Trampa del reintento:** si `assign_associated_bookings` devuelve `False`, el
  simulador reintenta solo cuando termina la disrupción activa más próxima.
- **Determinismo:** la misma corrida da el mismo número en la nube y en la PC del
  equipo. Se comprobó con r2 −15.940, a1 −30.304, a2 r3_p0 ATT 14.973, y con a1 y a2 de
  la semilla 2027.
- **Motor:** O2DES (`o2despy`), eventos discretos en Python.

### 2.4 Métrica

- **ATT:** tiempo de tránsito promedio ponderado por TEU de los embarques terminados en
  el período más la edad de los pendientes
  (`get_teu_weighted_average_transport_time_hours`).
- **Períodos:** 72 de 5 días, tras 140 días de calentamiento (360 medidos).
- **Línea base:** estrategia por defecto, mismo escenario y semilla, sin disrupciones.
- **Fórmula:** `loss = Σ_{i=1..72} (1 − ATT_base_i / ATT_run_i) × 5`. Menor es mejor;
  negativo = más rápido que un año normal.
- **Aproximación útil:** `loss ≈ (1 − ATT_medio_base / ATT_medio_run) × 360`. Ejemplo:
  a1 v3 daba −48.47 contra −48.56 real.
- **Score robusto** (fórmula de Alemanuel):
  `promedio + 0.35 × desviación estándar + 0.25 × max(0, peor − promedio)`.

---

## 3. Rondas anteriores

### 3.1 Ronda inicial

Repositorio base `SimulationChallenge2026_Py_Round0` (también en
`alemanuel18/SimulationChallenge2026_Py_Round0`): instalación, estructura y medición del
default.

### 3.2 Ronda 2

**Escenario oficial** (`scenario_builders/disruption_scenario.py`; días relativos al
inicio de la medición):

| Disrupción | Inicio | Duración | Efecto |
|---|---|---|---|
| Tramo Colombo › New Jersey | 40 | 60 | ×5 |
| Tramo Shanghai › Kaohsiung | 140 | 60 | ×5 |
| Tramo Qingdao › Busan | 215 | 25 | ×5 |
| Cierre Piraeus | 260 | 14 | cerrado |
| Cierre Tianjin | 320 | 7 | cerrado |

- **Default:** loss +34.57 (semilla 2026).
- **Estrategia del equipo** (`round2_strategy.py`): desvío de S5, prioridad de atraque
  por antigüedad de carga (peso 3612) y parámetros por nombre de ruta (`s4`, `s5`…),
  afinados con Optuna en el estudio `wsc_round2_loss`. Mejor configuración: trial 23,
  loss −4.43. El principio "loss 34.6 → ~3" vino del ruteo por tiempo más el desvío de
  S5.
- **Guarda `is_round_two_context`:** activaba la estrategia solo con las disrupciones
  exactas de la Ronda 2; fuera de ellas devolvía `None` (juega el default). Las 1,079
  líneas se vuelven un `return None` en un escenario distinto.
- **Push del 6 de septiembre:** `f06b8ca`, rama `mejora/estela-3.10`, repo de
  Alemanuel. Era lo único de la Ronda 2 subido.
- **Corridas sueltas** de la semilla 2027 (`att_base_s2027.csv`, `att_estela_s2027.csv`):
  solo en la PC de Andrés.

---

## 4. Ronda final: diagnóstico y decisiones

### 4.1 Confusión de nombres que cambió la conclusión del equipo

El 19 de octubre se comparó "r3 con el trial 23" contra v5 y salió promedio +33.30 y
robusto 54.68. Se concluyó que "la de Tanque solo sirve en la Ronda 2". **Esa "r3" no
era nuestra estrategia**, sino `round2_strategy.py` con la guarda, que juega el default.
Sus números son idénticos al default: 46.74, 83.55, 17.42, 40.15, 29.72, 15.61, −0.11.
La misma columna "r3" siguió apareciendo en los reportes de v6.

### 4.2 Decisión

Escribir una estrategia nueva y general (`r3_strategy.py`) con tres reglas:

1. Sin nombres, ids de ruta ni fechas.
2. Leer todas las disrupciones por adelantado con la regla exacta del simulador.
3. Degradación segura: cualquier error apaga solo ese componente y devuelve la decisión
   al default; la corrida nunca se cae.

---

## 5. El código: `response_strategies/r3_strategy.py` (1,642 líneas, v3)

### 5.1 `user_strategy.py`

Delega las 4 funciones en `r3_strategy`. `select_vessel_for_berth` adapta
`(maritime_data_context, port, waiting_vessels, available_berths, current_time,
waiting_since_by_vessel)` a `(context, port, waiting_vessels, current_time,
waiting_since)`. Import: `from . import r3_strategy`.

### 5.2 Configuración

`DEFAULTS` con todos los parámetros. Para experimentar se usa la variable de entorno
`WSC_R3_<NOMBRE>`; la corrida de los jueces usa `DEFAULTS`. `_on(x)` = valor > 0.5.

| Parámetro | v3 | Significado |
|---|---|---|
| `enabled`, `live`, `detours`, `replan`, `rebook_waiting` | 1 | Interruptores |
| `wait_fraction` | 0.78 | Espera promedio = fracción del intervalo (calibrado en R2) |
| `berth_call_days` | 0.334 | Duración de escala |
| `replan_threshold_days` | 1.0 | Ganancia mínima para replanificar (en vivo) |
| `replan_threshold_avg_days` | 2.0 | Ídem sin modo en vivo |
| `origin_buffer_days` | 0.02 | Margen en origen |
| `connect_buffer_days` | 0.25 | Margen en transbordo |
| `connect_buffer_per_day` | 0.01 | Margen extra por día de anticipación |
| `detour_min_gain_days` | 1.0 | Ganancia mínima de un desvío |
| `detour_lead_days` | 3.0 | Anticipación del desvío |
| `detour_max_legs` | 8 | Tramos máximos del desvío |
| `berth_wait_weight` | 3612 | Peso de la espera en el atraque |
| `live_max_error_days` | 1.5 | Error medio que apaga el modo en vivo |
| `tree_max_age_days` | 0.5 | Vida máxima del árbol en caché |
| `horizon_days` | 200 | Horizonte de líneas de tiempo |
| `phase` | 1 | Espaciado |
| `phase_until_day` | −1 | Fin de los límites de calentamiento (−1 = WARM_UP_DAYS − 25; respaldo 115) |
| `phase_min_delay_days` | 0.75 | Retraso mínimo (calentamiento) |
| `phase_tolerance_days` | 0.3 | Tolerancia del camino |
| `phase_measure` | 1 | Espaciado durante la medición |
| `phase_measure_min_delay_days` | 1.5 | Retraso mínimo (medición) |
| `phase_measure_max_extra_days` | 2.5 | Tope por ajuste (medición) |
| `phase_measure_cooldown_cycles` | 0.5 | Espera entre ajustes del mismo buque |
| `phase_guard_before_cycles` | **0.25** (v2: 1.0) | Ciclos tras una disrupción sin espaciar |
| `phase_guard_after_cycles` | 1.5 | Ciclos (+10 días) antes de una disrupción sin espaciar |
| `phase_light_ratio` | **0.5** (v2: 0) | Umbral de buque casi vacío |

### 5.3 Funciones públicas

- **`create_alternative_service_routes`:** `update` → `switch_vessel` → si es salida,
  `space_vessel` (con su propio try; si falla se apaga `phase`) →
  `observe_route_call` → devuelve `True` (reemplaza las rutas del default).
- **`assign_associated_bookings`:** `state.assign`; si falla se apaga `routing` y se
  devuelve `None`.
- **`adjust_bookings_before_cargo_handling`:** `record_arrival` y luego
  `replan_at_arrival`. Si `routing` falló devuelve `None`; si solo falló `replan`,
  devuelve `True` para que el default no rehaga los planes por distancia y deshaga los
  desvíos.
- **`select_vessel_for_berth`:** prioridad = Σ(TEU × horas de edad de la carga) +
  horas de espera × 3612. Gana la mayor; en empate, el primero de la lista.

### 5.4 Estado y fallas

Un objeto `_State` por contexto, guardado en `context._r3_state`. Si `_State` falla al
crearse, se marca `context._r3_broken` y todo juega default. Los componentes que se
pueden apagar son `init`, `routes`, `phase`, `tracking`, `routing` y `replan`. Si fallan
`tracking` o `routes`, se apaga además el modo en vivo y se vacían los árboles.

### 5.5 Disrupciones

`_build_disruptions` guarda el último plan por tramo y por muelle:

- `leg_window[tramo] = (inicio, fin, multiplicador)`.
- `port_closure[puerto] = intersección de los cierres de todos sus muelles`.
- `mult_at` y `reopen` usan `floor(día)`.

Si cambia la cantidad de planes durante la corrida, se reconstruyen las tablas.

### 5.6 `_RouteInfo`

Por cada ruta original: segmentos, tramos, puertos de salida y llegada, velocidad (la
mínima de sus buques, respaldo 20), número de buques, tiempos nominales
(distancia / (vel × 24)), ciclo (Σ nominal + n × 0.334) e intervalo (ciclo / buques).

### 5.7 Desvíos de flota completa

- **Qué se busca:** para cada tramo con multiplicador > 1, `_detour_path` corre un
  Dijkstra por distancia (≤8 tramos) sin tramos lentos ni puertos cerrados en la
  ventana.
- **Cuándo conviene** (`_detour_pays`): camino + 0.334 × escalas intermedias + 1 día <
  nominal × multiplicador.
- **Ventana:** de (inicio − 3 días) al fin. Ventanas solapadas de la misma ruta se unen
  en un cluster.
- **Variante:** `_make_variant` crea la ruta `S5-R3D1` con `dep_map`, `arr_map` y el
  inverso. Valida que el ciclo sea conexo antes de registrarla en el contexto.
- **Activación:** `update` activa la variante en su ventana. `_activate` mueve todas las
  reservas a la variante salvo la carga que va a bordo en ese momento; esa se mueve
  cuando el propio buque cambia (`switch_vessel` / `_switch_to`). `_switch_to` devuelve
  `False` en un puerto intermedio de desvío o si hay carga que no se puede mapear.
- **Logs:** `[R3] detour S1-R3D1: positions [3] days 165.0-216.0` y
  `[R3] service S1 now runs as S1-R3D1`.

### 5.8 Seguimiento en vivo

- **`_Track`:** modo `port` o `sea`, segmento, hora, multiplicador, ruta y predicción.
- **`record_arrival`** (al asignar muelle): error de predicción y cola por puerto (media
  móvil α = 0.05, acotada a [−0.5, 3]). Tras 60 llegadas, si el error medio > 1.5 días
  se apaga el modo en vivo.
- **`observe_route_call`** (al zarpar): duración de escala por ruta y posición (α = 0.2)
  y por ruta (α = 0.05), llegada prevista al siguiente puerto y, desde v3, la carga
  habitual por (ruta, posición) (α = 0.1).
- **`_generate`:** línea de tiempo de cada buque, con escalas hasta 200 días (máx. 600)
  que incluyen multiplicadores, reaperturas, cola y cambios a variantes planeadas.
- **`pickups`:** por ruta y posición, las horas de recogida ordenadas de todos los
  buques de la familia (original + variantes), con caché por versión de las líneas de
  tiempo.

### 5.9 Modelos de viaje y árbol

- **`avg_ride`:** esperar 0.78 × intervalo y navegar con el multiplicador del día;
  usa `seg_days` (con el camino del desvío si estará activo).
- **`live_ride`:** primer buque con servicio ≥ llegada + margen.
- **`build_tree`:** Dijkstra dependiente del tiempo (etiqueta = llegada más temprana) y
  opción `ride` para seguir en el buque actual. Límite: listo + 500 días.
- **`origin_tree`:** caché por origen válido hasta min(fin del día, 0.5 días, primera
  recogida − margen).

### 5.10 Asignación y replanificación

- **`assign`:** limpia reservas, toma el árbol del origen y crea una reserva por tramo
  de servicio en la ruta activa. Si origen = destino devuelve `True`; si no hay camino,
  `False`.
- **`replan_at_arrival`:**
  - Carga a bordo que no baja ahí: árbol desde la hora de descarga con opción de seguir
    a bordo. Se reemplaza si llega ≥1 día antes (2 sin modo en vivo).
  - Carga que espera en el puerto (`rebook_waiting`): lo mismo.
  - Los planes con la misma firma se evalúan una sola vez.

### 5.11 Espaciado (v2)

- **`space_vessel`** (al zarpar): solo si el buque está en su ruta original activa, la
  ruta tiene ≥2 posiciones y ≥2 buques, y no hay disrupción en
  [día − before × ciclo, día + after × ciclo + 10].
- **`_phase_delays`:** dos próximas llegadas de cada buque al último segmento
  (referencia). El ciclo es la mediana y el espaciado ideal = ciclo / buques. Se elige
  la rotación de menor retraso total, moviendo solo hacia atrás.
- **`_delay_path`:** caminos de ≤4 tramos que reemplazan el siguiente segmento (sin
  tramos lentos ni puertos cerrados). Elige el más cercano al retraso necesario, dentro
  de [0.5 × mínimo, necesario + max(0.3, 25%)].
- **Variante privada:** `S2-R3S1`; el buque vuelve a su ruta en la escala siguiente.
- **Límites:** en calentamiento, mínimo 0.75. En medición, mínimo 1.5, tope 2.5 y espera
  de 0.5 ciclos entre ajustes.
- **Log:** `[R3] spacing S2: first adjustment on day 9.3 (+3.6 days for one vessel)`.

### 5.12 v3: buques casi vacíos y guarda corta

- **Diagnóstico** (`diag_h3.py`, registro de cada salida): tras el cierre de Tanger Med
  en h3, 7 de los 8 buques de S1 salieron de Rotterdam en menos de dos días. Hacia
  Tanger Med uno llevaba 4,284 TEU y los otros seis entre 6 y 135; el octavo pasó 40
  días después. En S6, 4 de 5 buques también iban juntos. El espaciado de medición
  (2.5 días cada medio ciclo) nunca deshacía el grupo.
- **Cambio 1:** `_light_vessel` — si TEU a bordo ≤ 0.5 × carga habitual en esa posición,
  se usan los límites de calentamiento (mínimo 0.75, sin tope ni espera).
- **Cambio 2:** guarda tras la disrupción de 0.25 ciclos (antes 1).
- **Commits:** `e0dcb42` (opción apagada) y `2c51379` (por defecto).

---

## 6. Banco de pruebas `r3_bench.py` (866 líneas, no se entrega)

- **Escenarios:**
  - `r2`: oficial.
  - `h1`, `h2`, `h3`: propios.
  - `a1`, `a2`, `a3`, `a5`, `a6`, `a7`, `a8`: casos de Alemanuel copiados de
    `hidden_scenarios.py` (SPEC_VERSION 4) y verificados idénticos. No existe `a4`.
- **Constante `ALEMANUEL_TRIAL28`:** a1 −18.17, a2 16.12, a3 −30.76, a5 −19.03, a6 10.49,
  a7 15.61, a8 7.40.
- **Planes:** `rapido`, `generalidad`, `semillas`, `default`, `completo`, `alemanuel`,
  `alemanuel_live0`.
- **Comandos:** `smoke`, `run <escenario> <baseline|default|r3> --seed --label --set
  k=v --days --warmup`, `plan <nombre> --workers`, `report [--dir carpeta]`, `tune
  --scenarios --seeds --variant "nombre:k=v,..." --workers`.
- **Baseline rápido:** memoriza la reserva default por origen-destino.
- **Salidas:** `Output/R3/<escenario>/s<semilla>/<etiqueta>.csv` y
  `Output/R3/results.csv`. Cada corrida es un subproceso y las hechas se saltan.

| Esc. | Definición |
|---|---|
| h1 | Singapore›Colombo ×4 (30, 50 d), cierre Singapore 110 (10 d), LA›Shanghai ×4 (150, 60), cierre Rotterdam 240 (15), Tanger Med›NJ ×3 (270, 60) |
| h2 | Flota S1 7, S5 8, S6 4, S9 6; Singapore 2 muelles; demanda ×1.3; Colombo›Piraeus ×5 (40, 50), cierre Busan 150 (12), Kaohsiung›LA ×4 (200, 40), cierre Tanger Med 280 (10) |
| h3 | Shanghai›Shenzhen ×3 (−20, 40: empieza en calentamiento), 1 muelle de Shanghai cerrado (60, 60), cierre Tanger Med (100, 40), Colombo›NJ ×5 (220, 60), NJ›Colombo ×5 (240, 60), cierre Tianjin (300, 15) |
| a1 | S1 seq4 ×4 (28, 48), S4 seq2 ×6 (172, 35); salida de rutas desplazada 1.4 d |
| a2 | Demanda ×1.10, Singapore ×1.35; cierre Singapore (75, 18), S7 seq2 ×3.5 (88, 30) |
| a3 | Demanda ×1.40, flota ×0.72, capacidad ×0.90; S5 seq4 ×3 (42, 42), cierre NJ (58, 14), S9 seq3 ×4 (61, 27) |
| a5 | Distancias ×1.08; S1 seq4 ×5 (92, 44), S1 seq6 ×4 (104, 25), cierre Piraeus (110, 11) |
| a6 | Sin S4, LA ×1.25; S9 seq3 ×4.5 (48, 55), cierre Busan (190, 16) |
| a7 | Prefijo HIDDEN-, velocidad ×0.82, salida desplazada 3.2, distancias ×1.12; S2 seq6 ×7 (20, 22), cierre Tianjin (155, 20) |
| a8 | Flota ×0.90; S3 seq1 ×5 (18, 7), S6 seq3 ×5.5 (82, 9), cierre Kaohsiung (149, 6), S7 seq3 ×8 (221, 8), cierre Cartagena (305, 7) |

**Pruebas sin simulador** (`unit_r3.py`): emulador cronológico con las predicciones de
la estrategia. Verifica que las cadenas de reservas lleguen al destino y que las rutas
pasen el validador oficial (`strategy_validation`). Resultado típico: r2 4360 llegadas,
2253 cadenas, error 0.064 d, sin fallas.

**Herramientas auxiliares en la nube:**

- `batch.py`, `slots.py`: lanzan corridas cuando hay menos de N.
- `summ.py`: tabla y score robusto.
- `diag_h3.py`: registro de salidas.
- `emu_phase.py`, `emu_diag.py`, `diag.py`.

---

## 7. Cronología

| Fecha | Commit | Hecho |
|---|---|---|
| 2–3 sep | fce8f20…9fce0cc | Base del repo (Round2, readme, resultados base) |
| 8 oct | 33566e5 | Estrategia general r3 + banco (r2, h1–h3) |
| 8 oct | — | Andrés instala Claude Code en su PC (error `iexirm` al pegar; PATH `%USERPROFILE%\.local\bin`; versión 2.1.296) |
| ~16 oct | 5c5e567 (ronda3) | "r3 medido en r2 y h3 contra default" (PC de Andrés) |
| 18 oct | 5e3dffc | Casos de Alemanuel y score robusto en el banco |
| 18 oct | d097ec7 | Espaciado de buques (v2) |
| 19 oct | 5126dca, c4e1dc1, 77b7691, 5492ba8 | Guardas parametrizadas, resultados v2, resultados de la nube, reporte |
| 19 oct | 779e762, a02ba06 (ronda3) | Andrés sube v2 y resultados a su rama |
| 20 oct | 7f4afd6, 4bcbccb, f7d8bda | ESTADO_RONDA3, chrono v2 descartada, `tune` + AFINAR_R3 |
| 20 oct | e0dcb42, 2c51379 | Opción de buques casi vacíos; v3 por defecto |
| 20 oct | 1faa9f1, 92590f8, cbdcf7e, 81e227d, e75be6f | Docs v3, validación en 11 y 12 combinaciones, DEFAULTS = v3L bit a bit, comparación con v6 trial 21 |
| 21 oct | 572646d | Semilla 2027 en a1, a2, a6 |
| 21 oct | 6f8dff4, 70f395a, bb68998 (ronda3) | Andrés sube v3, la validación 2027 y la versión final de RONDA3 |
| 22 oct | 081ae87 | Rama `entrega-ronda3` (PR #4) |
| 31 oct | 5c7a655 | Cifras exactas del agrupamiento en RONDA3 |
| 31 oct | — | Word para ASONAV |
| 14–16 nov | — | Informe técnico PDF (con y sin nombre) |

---

## 8. Experimentos

| Etiqueta | Cambio | Resultado | Decisión |
|---|---|---|---|
| r3 / r3_p0 | v1 (sin espaciado) | r2 −15.94 | Base |
| r3_sp | Espaciado solo en calentamiento | r2 −18.16 | Superado |
| r3_spall | Espaciado sin guardas todo el año | r2 −10.90 (penalización 12.3 alrededor de Piraeus) | Descartado |
| r3_v2 | Espaciado con guardas y límites | r2 −21.35 | v2 |
| v2_cb01 | connect_buffer 0.1 | r2 −19.19 | Descartado |
| v2_cd025 | cooldown 0.25 | r2 −24.12, a2 +0.15 | Descartado |
| v2_md1 | min_delay medición 1.0 | r2 −25.96, a2 −11.60 | Descartado (mixto) |
| v2_gb025 | guarda antes 0.25 | r2 −25.77, a2 −14.35, a6 −10.63 (igual), h3 39.03, a1 −41.58, a7 −58.02 (igual) | Parte de v3 |
| v3c | gb025 + md1 + cd025 | r2 −24.62, a2 +0.48 | Descartado |
| v3g | gb025 + guarda después 0.75 | r2 −20.53 | Descartado |
| v3L | gb025 + buque casi vacío 0.5 | Gana en 15 de 15 | **v3** |
| v3L7 / v3Lg0 | umbral 0.7 / guarda 0 | Parciales en h3 peores (día 180: 18.01 contra 16.94 de v3L; día 120: 14.62 contra 14.16); perdidos en un reinicio | No adoptados |
| r3_live0 | Sin modo en vivo | Plan definido para comparar | — |
| Chrono v2 | Calendario de salidas (otra sesión, rama `propuesta/calendario-real-v2`) | r2 +60.34, a1 +24.79, a7 +16.02; a2 detenida con ATT 36.7 al día 240; 2–3 veces más lenta | Descartada: supone buques repartidos uniformemente |

**Lecciones:**

- La agresividad del espaciado durante la medición ayuda en r2 y perjudica en a2 si se
  aplica a buques cargados.
- Espaciar justo antes de un cierre se pierde.
- Lo que funciona es espaciar libremente solo a los buques casi vacíos.

---

## 9. Resultados finales

### 9.1 Por escenario (loss)

| Escenario | Default | r3 original | v2 | v3 | TEU v3 |
|---|---|---|---|---|---|
| r2 s2026 | +34.57 | −15.94 | −21.35 | **−28.61** | 489,321 |
| r2 s2027 | – | −16.43 | −27.60 | **−32.90** | 492,146 |
| r2 s2028 | – | −16.86 | −23.04 | **−34.41** | 493,773 |
| a1 | +46.74 | −30.30 | −42.52 | **−48.56** | 491,950 |
| a2 | +83.55 | +11.27 | −12.24 | **−35.26** | 569,121 |
| a3 | +17.42 | −59.64 | −93.90 | **−108.86** | 691,433 |
| a5 | +40.15 | −37.60 | −44.71 | **−58.59** | 491,854 |
| a6 | +29.72 | −0.86 | −10.63 | **−26.62** | 509,638 |
| a7 | +15.61 | −44.42 | −58.02 | **−62.73** | 492,801 |
| a8 | −0.11 | −20.64 | −21.35 | **−29.22** | 490,759 |
| h2 | – | – | −12.19 | **−26.58** | 641,908 |
| h3 | +123.13 | +48.05 | +40.54 | **−4.27** | 492,530 |
| a1 s2027 | – | – | −28.27 | **−34.67** | 494,921 |
| a2 s2027 | – | – | +0.74 | **−35.16** | 571,252 |
| a6 s2027 | – | – | −5.48 | **−24.95** | 510,262 |

v3 entrega más TEU que v2 en las 15 combinaciones.

ATT medios de referencia:

| Corrida | ATT medio |
|---|---|
| Baseline r2 | 13.863 |
| r2 v3 | 12.853 |
| Baseline h2 | 13.969 |
| h2 v2 | 13.521 |
| h2 v3 | 13.010 |
| Baseline a1 s2027 | 13.830 |
| a1 s2027 v2 | 12.824 |
| a1 s2027 v3 | 12.620 |
| Baseline a2 s2027 | 14.396 |
| a2 s2027 v2 | 14.511 |
| a2 s2027 v3 | 13.243 |
| Baseline a6 s2027 | 14.592 |
| a6 s2027 v2 | 14.444 |
| a6 s2027 v3 | 13.691 |

### 9.2 Resúmenes

| Medida | r3 original | v2 | v3 |
|---|---|---|---|
| Promedio, 11 combinaciones comunes | −16.67 | −28.62 | −42.73 |
| Peor, 11 combinaciones | +48.05 | +40.54 | −4.27 |
| Promedio, 12 combinaciones (con h2) | – | −27.25 | −41.39 |
| Promedio, 15 combinaciones | – | −24.00 | −39.43 |
| Robusto, 11 combinaciones | – | −0.22 | −24.04 |
| Robusto, 7 casos AleM | −8.68 | −23.45 | −37.08 |
| Promedio, 7 casos AleM | −26.03 | −40.48 | −52.84 |
| Semilla 2027 (a1, a2, a6): promedio / robusto | – | −11.00 / −3.70 | −31.59 / −28.29 |

### 9.3 Comparación con la línea de Alemanuel (7 casos, semilla 2026)

| Caso | v5 (t28) | Corregida (Codex) | v6 t9 | v6 t16 | v6 t21 | v3 nuestra |
|---|---|---|---|---|---|---|
| 01 | −18.17 | −17.39 | −19.37 | −25.46 | −21.23 | −48.56 |
| 02 | 16.12 | 23.35 | 24.95 | 24.98 | 19.70 | −35.26 |
| 03 | −30.76 | −26.57 | −25.40 | −37.56 | −38.29 | −108.86 |
| 05 | −19.03 | −17.81 | −13.64 | −19.71 | −5.17 | −58.59 |
| 06 | 10.49 | 10.95 | 4.80 | 2.05 | −0.21 | −26.62 |
| 07 | 15.61 | −18.21 | −19.11 | −9.00 | −10.42 | −62.73 |
| 08 | 7.40 | 0.53 | −10.08 | −2.57 | −5.68 | −29.22 |
| Promedio | −2.62 | −6.45 | −8.26 | – | −8.76 | −52.84 |
| Robusto | 8.35 | 6.96 | 5.71 | 5.675 | 4.18 | −37.08 |

Notas sobre la línea de Alemanuel:

- **Corregida (reporte de Codex):** ya no apaga ruteo ni atraque cuando no detecta un
  desvío rentable y permite asignar aunque el destino esté cerrado. Su cómputo casi se
  duplicó (35–44 min por escenario contra 16–21) y solo se probó una semilla.
- **v6:** de 16 trials completos, 9 llegaron al límite de 50 minutos; de 22, 11. El
  trial 22 quedó marcado RUNNING. Alemanuel dijo que su mejor versión corregida no la
  había subido; solo subió la rama.
- **Banco de Alemanuel:** 7 escenarios, límite de 50 minutos, Optuna, robusto.
- **Repositorio:** `alemanuel18/SimulationChallenge2026_Py_Round2`, rama
  `propuesta/alemanuel1_Round3` (v5 y optimizador hasta el 17 de octubre).

---

## 10. Entrega y repositorios

| Qué | Dónde |
|---|---|
| Desarrollo completo | `Tanktorm/Winter2Sim`, rama `claude/kind-cori-b7g371`, PR #3 (borrador) |
| Rama del equipo | `Tanktorm/Winter2Sim`, rama `ronda3` (idéntica en código, docs y resultados al 21 oct) |
| Entrega limpia | Rama `entrega-ronda3` (main + `user_strategy.py` + `r3_strategy.py` + `ENTREGA_RONDA3.md`), PR #4 (borrador) |
| Chrono v2 | Rama `propuesta/calendario-real-v2` |
| Otras ramas en Tanktorm | `claude/winte2sim-strategy-tytkek`, `handoff/estado-del-proyecto`, `propuesta/alemanuel1`, `propuesta/calendario-real`, `propuesta/replan-transito` |

- **Paquete enviado:** carpeta `response_strategies` con `__init__.py`,
  `default_strategy.py`, `strategy_validation.py` (sin cambios), `user_strategy.py` y
  `r3_strategy.py`. Se entregó como `entrega_ronda3.zip`.
- **Hash de los archivos en git:**
  - `r3_strategy.py`: blob `e181756d6c9b3ee512d464a94cc040da4f7ef68d`.
  - `user_strategy.py`: blob `7a77aadc4d67e6548e5b0f76b74f1ac7ba44d0ad`.
- **Archivos que no van en la entrega:** `ronda3` contiene además
  `adaptive_strategy.py`, `chrono_strategy.py`, `round2_strategy.py` y
  `user_strategy_ORIGINAL.py`.
- **Verificación:**
  - La configuración por defecto reproduce bit a bit v3L en r2 (curvas idénticas).
  - La rama de entrega carga v3 sin fallas en una corrida corta del escenario oficial
    (30 + 10 días, ATT 15.52).
  - Los archivos son ASCII puro.

---

## 11. La PC de Andrés y comandos

- **Carpeta:** `C:\Users\Andres Ortiz\Documents\winter\SimulationChallenge2026_Py_Round2`.
- **Remotos:** `origin` (repositorio del equipo) y `tanktorm`
  (`https://github.com/Tanktorm/Winter2Sim.git`). Rama local: `ronda3`.
- **Python:** `.\.venv\Scripts\python.exe`.
- **Velocidad de la PC:** muy lenta. Cada corrida tarda de 3.5 a 6.5 horas con 2 en
  paralelo; el default h3 tardó 411.6 minutos. La nube tarda unos 20–35 minutos sola y
  60–100 con 4 en paralelo.
- **Corrida congelada de noche:** la PC se suspendió o la consola se pausó. Se resolvió
  así:
  - `powercfg /change standby-timeout-ac 0` (revertir con `30`).
  - No hacer clic en la terminal; Enter si se pausa.
- **Cambios locales propios** (no se suben): `loss.py`, `Output/Batch/results.csv`,
  `HANDOFF.md`, `PROPUESTA_CALENDARIO.md` y carpetas de respaldo.

Comandos usados:

```powershell
git fetch tanktorm
git switch ronda3
git checkout tanktorm/claude/kind-cori-b7g371 -- response_strategies/r3_strategy.py response_strategies/user_strategy.py r3_bench.py RONDA3.md ESTADO_RONDA3.md AFINAR_R3.md resultados_nube
git add Output/R3
git commit -m "Ronda 3: ..."
git push tanktorm ronda3

.\.venv\Scripts\python.exe r3_bench.py report --dir resultados_nube
.\.venv\Scripts\python.exe r3_bench.py tune --workers 2 --scenarios a1,a2,a6 --seeds 2027 --variant "v3:" --variant "v2:phase_light_ratio=0,phase_guard_before_cycles=1"
.\.venv\Scripts\python.exe r3_bench.py run h2 r3 --seed 2026 --set detours=0 --label r3_det0
.\.venv\Scripts\python.exe main.py
```

---

## 12. Problemas técnicos en la nube y cómo se resolvieron

- **Import circular en scripts de prueba:** importar `simulation_model` antes de
  `response_strategies`.
- **Espaciado sin guardas:** explotó alrededor de Piraeus. Se resolvió con guardas,
  espera entre ajustes, tope y mínimo mayor en la medición.
- **Etiqueta mal puesta en un lote:** la etiqueta "r3" corrió la v2 nueva. Se borraron
  esas curvas y se usó `r3_p0` (phase = 0).
- **`pkill -f` mató el propio shell** (código 144): se pasó a matar por PID.
- **`slots.py` no lanzaba:** contaba la línea del shell. Se arregló revisando
  `args[1].endswith("r3_bench.py") and args[2] == "_job"`.
- **Reinicios del contenedor** (15:05 del 20 oct, 18:42 del 20 oct y 21 oct): se
  perdieron corridas en curso. Hay que mantener un monitor activo; los datos en disco
  sobreviven.
- **Clasificador de permisos caído:** hubo que reprogramar con `send_later`.
- **Carpeta temporal limpiada:** se perdieron el logo de la UVG y la plantilla PDF; el
  informe técnico salió sin escudo.

---

## 13. Documentos generados

| Documento | Contenido |
|---|---|
| `RONDA3.md` | Estado v3 (sección 0), decisión, componentes, archivos, tutorial VS Code, cómo decidir, entrega, registro, banco de Alemanuel |
| `ESTADO_RONDA3.md` | Conclusión, confusión de nombres, tablas, chrono v2, Codex, dónde está todo, cómo subir, qué entregar |
| `AFINAR_R3.md` | Cómo usar `tune`, regla de aceptación (robusto en 9 escenarios, peor caso, 2ª semilla, TEU ≥ −1%), parámetros, descartados, próximas pruebas |
| `ENTREGA_RONDA3.md` | En la rama de entrega |
| `resultados_nube/` | Curvas baseline/r3_anterior/r3_v2/r3_v3, `results.csv`, `reporte.txt` |
| Word `WSC_Simulation_Challenge_2026_UVG.docx` | Para ASONAV y patrocinadores. 8 páginas, portada UVG con solo Omar Pérez |
| PDF `Informe_Tecnico_Ronda_Final_WSC2026.pdf` | Informe técnico de 14 páginas; última versión sin nombre ni carné |
| `entrega_ronda3.zip` | Paquete de envío |

---

## 14. Decisiones y posiciones tomadas

- **Elección de la versión a entregar:** v3 sobre v5, la versión corregida, v6 y chrono
  v2, por resultados en todos los casos.
- **Marcas de agua de IA:** se revisó la petición de quitarlas. Los archivos no tienen
  ninguna (son ASCII puro) y el servicio de limpieza no estaba disponible.
- **Repositorio sin registro de IA:** se declinó crear uno nuevo sin rastro de la
  participación de la IA para presentarlo a los organizadores. Se recomendó revisar las
  bases y, si piden declararlo, hacerlo de forma honesta.
- **Herramientas en los documentos:** el Word y el PDF mencionan el uso de asistentes de
  IA (Claude Code).
- **Commits del desarrollo:** llevan la línea `Co-Authored-By` de Claude.

---

## 15. Limitaciones y próximos pasos

- Los resultados son de simulación; el escenario oculto podía diferir del banco.
- En h3 todavía se pierden unos 17 puntos entre los días 120 y 210 (recuperación tras
  el cierre).
- Solo r2, a1, a2 y a6 tienen más de una semilla.
- **Pruebas pendientes:**
  - Umbral de buque casi vacío entre 0.3 y 0.7.
  - Guarda en 0.
  - Validar todo con dos semillas.
  - Comparación en vivo contra sin modo en vivo (`r3_live0`).
- **Resultado oficial de la ronda final:** desconocido al cierre de este documento.
