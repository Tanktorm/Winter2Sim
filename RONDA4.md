# Versión 4 de la estrategia (después de la competencia)

Archivo: `response_strategies/r4_strategy.py`. `user_strategy.py` ahora lo usa.
Para volver a la versión 3, cambia en `user_strategy.py` la línea
`from . import r4_strategy as r3_strategy` por `from . import r3_strategy`.

## Qué se tomó de los equipos ganadores

| Idea (de qué equipo) | Qué se hizo | Resultado |
|---|---|---|
| Saltar o rodear un puerto cerrado, "turn back before a closed section" (1.er lugar) | Nueva maniobra `skip` | Se queda, con una regla de seguridad |
| Replanificar la carga a bordo con poca ganancia (≥ 0.25 días, 2.º lugar) | Umbral de 1.0 a 0.5 días | Descartado: h3 +11.85 puntos |
| Rediseñar toda la red al inicio (1.er lugar) | No se hizo | Nuestro ritmo en periodos tranquilos ya es ~7 % mejor que la línea base, como el suyo |

## La maniobra nueva: recortar la sección cerrada

En la versión 3 los barcos rodeaban los **tramos lentos**, pero ante un **puerto cerrado**
se quedaban esperando hasta que reabriera. En la versión 4, mientras dura el cierre, los
barcos del servicio van de una escala anterior a una posterior por tramos existentes:

- si los puertos vecinos están conectados, solo se salta el puerto cerrado;
- si no lo están, el barco "da la vuelta" antes de la parte cerrada. Por ejemplo, el S7 va
  de Jebel Ali a Colombo sin entrar a Piraeus.

Protecciones:

- Ninguna reserva puede empezar ni terminar en una escala recortada.
- La carga a bordo que iba a esas escalas se baja antes y se vuelve a reservar desde ahí.
  Así nunca termina en un puerto equivocado.
- **Regla de la carga varada.** Recortar deja esperando a la carga que usa esas escalas.
  30 días antes del cierre se mide qué parte de la carga reservada del servicio las usa.
  Si `porcentaje × días de cierre > 8`, no se recorta y se espera como en la versión 3.
  Sin esta regla, el cierre del hub de Singapur (a2) perdía 21 puntos y el de Tanger Med
  de 40 días (h3) perdía 4.
- Nunca se mezcla con un desvío por tramo lento del mismo servicio (gana el desvío).

Parámetros nuevos (`WSC_R3_<NOMBRE>` para probar): `skip`, `skip_min_closure_days`,
`skip_min_gain_days`, `skip_lead_days`, `skip_max_calls`, `skip_max_share`,
`skip_max_share_days`, `skip_check_days`.

## Resultados (semilla 2026, pérdida, menor es mejor)

| Escenario | Cierre | v3 | v4 | Diferencia | ¿Recortó? |
|---|---|---|---|---|---|
| r2 | Piraeus 14 d, Tianjin 7 d | −28.61 | −30.64 | −2.03 | Sí (S7, S9) |
| a5 | Piraeus 11 d | −58.59 | −59.31 | −0.72 | Sí (S7) |
| a2 | Singapur 18 d (hub) | −35.25 | −35.62 | −0.37 | No |
| a3 | New Jersey 14 d | −108.86 | −107.43 | +1.43 | No |
| h3 | Tanger Med 40 d | −4.26 | −1.01 | +3.25 | No |
| a7 | Tianjin 20 d | −62.73 | −61.49 | +1.24 | No |

a5 y a7 se midieron con versiones casi finales del código, con las mismas decisiones de
recorte.

**Lectura honesta.** Donde recorta (cierres cortos), mejora un poco. Donde no recorta, la
estrategia hace lo mismo que la v3, y las diferencias de ±1 a 3 puntos son **ruido del
simulador**: cambios mínimos en el orden de los cálculos alteran el resultado. En promedio,
la v4 **no es claramente mejor** que la v3. Para afirmarlo hacen falta más semillas
(2027 y 2028) en todos los escenarios.

## Cómo probarla en tu PC

```powershell
.\.venv\Scripts\python.exe r3_bench.py run r2 r3 --label v4
.\.venv\Scripts\python.exe r3_bench.py run r2 r3 --label v4_sin_skip --set skip=0
```

Con `--set skip=0` la v4 se comporta como la v3.
