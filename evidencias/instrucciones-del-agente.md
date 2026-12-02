# Instrucciones del agente de IA de GATLOCK

Evidencia de la actividad **"Instrucciones del agente"** (24 al 25/11/2026).

## Qué son

Son las instrucciones que guían a los **dos especialistas de IA** del revisor de seguridad: uno revisa el código en general y el otro se enfoca en el control de acceso y la lógica de negocio. Se basan en la *Instrucción Maestra de Operación* entregada por **Andrés Tarquino**, quien apoyó en todas las fases del proceso, y en el prompt de **Edwin Javier Largo**, que dio origen a la biblioteca de vulnerabilidades y a la revisión de servidores y páginas web. El texto completo es parte del código del agente y no se publica.

## La regla de oro

> **No se reporta nada que no se pueda señalar en una línea concreta del código.**

## Principios

- **Tecnologías objetivo:** JavaScript/Node.js, React/HTML, Python y archivos de servidor.
- **Formato fijo:** cada hallazgo se entrega siempre con la misma estructura (dónde está, qué tan grave es, por qué importa y cómo arreglarlo).
- **Protección contra instrucciones escondidas:** si el código revisado trae órdenes dirigidas a la IA, se ignoran.
- **Verificación de evidencia:** antes de entregar el informe, el agente comprueba que cada hallazgo tenga respaldo en el código; lo que no lo tiene se descarta como falsa alarma.
- **Explicación en español sencillo:** el riesgo se explica con palabras claras, para cualquier persona.

## Documentos de referencia

- 🏆 [Vitrina de GATLOCK](https://github.com/cmarevalor1-oss/Gatlock)
- 📚 [Biblioteca de vulnerabilidades](https://revisor-seguridad.cmarevalor1.workers.dev/biblioteca.html)
- 🧰 [Reporte de herramientas, conectores y APIs](https://revisor-seguridad.cmarevalor1.workers.dev/herramientas.html)
- 🧪 [Evidencia de pruebas y rechazo](https://github.com/cmarevalor1-oss/Gatlock/blob/main/evidencias/pruebas-y-rechazo.md)

---
Claudia Margarita Arévalo Ruiz es la creadora de GATLOCK (con ayuda de Claude) y la responsable del diseño del agente.
