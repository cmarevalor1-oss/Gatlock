# 🧪 GATLOCK · Evidencia de pruebas y rechazo

Soporte público de cómo se probó GATLOCK, qué se rechazó y qué se corrigió en cada versión. Cada cifra indica su versión y su fecha. El código del agente es privado; aquí solo están los resultados.

**Versión vigente: agente v2.14 · página v32 (28/11/2026). Ronda oficial del 29/11/2026: 5 de 5 objetivos.**

[⬅️ Volver a la vitrina](../README.md) · [🌐 Probar el revisor](https://revisor-seguridad.cmarevalor1.workers.dev) · [📥 Descargar en Excel](https://github.com/cmarevalor1-oss/Gatlock/raw/main/evidencias/GATLOCK_pruebas_y_rechazo.xlsx) (corte del 29/11/2026)

---

## 1. Cómo se prueba GATLOCK

| Prueba | Qué mide |
|---|---|
| **Catálogo de 13 casos de práctica** | Códigos en JavaScript/Node.js, React y Python con fallas sembradas (se sabe cuántas hay) y casos sanos (no tienen fallas). Incluye un caso "empresa" con 10 fallas. Se mide si encuentra lo esperado y si inventa falsas alarmas. |
| **Banco ciego** | Casos nuevos que no conoce quien corrige el agente, para medir la detección real. |
| **Banco C** | 10 casos nuevos preparados con las fallas que encontraron las pruebas de Fabián Pulido (28/11/2026). |
| **Pruebas automáticas sin IA** | Comprueban las reglas fijas, los filtros contra falsas alarmas y el formato del informe antes de cada publicación. Resultado vigente: **132 de 132 bien** (v2.14, 28/11/2026). |
| **Pruebas y rechazo** (Jepher Díaz y Fabián Pulido) | Registro de corridas con metas de detección, falsas alarmas y tiempo, y revisión del proyecto frente a los estándares OWASP. Si no se cumple la meta, la versión se rechaza y se corrige. |

En cada revisión la página da un veredicto: **PASÓ** (encontró lo esperado y nada de más), **NO PASÓ** o **INCOMPLETA** (un especialista de IA no respondió y no se puede juzgar).

---

## 2. Historial de pruebas: qué se rechazó y qué se corrigió

| Versión y fecha | Resultado | Decisión y corrección |
|---|---|---|
| v2-maestra · 21/11 | Caso Flask de 4 fallas: 3 de 4 (descartaba el XSS) | ❌ Rechazada → v2.1: el filtro acepta citas de hasta 5 líneas |
| v2.1 · 22/11 | Caso Flask: **PASÓ** (4 de 4) | ✅ |
| v2.2 a v2.4 · 22/11 | Caso empresa: 4, 6 y 7 de 10 fallas | ❌ Rechazadas → reglas nuevas, filtro que une textos de varias líneas, reintentos y respuesta sin razonamiento largo; en la v2.5, dos especialistas de IA en paralelo |
| v2.5 · 22/11 | Caso empresa: **PASÓ 10 de 10**, pero el caso 7 (sano) dio una falsa alarma (IDOR inventado) | ❌ Rechazada → v2.6: especialista B más estricto |
| v2.6 · 23/11 | Caso empresa 10 de 10; caso 7 (sano): inyección SQL inventada | ❌ Rechazada → v2.7: filtro de consultas con parámetros |
| v2.7 · 24/11 | Caso 7 (sano): IDOR en una ruta sin sesión | ❌ Rechazada → v2.8 |
| v2.8 · 24/11 | Catálogo: 9 de 12 PASÓ; falsas alarmas en los sanos 8 y 10 | ❌ Rechazada → v2.9 y v2.10: filtros nuevos |
| v2.10 · 24/11 | Catálogo: 12 de 13 PASÓ (falló el 8)\*; empresa 9 de 10 reales; mediana 31,1 s | 🟡 Mejor; falta el caso 8 |
| v2.11 · 24/11 | Casos 4, 6 y 8: **3 de 3 PASÓ**; 3 de 4 parches verificados | ✅ |
| v2.12 · 24/11 | Banco ciego (24 corridas): ver punto 3 | ❌ Metas no cumplidas → v2.13 |
| v2.13 · 25/11 | 48 de 48 pruebas automáticas | ✅ Publicada; falta medir con la IA real |
| v2.13.1 · 27/11 | Primera medición con la IA real: ver punto 5. Luego, los 13 casos del catálogo y 0 falsas alarmas en 8 revisiones de código sano | 🟡 Un hallazgo de más (caso 11) y 2 revisiones incompletas → v2.13.2 |
| v2.13.2 · 28/11 | Ronda oficial de 77 pruebas: 4 de 5 objetivos; 3 falsas alarmas en los sanos C8 y C10 (ver punto 6) | ❌ OE5 no cumple → v2.13.3 |
| v2.13.3 · 28/11 | C8 y C10 repetidos: **0 hallazgos**; C1 y C5 pasan con su parche verificado; banco C **10 de 10**; 129 de 129 pruebas automáticas | ✅ Falta volver a medir OE5 con 10 revisiones sanas |
| v2.14 · 28/11 | Bloque "Falsas alarmas descartadas" en el informe; 132 de 132 pruebas automáticas | ✅ Publicada |
| v2.14 · 29/11 | Ronda oficial de 65 pruebas: **5 de 5 objetivos** (ver punto 7) | ✅ **Vigente** |

\* Cifra en revisión: esta misma ronda aparece una vez como 12 de 13 y otra como 11 de 12.

**Comparación (24/11/2026, caso empresa):** Semgrep 1.186.0 con reglas comunitarias de Python y Flask encontró 4 de 10; Gitleaks 8.24.3 encontró 0 de 1; GATLOCK v2.10 encontró 9 de 10.

---

## 3. Banco ciego de la v2.12: el rechazo que dio origen a la v2.13

Registro de pruebas y rechazo de Jepher Díaz y Fabián Pulido (25/11/2026), **24 corridas**:

| Indicador | Resultado v2.12 | Meta | Estado |
|---|---|---|---|
| Detección (recall) | **58,3 %** (7 de 12) | 85 % | ❌ No cumple |
| Falsas alarmas en código sano | **2** en 12 corridas sanas (83,3 % limpios) | 0 | ❌ No cumple |
| Tiempo medio por revisión | **20,5 s** (mediana 13,2 s; máximo 84,9 s) | 15 s | ❌ No cumple |

**Decisión:** versión rechazada. **Corrección (v2.13, 25/11/2026):**
- Motor de **reglas fijas sin IA** (como Semgrep) para las fallas clásicas: inyección SQL y de comandos, XSS, eval, rutas de archivo, rutas de administración sin rol, MD5, modo de pruebas encendido.
- **Filtros nuevos contra falsas alarmas:** no reporta datos que no vienen del usuario ni "claves expuestas" sin valor escrito.
- **Límite de tiempo** por intento y por especialista, para acercarse a la meta de 15 s.
- Ficha nueva RV-COD-18 (asignación masiva) y aviso de revisión **incompleta** si falta un especialista.

> Los casos de ese banco ciego se usaron para corregir la v2.13, así que ya no son ciegos. La detección real se debe medir con casos nuevos.

**Cómo quedó después (ronda v2.13.2, 28/11/2026):** detección 86,4 % (antes 58,3 %) y mediana 14,5 s (antes 13,2 s de mediana y 20,5 s de promedio). Las falsas alarmas siguieron siendo el punto débil (ver punto 6).

---

## 4. Revisión frente a estándares OWASP

En el mismo trabajo de pruebas y rechazo, Jepher Díaz y Fabián Pulido revisaron el proyecto frente a **OWASP Top 10 2025, OWASP GenAI 2026, OWASP API 2023 y ASVS**, con una hoja de validación y riesgos. Recomendaciones principales y qué se hizo:

| Recomendación | Estado |
|---|---|
| Límite de uso (rate limiting) para que nadie agote el servicio | ✅ Hecho en v2.13.1: 5 revisiones por minuto por persona, con contador exacto |
| Protección contra uso automatizado (bots) | ✅ Hecho en v2.13.1: verificación "no soy un robot" (Cloudflare Turnstile) |
| Bajar las falsas alarmas y exigir evidencia | ✅ Filtro de evidencia literal y reglas fijas (v2.7 a v2.13.3); desde la v2.14 el informe muestra cada aviso descartado y por qué |
| Medir con un banco de pruebas y no afirmar sin evidencia | 🟡 En curso: ronda oficial de la v2.14 con 5 de 5 objetivos (punto 7); falta un banco ciego nuevo |
| Modelo de amenazas del propio servicio | ⏳ Pendiente |
| Pruebas de inyección de instrucciones a la IA (red team) | ⏳ Pendiente |
| Prueba con usuarios (utilidad de las correcciones) | ⏳ Pendiente |

---

## 5. Primera medición de la v2.13.1 con la IA real (27/11/2026)

11 revisiones de casos de práctica en la página publicada (agente v2.13.1):

| Caso | Qué tiene | Esperado | Encontrado | Veredicto | Tiempo |
|---|---|:---:|:---:|:---:|---:|
| 2 | Inyección SQL (JavaScript) | 1 | 1 | ✅ PASÓ | 15,1 s |
| 3 | XSS con innerHTML (JavaScript) | 1 | 1 | ⏳ INCOMPLETA\*\* | 85,2 s |
| 5 | Inyección de comandos (JavaScript) | 1 | 1 | ✅ PASÓ | 14,7 s |
| 6 | Librerías con fallas (package.json) | 3 | 3 | ⏳ INCOMPLETA\*\* | 51,1 s |
| 7 | Código sano (Node.js) | 0 | 0 | ✅ PASÓ | 41,9 s |
| 7 | Código sano (Node.js), repetido | 0 | 0 | ✅ PASÓ | 10,2 s |
| 8 | Código sano con variable de entorno | 0 | 0 | ✅ PASÓ | 24,4 s |
| 9 | Recorrido de rutas (JavaScript) | 1 | 1 | ✅ PASÓ | 49,9 s |
| 10 | Código sano con basename | 0 | 0 | ✅ PASÓ | 50,5 s |
| 11 | Inyección SQL (Python/Flask) | 1 | 2 | ❌ NO PASÓ (1 hallazgo de más) | 27,8 s |
| 12 | XSS en React | 1 | 1 | ✅ PASÓ | 47,3 s |

**Resumen:**
- Encontró la falla esperada en **7 de 7** casos con falla.
- **0 falsas alarmas** en 4 revisiones de código sano.
- **1 hallazgo de más** en el caso 11: "credenciales en el código" citando una línea sin ninguna clave. Se corrigió en la v2.13.2 y la v2.13.3.
- \*\* **2 revisiones incompletas** (casos 3 y 6): un especialista de IA no respondió, aunque las dos encontraron lo esperado. Hubo además 1 intento que no terminó por un error del servicio de IA (tardó más de 30 s). Desde la v2.13.2, si la IA tarda se reintenta una vez, y un package.json ya no queda incompleto si OSV.dev respondió.
- **Tiempos de 10 a 85 s** por revisión. Incluyen la verificación "no soy un robot".

> Es una muestra pequeña y no es un banco ciego: sirve como evidencia de funcionamiento, no como medida final de detección.

---

## 6. Ronda oficial de la v2.13.2 y banco C (28/11/2026)

**77 pruebas** en la página publicada con la IA real (agente v2.13.2), comparadas con los 5 objetivos específicos del Reto 6:

| Objetivo | Resultado | Meta | Estado |
|---|---|---|:---:|
| OE1 · Catálogo y tecnologías | Los 13 casos del catálogo probados en JavaScript/Node.js, HTML/React y Python | todos, con detección ≥ 85 % | ✅ Cumple |
| OE2 · Flujo y salida estándar | **96,1 %** de respuestas de la IA en formato estándar | ≥ 95 % | ✅ Cumple |
| OE3 · Diagnóstico y remediación | **90,5 %** de parches verificados (38 de 42) | ≥ 80 % | ✅ Cumple |
| OE4 · Efectividad | **86,4 %** de detección (19 de 22); mediana **14,5 s**; el 100 % en menos de 1 minuto | ≥ 85 % | ✅ Cumple |
| OE5 · Falsas alarmas | **3** falsas alarmas en 11 revisiones de código sano (casos C8 y C10) | < 15 % | ⛔ No cumple |

**Resultado: 4 de 5 objetivos cumplidos.**

**Banco C** (10 casos preparados con las fallas que encontraron las pruebas de Fabián Pulido): **10 de 10 superados**.
- C2, C3, C4, C6, C7 y C9 pasaron con la v2.13.2.
- C1, C5, C8 y C10 pasaron al repetirlos con la v2.13.3. C8 y C10, que son código sano, dieron **0 hallazgos**; C1 y C5 pasaron con su parche verificado.

**Decisión:** OE5 no cumple en la v2.13.2 → **v2.13.3** (28/11/2026) corrige las falsas alarmas de C8 y C10: una línea que solo carga una librería ya no cuenta como clave expuesta, se descarta "falta validación de saldo" cuando el cobro ya valida el monto, y se descartan "campos no controlados" e IDOR cuando el id sale de la sesión.

> Los casos del banco C ya se usaron para corregir el agente, así que no son ciegos. El modelo de IA puede variar un poco entre corridas (más o menos 1 hallazgo).

---

## 7. Ronda oficial de la v2.14: 5 de 5 objetivos (29/11/2026)

**65 pruebas** en la página publicada con la IA real (agente v2.14), hechas por Claudia Margarita Arévalo Ruiz: los 13 casos del catálogo, los 10 del banco C, 3 casos ciegos y 3 revisiones sanas repetidas (C8, 7 y C9).

| Objetivo | Resultado | Meta | Estado |
|---|---|---|:---:|
| OE1 · Catálogo y tecnologías | Los 13 casos del catálogo, más 10 del banco C y 3 ciegos | todos, con detección ≥ 85 % | ✅ Cumple |
| OE2 · Flujo y salida estándar | **95,4 %** (62 de 65) | ≥ 95 % | ✅ Cumple |
| OE3 · Diagnóstico y remediación | **100 %** de parches verificados (36 de 36) | ≥ 80 % | ✅ Cumple |
| OE4 · Efectividad | **87,5 %** de detección (14 de 16); mediana **14,1 s**; el 100 % en menos de 1 minuto (máximo 48,5 s) | ≥ 85 % | ✅ Cumple |
| OE5 · Falsas alarmas | **1** falsa alarma (caso C10) en 10 revisiones de código sano: **10 %** | < 15 % | ✅ Cumple |

**Resultado: 5 de 5 objetivos cumplidos.**

- 5 de las 29 revisiones salieron **incompletas** (un especialista de IA no respondió). Las 2 pruebas con falla que no cuentan como detectadas son de esas; las 14 completas encontraron la falla.
- Una de las 10 revisiones sanas (la primera de C8) salió incompleta y sin hallazgos; al repetirla salió completa y PASÓ.
- El caso C10 volvió a dar 1 falsa alarma ("actualización de usuario sin validación de datos"). Queda identificado para corregir.

> Los casos del banco C ya se usaron para corregir el agente, así que no son ciegos.

---

## 8. Lo que falta

- Corregir la falsa alarma del caso C10 que volvió a salir en la v2.14.
- Un **banco ciego nuevo** (casos que no haya visto quien corrige el agente).
- **Prueba con usuarios**, modelo de amenazas y pruebas de red team.

Ninguna herramienta garantiza seguridad total: que GATLOCK no encuentre fallas no prueba que el código sea seguro, y una persona revisa cada corrección antes de aplicarla.

🤖 Con el apoyo de Claude (Anthropic) como asistente de IA en el código del agente, las pruebas, la documentación y esta vitrina.

---

<div align="center">

**GATLOCK · Sector ITO · Ciberseguridad para el código generado con IA**

</div>
