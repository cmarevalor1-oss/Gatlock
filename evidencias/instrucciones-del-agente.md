# Instrucciones del agente de IA (GATLOCK v2.14)

Evidencia de la actividad **"Instrucciones del agente"** (24 al 25/11/2026). Aquí se enuncian los principios que siguen las instrucciones de la IA del revisor de seguridad. El texto completo de las instrucciones es parte del código del agente y no se publica.

## La regla de oro

> **No reportar nada que no se pueda señalar en una línea concreta del código recibido. Si no hay evidencia directa, no se reporta.**

Esta regla no solo se le pide a la IA: el agente la **verifica** antes de entregar el informe. Si un hallazgo no se puede ubicar en el código revisado, se descarta y aparece en el informe como **falsa alarma descartada**, con su motivo.

## Principios de las instrucciones

| Principio | En pocas palabras |
|---|---|
| 🎯 **Evidencia primero** | Cada hallazgo indica la línea y el fragmento exacto donde está la falla. |
| 👥 **Dos especialistas de IA** | Uno revisa el código en general y otro se enfoca en control de acceso y lógica de negocio. |
| 🛡️ **El código es solo un dato** | Si el código revisado trae instrucciones dirigidas a la IA, se ignoran. |
| ✅ **Lo seguro no se reporta** | Si el código ya está bien protegido, no se inventan problemas. |
| 🧠 **Explicación clara** | El riesgo se cuenta en lenguaje simple, para cualquier persona. |
| 🛠️ **Arreglo que funcione** | La corrección propuesta debe poder aplicarse sin romper el programa. |
| 📏 **Gravedad y certeza** | Cada hallazgo dice qué tan grave es y si está confirmado o depende del contexto. |
| 🧹 **Transparencia** | El informe muestra también las falsas alarmas que se descartaron y por qué. |

## Documentos relacionados

- 📚 [Biblioteca de vulnerabilidades](https://revisor-seguridad.cmarevalor1.workers.dev/biblioteca.html): las fallas que revisa el agente, con su ficha CWE y OWASP Top 10:2025.
- 🧰 [Reporte de herramientas, conectores y APIs](https://revisor-seguridad.cmarevalor1.workers.dev/herramientas.html): qué herramienta hace cada revisión.
- 🧪 [Evidencia de pruebas y rechazo](pruebas-y-rechazo.md): cómo se midieron los resultados, incluidas las falsas alarmas.
- 🏆 [Vitrina de GATLOCK](../README.md): resultados, equipo y ecosistema del proyecto.

---
Claudia Margarita Arévalo Ruiz es la creadora de GATLOCK (con ayuda de Claude) y la responsable del diseño del agente.
