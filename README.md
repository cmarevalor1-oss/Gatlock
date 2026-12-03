<div align="center">

# 🐱‍👤 GATLOCK
### El revisor de seguridad con IA para el código que hoy escribe la IA

**Encuentra la falla. La explica. Te entrega el arreglo. En segundos.**

`Agente v2.14` · `Página v32` · `Demo Day · 3 de diciembre de 2026`

[🌐 Ver GATLOCK en acción](https://gatlock-seguridad.ai.studio/) · [💬 Hablar con GATLOCK](https://agent.jotform.com/01a1ff72a1a870008745db19e4838d0fa34a) · [📚 Biblioteca de vulnerabilidades](https://revisor-seguridad.cmarevalor1.workers.dev/biblioteca.html)

<a href="https://github.com/cmarevalor1-oss/Gatlock/raw/main/evidencias/GATLOCK_pruebas_y_rechazo.xlsx"><img src="https://img.shields.io/badge/%F0%9F%93%A5%20Descargar-Evidencia%20de%20pruebas%20(Excel)-1D6F42?style=for-the-badge" alt="Descargar evidencia de pruebas en Excel"></a>
<a href="https://github.com/cmarevalor1-oss/Gatlock/raw/main/demo-day/GATLOCK_finanzas_semana6.xlsx"><img src="https://img.shields.io/badge/%F0%9F%93%A5%20Descargar-Finanzas%20y%20costos%20(Excel)-1D6F42?style=for-the-badge" alt="Descargar finanzas y costos en Excel"></a>

</div>

---

## El problema

La IA escribe código cada vez más rápido. Pero rápido no es lo mismo que seguro.
Una contraseña olvidada dentro del código, un formulario que deja leer toda la base de datos o una librería vieja con fallas conocidas bastan para abrir la puerta a un robo de datos. Y casi nadie revisa ese código antes de publicarlo.

## La solución: GATLOCK

GATLOCK es un agente de IA que revisa el código **sin ejecutarlo** y, por cada problema que encuentra, te dice:

| | |
|---|---|
| 🔎 **Dónde está** | La línea y el fragmento exacto que causa la falla |
| ⚠️ **Qué tan grave es** | Crítica, Alta o Media, y si está Confirmada o es Condicional |
| 🧠 **Por qué importa** | El riesgo explicado en palabras claras, con su ficha CWE y OWASP Top 10:2025 |
| 🛠️ **Cómo arreglarlo** | El código corregido, listo para revisar y aplicar |
| ✅ **Si el arreglo funcionó** | Con el botón **Verificar parche** |
| 🧹 **Qué descartó y por qué** | Cada falsa alarma que filtró, con su línea y el motivo (nuevo en la v2.14) |

Revisa **JavaScript / Node.js, HTML / React y Python**, además de archivos de servidor (nginx, Apache, Dockerfile, .env). Y también revisa **páginas web publicadas**.

---

## Resultados medidos, sin maquillar

<div align="center">

| 🏆 **9 de 10** | 🎯 **5 de 5** | ✅ **87,5 %** | ⚡ **~14 s** |
|:---:|:---:|:---:|:---:|
| fallas sembradas encontradas en una app bancaria de prueba · v2.10, 24/11/2026 | objetivos del Reto 6 cumplidos · v2.14, 29/11/2026 | de las pruebas con falla detectadas (14 de 16) · v2.14, 29/11/2026 | mediana por revisión (65 pruebas) · v2.14, 29/11/2026 |

</div>

> **En el mismo caso bancario, Semgrep 1.186.0, una herramienta profesional de referencia, encontró 4 de 10 (24/11/2026, reglas comunitarias de Python y Flask). GATLOCK v2.10 encontró 9.**

**Ronda oficial con la IA real (agente v2.14, 29/11/2026, 65 pruebas en la página publicada) frente a los 5 objetivos del Reto 6:**

| Objetivo | Resultado | Meta | Estado |
|---|---|---|:---:|
| OE1 · Catálogo y tecnologías | 13 de 13 casos del catálogo probados (JavaScript/Node.js, HTML/React, Python), más los 10 del banco C y 3 casos ciegos | todos, con detección ≥ 85 % | ✅ |
| OE2 · Flujo y salida estándar | 95,4 % de respuestas de la IA en formato estándar (62 de 65) | ≥ 95 % | ✅ |
| OE3 · Diagnóstico y remediación | 100 % de parches verificados (36 de 36) | ≥ 80 % | ✅ |
| OE4 · Efectividad | 87,5 % de detección (14 de 16); mediana 14,1 s y el 100 % en menos de 1 minuto | ≥ 85 % | ✅ |
| OE5 · Falsas alarmas | 1 en 10 revisiones de código sano (10 %, caso C10) | < 15 % | ✅ |

> **5 de 5 objetivos cumplidos con la versión vigente.** En la ronda anterior (v2.13.2, 28/11/2026) eran 4 de 5: OE5 tenía 3 falsas alarmas en 11 revisiones sanas, que se corrigieron en la v2.13.3. De las 29 revisiones de esta ronda, 5 salieron incompletas porque un especialista de IA no respondió; las 2 pruebas con falla que no cuentan como detectadas son de esas. Los casos del banco C se prepararon con las fallas que encontraron las pruebas de Fabián Pulido y ya se usaron para corregir el agente, así que no son ciegos.
>
> 🧪 **[Ver la evidencia completa de pruebas y rechazo](evidencias/pruebas-y-rechazo.md)** · 📥 **[Descargar en Excel](https://github.com/cmarevalor1-oss/Gatlock/raw/main/evidencias/GATLOCK_pruebas_y_rechazo.xlsx)** (corte del 29/11/2026): cómo se prueba, qué se rechazó en cada versión, el banco ciego de la v2.12, la revisión frente a OWASP y las rondas oficiales de la v2.13.2 y la v2.14.

### Casos de éxito

**1. App bancaria con 10 fallas escondidas** · 🔴 Crítica
Encontró 9 (v2.10, 24/11/2026): datos manipulables para ejecutar órdenes, transferencias y reportes que dejaban leer la base de datos, contraseñas guardadas con un método débil, documentos de otros usuarios a la vista, una clave por defecto, el modo de pruebas encendido, registros con datos sensibles y subida de archivos sin control. Además reconoció 2 protecciones que el código sí tenía bien hechas.

**2. Contraseña escrita dentro del código** · 🔴 Crítica
Detectada (v2.10). Arreglo propuesto: guardar la clave aparte, en una variable de entorno.

**3. Formulario que dejaba leer toda la base de datos (inyección SQL)** · 🔴 Crítica
Detectado en JavaScript y también en Python (v2.10). Arreglo: consultas seguras con parámetros.

**4. Página que dejaba meter código malicioso (XSS)** · 🟠 Alta
Detectada en JavaScript y en React. Arreglo: mostrar el texto del usuario como texto, sin ejecutarlo.

**5. Lista de usuarios visible para cualquiera** · 🟠 Alta
Una función entregaba los datos de todos sin comprobar si quien pedía era administrador (v2.10).

**6. Comandos peligrosos y archivos fuera de lugar** · 🟠 Alta
Un atacante podía ejecutar órdenes en el servidor o abrir archivos privados cambiando la ruta (ambos detectados con la v2.10).

**7. Librerías viejas con fallas conocidas** · 🟠 Alta / 🟡 Media
Consultó OSV.dev, la base de datos de Google, y encontró 12 fallas conocidas en 3 librerías (lodash, jsonwebtoken y express), con la versión exacta a la que hay que actualizar.

**8. Código sano, casi sin falsas alarmas** · ✅
En 8 revisiones de código sano con la v2.13.1 (27 y 28/11/2026) no inventó problemas e incluso señaló lo que estaba bien hecho. En la ronda oficial de la v2.14 (29/11/2026) dio 1 falsa alarma en 10 revisiones de código sano (10 %).

---

## Novedades de la versión 2.14 (28/11/2026)

- 🧹 **Falsas alarmas a la vista.** El informe muestra cada aviso que el agente descartó, en qué línea y por qué (por ejemplo: "el dato no viene del usuario" o "el código que citó la IA no existe en esa línea").
- 📊 **Resultado verificado del equipo.** Los indicadores de la página muestran los 5 objetivos con la ronda oficial de pruebas (v2.14, 29/11/2026: 5 de 5), con versión y fecha, y no solo las pruebas guardadas en el navegador de quien la abre.
- 📄 **Guardar como PDF** también funciona cuando el revisor se abre dentro de la web GATLOCK.
- 🎙️ **La voz de GATLOCK** en la web es la misma del video (voz Jaider de ElevenLabs).
- ✅ **132 de 132** pruebas automáticas bien antes de publicar.

## Novedades de las versiones 2.13.2 y 2.13.3 (28/11/2026)

Correcciones con las pruebas de Fabián Pulido, la medición de la v2.13.1 y el banco C:

- ⚙️ **Reglas fijas nuevas:** XSS reflejado en la respuesta, **SSRF** (ficha nueva RV-COD-19), cambio de datos de otro usuario con el id que manda el usuario (IDOR) y contraseña fija comparada con un texto.
- 🧹 **Menos falsas alarmas:** lista blanca en ORDER BY, ids que salen de la sesión, "claves" sin ningún valor secreto, una línea que solo carga una librería y cobros que ya validan el monto.
- 🩹 **Parches más confiables:** si el arreglo de la IA conserva la falla, el informe entrega el arreglo probado de la regla fija, y "Verificar parche" lo comprueba.
- 🔁 Una misma falla dicha dos veces cuenta una vez; si la IA tarda, se reintenta una vez; un package.json ya no queda "incompleto" si OSV.dev respondió.

## Novedades de las versiones 2.13 y 2.13.1 (25 y 27/11/2026)

- ⚙️ **Reglas fijas, sin IA, como Semgrep.** Buscan al instante patrones conocidos (inyección SQL y de comandos, XSS, eval, rutas de archivo, rutas de administración sin rol, contraseñas con MD5, modo de pruebas encendido y más). Si la IA encuentra lo mismo, la falla queda confirmada por las dos.
- ⏱️ **Más rápido.** Límite de tiempo por revisión y el segundo especialista solo entra cuando el código tiene sesiones, archivos, dinero o administración.
- 🛡️ **Protección contra abuso.** Cada persona puede hacer hasta 5 revisiones por minuto, con un contador exacto.
- 🤖 **Verificación "no soy un robot"** (Cloudflare Turnstile). Casi siempre es invisible; si hace falta, aparece una casilla abajo a la derecha.
- 👥 **"¿Quién hace la prueba?"** Se escoge el nombre de la lista del equipo y queda en cada informe.

### Lo que ya traía

- 🤝 **Dos especialistas de IA trabajando a la vez.** Uno caza inyecciones, claves y configuración; el otro, fallas de control de acceso, operaciones con dinero, archivos y rutas de administración.
- 🧹 **Filtro contra falsas alarmas.** Solo reporta lo que tiene evidencia real en el código.
- 🔑 **Detector de claves y contraseñas expuestas.**
- 📦 **OSV.dev en vivo con doble comprobación.** Dice qué librerías tienen fallas conocidas y a qué versión actualizar, y antes de recomendarla la vuelve a verificar (hasta 3 veces).
- ✅ **Botón "Verificar parche".** Comprueba si la corrección realmente cerró la falla.
- 🌐 **Escáner pasivo de páginas web.** Revisa HTTPS, cabeceras de seguridad, cookies, CORS y librerías, sin atacar el sitio.
- 📚 **Biblioteca de 38 vulnerabilidades**, cada una con su ficha CWE, OWASP Top 10:2025, corrección y forma de comprobarla.

### Inspirado en herramientas de referencia de la industria

| Herramienta de referencia | Cómo lo cubre GATLOCK |
|---|---|
| Semgrep | Reglas fijas propias + dos especialistas de IA |
| Gitleaks | Detector de claves propio |
| OSV-Scanner | Integrado (OSV.dev en vivo) |
| Trivy | OSV.dev + revisión de archivos de servidor |
| OWASP ZAP (modo pasivo) | Escáner pasivo de páginas web: cabeceras, cookies, CORS, formularios y errores |
| Nuclei | Cobertura parcial: reconoce librerías JavaScript con fallas conocidas (CVE) sin enviar ataques; no ejecuta las plantillas de Nuclei |
| Greenbone | Fuera de alcance: escanea redes y dispositivos y debe instalarse dentro de la red |

---

## El ecosistema GATLOCK

| | |
|---|---|
| 🌐 **Web GATLOCK** | La presentación del proyecto: [gatlock-seguridad.ai.studio](https://gatlock-seguridad.ai.studio/) |
| 🧠 **Revisor de código** | El agente que analiza el código y las páginas web |
| 💬 **GATLOCK, el asistente** | Conversa contigo sobre seguridad en código hecho con IA: [abrir chat](https://agent.jotform.com/01a1ff72a1a870008745db19e4838d0fa34a) |
| 📚 **Biblioteca** | [38 fichas de vulnerabilidades](https://revisor-seguridad.cmarevalor1.workers.dev/biblioteca.html) |
| 🧰 **Reporte de herramientas** | [Qué herramientas, conectores y APIs usa](https://revisor-seguridad.cmarevalor1.workers.dev/herramientas.html) |
| 🎤 **Material del Demo Day** | [Videos, pitch y finanzas que vieron los jurados](demo-day/) |
| 💰 **Costos de la startup (Gemini)** | Conversación con Gemini que el equipo usó para estimar los costos de lanzar la startup en Colombia (24/11/2026): [ver en Gemini](https://gemini.google.com/share/a9d21247ba75) |
| 📊 **Finanzas del proyecto (Excel)** | Precio, proyección de 12 meses, costos y escenarios (semana 6): [descargar Excel](https://github.com/cmarevalor1-oss/Gatlock/raw/main/demo-day/GATLOCK_finanzas_semana6.xlsx) · [ver resumen](demo-day/LEEME.md#modelo-de-negocio-y-finanzas-semana-6) |

---

## Cómo se hizo el video

El video de presentación de GATLOCK se armó con estas herramientas:

| Herramienta | Para qué se usó |
|---|---|
| 🎙️ **ElevenLabs** | La voz en off del gato. La versión final usa la voz **Jaider** (en una primera versión se usó ttsmaker). La web usa la misma voz |
| 🎬 **Kling** | La animación del gato entrando al túnel de código |
| 🤖 **Claude Code** | La edición en el computador: unir las escenas con la voz, arreglar el inicio en negro y sacar una versión compatible con cualquier reproductor |
| 🌐 **Google AI Studio** | Las tomas de la [web GATLOCK](https://gatlock-seguridad.ai.studio/) que aparecen en el video |
| ▶️ **VLC** | La reproducción y revisión del video |

---

## Transparencia

- GATLOCK hace análisis estático: no ejecuta el código ni lanza ataques.
- Los resultados vienen de pruebas internas del prototipo (versiones 2.10 a 2.14, noviembre de 2026); cada cifra indica su versión y su fecha. Las cifras de los 5 objetivos son de la v2.14 (29/11/2026). Falta un banco ciego nuevo con casos que no haya visto quien corrige el agente, y la prueba con usuarios.
- Ninguna herramienta garantiza seguridad total. Una persona revisa cada corrección antes de aplicarla.

---

## ¿Quieres GATLOCK para tu equipo o empresa?

El código fuente es privado. GATLOCK está disponible para **licencias, pilotos con empresas y alianzas**.

💼 **Contacto comercial:** [LinkedIn](https://www.linkedin.com/in/cmar2026)

---

## El equipo

GATLOCK (Revisor IA de Seguridad de Código) es un proyecto del grupo del Reto 6, Sector ITO.

**Líderes del proyecto**
- **Carlos Ibáñez** (profesor): nos dio las pautas para culminar con éxito el proyecto.
- **Andrés Tarquino**: apoyó en todas las fases del proceso: entregó la *Instrucción Maestra de Operación* y elaboró el objetivo general y los objetivos específicos.

**Creadora de GATLOCK**
- **Claudia Margarita Arévalo Ruiz**: creó GATLOCK con la ayuda de Claude (Anthropic) y es la responsable del diseño del agente. También mantiene este repositorio.

| Rol | Integrantes |
|---|---|
| Repositorio en GitHub (subir el código y verificar que corra) | Camilo Andrés Miranda Fuentes y Claudia Margarita Arévalo Ruiz |
| Auditoría de repositorios GitHub | Camilo Andrés Miranda Fuentes |
| Documentación | Jorge Enrique Ladrón de Guevara López y Miguel Caicedo |
| Integración y desarrollo | Edwin Javier Largo y Claudia Margarita Arévalo Ruiz |
| Pruebas y rechazo | Jepher Díaz y Fabián Pulido |
| Revisión final | Todo el equipo: Carlos Fabián Vargas Medina, Jaime Granados, Javier Alfonso Morán Rodríguez, Jorge Andrés Sánchez, José William Medina Rodríguez, Mauricio Rodríguez Barrero, Orlando Chaparro Herrera y Yesenia Ballestas, junto con los demás integrantes |
| Observador | Johan Alfonso |

**Aportes destacados**
- **Camilo Andrés Miranda Fuentes**: desarrolló la auditoría de repositorios GitHub. El agente revisa un repositorio completo a partir de su dirección y rama, conectado a un segundo servicio de análisis en Python (en desarrollo, en una línea de versiones aparte).
- **Edwin Javier Largo**: el prompt que dio origen a la biblioteca de vulnerabilidades basada en las herramientas del agente, y a la revisión de servidores y páginas web, no solo de código.
- **Jepher Díaz y Fabián Pulido**: la hoja de pruebas y rechazo (banco ciego) que midió los resultados reales del agente. Las fallas que encontró Fabián dieron origen al banco C y a las correcciones de la v2.13.2 y la v2.13.3.

🤖 Con el apoyo de Claude (Anthropic) como asistente de IA en el código del agente, las pruebas, la documentación y esta vitrina.

<div align="center">

**GATLOCK · Sector ITO · Ciberseguridad para el código generado con IA**

© 2026 · Todos los derechos reservados

</div>

---

**© 2026 Claudia Margarita Arévalo Ruiz y equipo GATLOCK. Todos los derechos reservados.** Este repositorio es solo para consulta y evaluación: no se permite copiar, redistribuir ni usar GATLOCK con fines comerciales sin autorización escrita (ver [LICENSE](LICENSE)). El revisor público funciona en modo demostración; para usarlo, solicita un código de acceso a su creadora.
