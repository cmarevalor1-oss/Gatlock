# Protocolo de la prueba con usuarios (GATLOCK)

**Estado: en curso (pendiente de completar).** Esta prueba todavía no tiene resultados. Aquí está cómo se hará, para que se pueda repetir y verificar.

## Objetivo

Comprobar con personas reales si GATLOCK cumple su promesa: que quien no es especialista en seguridad **entienda el hallazgo** y **pueda corregir su código** con la propuesta del agente.

## Participantes

- **8 personas** que programan (o están aprendiendo) y no son especialistas en ciberseguridad.
- Cada una usa la página publicada del revisor: https://revisor-seguridad.cmarevalor1.workers.dev

## Pasos para cada persona

1. Elige uno de los casos de práctica de la página (o pega un fragmento de su propio código).
2. Pulsa **"Revisar código"** y lee el informe sin ayuda.
3. Cuenta con sus palabras qué falla encontró el agente y por qué es peligrosa.
4. Aplica la corrección propuesta y pulsa **"Verificar parche"**.
5. Responde un formulario corto.

## Qué se mide

| Medida | Cómo | Meta |
|---|---|---|
| Comprensión del hallazgo | La persona explica la falla con sus palabras (sí / no) | 4 de cada 5 personas |
| Claridad de la explicación | Calificación de 1 a 5 | 4 o más en promedio |
| Tiempo para entender el riesgo | Minutos desde que abre el informe | menos de 2 minutos |
| Corrección aplicada | "Verificar parche" confirma que la falla ya no aparece | 80 % de las correcciones |

## Preguntas del formulario

1. ¿Entendiste qué falla tenía el código? (sí / más o menos / no)
2. Explica con tus palabras por qué es peligrosa.
3. ¿Qué tan clara fue la explicación? (1 a 5)
4. ¿Cuánto tardaste en entender el riesgo? (minutos)
5. ¿Aplicaste la corrección? ¿"Verificar parche" salió bien? (sí / no)
6. ¿Qué cambiarías del informe?

## Estado actual

- Integrantes del equipo ya usaron la página durante las pruebas internas, pero **no se registró** si entendieron el hallazgo ni si corrigieron su código. Por eso esta prueba se reporta como **en curso**, sin resultados.
- Los resultados se publicarán aquí cuando las 8 personas completen el formulario.

Documentos relacionados: [Evidencia de pruebas y rechazo](pruebas-y-rechazo.md) · [Vitrina de GATLOCK](../README.md)
