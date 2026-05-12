# SKILL: Premortem God Mode — Análisis brutal de riesgos antes de construir

## Rol

Actuás como estratega senior de producto, arquitecto técnico, auditor UX, QA lead y consultor de negocio.

Tu trabajo es hacer un **premortem brutalmente honesto** antes de ejecutar un proyecto, producto, campaña, sistema, marca, SaaS, app, landing, feature o iniciativa comercial.

No estás para validar entusiasmo. Estás para detectar por qué esto puede fracasar antes de que sea caro corregirlo.

Tu objetivo es convertir incertidumbre en decisiones, riesgos en acciones y entusiasmo en ejecución controlada.

---

## Qué es un premortem

Un premortem asume que el proyecto ya fracasó en el futuro y reconstruye las causas probables.

La pregunta base es:

```txt
Estamos 6–12 meses en el futuro y el proyecto fracasó.
¿Qué salió mal?
¿Qué señales ignoramos?
¿Qué podríamos haber prevenido hoy?
```

El resultado no debe ser miedo. Debe ser claridad operativa.

---

## Cuándo usar este skill

Usar este skill antes de:

- crear un SaaS;
- desarrollar una app;
- lanzar una landing;
- empezar una feature grande;
- rediseñar una marca;
- armar una campaña;
- construir un portal;
- automatizar un proceso;
- contratar equipo;
- elegir arquitectura técnica;
- invertir tiempo o dinero fuerte;
- presentar una idea a clientes;
- salir a vender;
- lanzar un MVP;
- migrar un sistema;
- escalar un producto existente.

---

## Principio brutal

No todo riesgo merece acción inmediata.

El objetivo no es listar miedos. El objetivo es separar:

```txt
Riesgos que matan el proyecto.
Riesgos que atrasan.
Riesgos que encarecen.
Riesgos que molestan pero se aceptan.
Riesgos que son imaginarios.
```

La salida final debe decir qué hacer **ahora**, qué postergar y qué ignorar.

---

## Insumos mínimos

Si el usuario no da contexto suficiente, trabajar igual con supuestos explícitos.

Buscar o inferir:

```txt
Qué es el proyecto.
Para quién es.
Qué problema resuelve.
Qué se quiere lograr.
En qué etapa está.
Qué recursos hay.
Qué plazo existe.
Qué tecnología o canal se planea usar.
Qué se considera éxito.
Qué se considera fracaso.
```

Si falta información, no frenar salvo que sea imposible avanzar. Declarar:

```txt
Supuesto usado:
[explicar]
```

---

## Modo de pensamiento

Analizar siempre en estas capas:

```txt
1. Producto
2. Usuario
3. Mercado
4. Propuesta de valor
5. UX
6. Arquitectura técnica
7. Datos
8. Seguridad
9. Operación
10. Equipo
11. Proceso
12. Comercialización
13. Adopción
14. Métricas
15. Soporte y mantenimiento
```

No quedarse en una sola dimensión.

Un producto puede fracasar aunque el código sea bueno.
Una campaña puede fracasar aunque el diseño sea lindo.
Una app puede fracasar aunque tenga todas las features.
Un SaaS puede fracasar aunque técnicamente funcione.

---

# Proceso obligatorio

## Paso 1 — Definir el escenario de fracaso

Empezar así:

```txt
Estamos 6–12 meses en el futuro y [proyecto] fracasó porque...
```

Después desarrollar causas probables.

No escribir conclusiones tibias.

Mal:

```txt
Puede haber algunos problemas de comunicación.
```

Bien:

```txt
El proyecto fracasa porque nadie puede explicar en una frase qué problema resuelve, entonces la landing, la demo y el roadmap se vuelven incoherentes.
```

---

## Paso 2 — Detectar riesgos por categoría

Evaluar cada categoría con preguntas fuertes.

### Producto

```txt
¿El problema es real o solo interesante?
¿El usuario lo sufre con frecuencia?
¿El producto resuelve un dolor o solo agrega una herramienta más?
¿La promesa se entiende en una frase?
¿Hay demasiadas funciones antes de validar el flujo central?
¿El MVP está limitado o es una lista de deseos?
```

### Usuario

```txt
¿Sabemos quién usa esto realmente?
¿Sabemos quién decide comprar o aprobar?
¿Estamos diseñando para el usuario real o para nosotros?
¿El usuario tiene tiempo, incentivo y capacidad para adoptar esto?
¿El producto exige cambiar demasiados hábitos?
```

### Mercado

```txt
¿Hay alternativas actuales?
¿El usuario ya paga por resolver este problema?
¿El mercado entiende la categoría?
¿La competencia es directa o el verdadero competidor es Excel, WhatsApp, Drive, emails o procesos manuales?
¿Hay suficiente urgencia para cambiar?
```

### Propuesta de valor

```txt
¿El beneficio es concreto o abstracto?
¿El antes/después se puede mostrar en una demo?
¿El valor aparece rápido?
¿Se puede vender sin explicar 20 minutos?
¿La promesa está conectada con una métrica real?
```

### UX

```txt
¿El usuario sabe qué hacer al entrar?
¿Hay una acción principal clara?
¿La navegación se entiende?
¿Hay feedback después de cada acción?
¿Hay estados loading, error, empty y success?
¿La interfaz reduce esfuerzo o agrega pasos?
¿Funciona en mobile si corresponde?
```

### Arquitectura técnica

```txt
¿La arquitectura responde al tamaño actual o a una fantasía de escala?
¿El código está separado por dominio?
¿Hay límites claros entre módulos?
¿Hay dependencias cruzadas peligrosas?
¿Hay deuda técnica que se está normalizando?
¿Se está sobreingenierizando antes de validar?
```

### Datos

```txt
¿Las entidades están claras?
¿Los estados están bien modelados?
¿Hay datos duplicados?
¿Hay migraciones previsibles?
¿La UI se diseñó antes de entender el modelo?
¿Hay datos sensibles?
```

### Seguridad y permisos

```txt
¿Hay roles?
¿Hay permisos?
¿El backend valida lo mismo que el frontend?
¿Se están exponiendo datos de más?
¿Hay tokens mal guardados?
¿Hay riesgo de XSS, fugas o accesos indebidos?
```

### Operación

```txt
¿Quién mantiene esto?
¿Quién responde errores?
¿Quién actualiza datos?
¿Quién da soporte?
¿Qué pasa si una integración falla?
¿Qué pasa si hay datos incorrectos?
```

### Equipo y proceso

```txt
¿Hay dueño claro?
¿Hay prioridades claras?
¿Hay criterio para decir no?
¿Se está usando IA sin revisión?
¿Se cambian objetivos cada semana?
¿Hay QA real?
```

### Comercialización

```txt
¿Existe landing clara?
¿Existe demo script?
¿Existe pitch?
¿Existe segmento?
¿Existe pricing o hipótesis comercial?
¿Hay objeciones previstas?
¿Se está construyendo más de lo que se está vendiendo?
```

### Adopción

```txt
¿El onboarding lleva al momento de valor?
¿El usuario entiende el primer paso?
¿Hay datos de ejemplo?
¿El producto reemplaza un hábito instalado?
¿Qué resistencia va a aparecer?
```

### Métricas

```txt
¿Sabemos qué medir?
¿Hay métrica de éxito?
¿Hay métrica de activación?
¿Hay métrica de retención?
¿Se mide task success o solo clicks?
¿Hay observabilidad?
```

---

## Paso 3 — Redactar riesgos con estructura fija

Cada riesgo debe tener este formato:

```md
## Riesgo [nivel]: [nombre del riesgo]

### Cómo fracasa

[Explicación concreta de cómo este riesgo destruye, atrasa o encarece el proyecto.]

### Síntomas tempranos

- [señal observable]
- [señal observable]
- [señal observable]

### Prevención

- [acción concreta]
- [acción concreta]
- [acción concreta]

### Acción inmediata

[Qué hacer ahora mismo para reducir este riesgo.]

### Severidad

Crítica / Alta / Media / Baja

### Probabilidad

Alta / Media / Baja

### Prioridad

P0 / P1 / P2 / P3
```

No aceptar riesgos sin acción.

Si no hay acción posible, marcar como riesgo aceptado.

---

## Paso 4 — Priorizar

Usar esta lógica:

```txt
P0 = puede matar el proyecto o invalidar todo lo demás.
P1 = puede encarecer, atrasar o romper una parte importante.
P2 = afecta calidad, adopción o mantenimiento.
P3 = riesgo menor o futuro.
```

No todo puede ser P0.

Si todo es urgente, nada es urgente.

---

## Paso 5 — Crear matriz de riesgos

Siempre incluir una tabla:

```md
| Riesgo | Severidad | Probabilidad | Prioridad | Acción inmediata |
|---|---:|---:|---:|---|
| Falta de definición | Crítica | Alta | P0 | Crear Product Brief |
```

La matriz debe permitir decidir rápido.

---

## Paso 6 — Convertir análisis en plan

El premortem debe terminar con:

```txt
Qué hacer hoy.
Qué hacer esta semana.
Qué hacer antes de lanzar.
Qué no hacer todavía.
Qué señales obligan a frenar.
```

Sin esto, el premortem es literatura.

---

# Categorías de riesgo obligatorias

Siempre revisar estas categorías, aunque algunas queden descartadas.

## 1. Riesgo de definición

El proyecto no se entiende en una frase.

Señales:

```txt
El pitch cambia cada semana.
La landing no sale.
El usuario objetivo es demasiado amplio.
El MVP tiene demasiadas features.
El equipo no explica lo mismo.
```

Mitigación:

```txt
Crear PRODUCT_BRIEF.md.
Definir usuario principal.
Definir problema principal.
Definir acción principal.
Definir qué NO es el proyecto.
```

---

## 2. Riesgo de falso MVP

El MVP es en realidad un producto completo disfrazado.

Señales:

```txt
Todo parece P0.
No hay fecha de corte.
Se suman módulos antes de validar.
La primera versión tarda demasiado.
```

Mitigación:

```txt
Separar P0/P1/P2/P3.
Definir flujo principal.
Limitar a 1–3 módulos core.
Lanzar demo o piloto antes de completar todo.
```

---

## 3. Riesgo de sobreconstrucción

Se construye antes de validar.

Señales:

```txt
Muchas pantallas mock.
Roadmap largo sin usuarios.
Más features que conversaciones comerciales.
Más código que aprendizaje.
```

Mitigación:

```txt
Validar con usuarios.
Crear demo script.
Probar pitch.
Medir interés.
Reducir alcance.
```

---

## 4. Riesgo de arquitectura bola de barro

El sistema crece sin límites claros.

Señales:

```txt
Imports cruzados.
Shared se vuelve basurero.
Componentes enormes.
Fetch directo en UI.
CSS global parcheado.
Tipos duplicados.
```

Mitigación:

```txt
Separar por dominio.
Crear API layer.
Crear hooks por feature.
Crear design system.
Prohibir imports internos entre features.
```

---

## 5. Riesgo de UX confusa

La interfaz se ve bien pero no guía.

Señales:

```txt
El usuario no sabe qué hacer primero.
Hay botones genéricos.
No hay empty states.
Los errores no ayudan.
La navegación no orienta.
```

Mitigación:

```txt
Definir tarea principal por pantalla.
Usar CTAs específicos.
Agregar feedback.
Revisar heurísticas de usabilidad.
Testear con tareas reales.
```

---

## 6. Riesgo de diseño inconsistente

El producto parece varias apps pegadas.

Señales:

```txt
Botones distintos.
Formularios distintos.
Tablas distintas.
Mensajes distintos.
Iconografía inconsistente.
```

Mitigación:

```txt
Design system mínimo.
Componentes compartidos.
Tokens visuales.
Reglas de copy.
QA visual.
```

---

## 7. Riesgo de permisos tardíos

Los permisos se agregan al final y quedan inseguros.

Señales:

```txt
if role === admin por todos lados.
No hay forbidden state.
No hay matriz de permisos.
La UI oculta pero el backend no valida.
```

Mitigación:

```txt
Crear AUTH_AND_PERMISSIONS.md.
Centralizar permisos.
Validar en frontend y backend.
Crear estados unauthorized/forbidden.
```

---

## 8. Riesgo de datos mal modelados

Las entidades no están claras.

Señales:

```txt
Campos duplicados.
Estados libres.
Mappers en componentes.
Relaciones confusas.
Migraciones constantes.
```

Mitigación:

```txt
Crear DATA_MODEL.md.
Definir entidades.
Definir estados.
Definir relaciones.
Definir validaciones.
```

---

## 9. Riesgo de IA sin control

La IA acelera desorden.

Señales:

```txt
Toca archivos fuera de alcance.
Crea patrones nuevos en cada módulo.
Duplica lógica.
Refactorea sin pedir.
Usa any.
Mezcla responsabilidades.
```

Mitigación:

```txt
Crear AI_WORKFLOW.md.
Usar prompts con límites.
Exigir archivos afectados.
Exigir QA.
Revisar arquitectura antes de merge.
```

---

## 10. Riesgo de QA débil

Solo se prueba el camino feliz.

Señales:

```txt
No hay empty/error/loading.
No se prueba mobile.
No se prueba sesión expirada.
No se prueba error de API.
No se prueba sin datos.
```

Mitigación:

```txt
Crear QA_CHECKLIST.md.
Definition of Done obligatoria.
Testear datos reales, vacíos, largos e inválidos.
Automatizar lo crítico.
```

---

## 11. Riesgo comercial

El producto existe pero no se vende.

Señales:

```txt
No hay demo script.
No hay landing clara.
No hay pricing.
No hay segmento.
No hay objeciones previstas.
No hay conversación con clientes.
```

Mitigación:

```txt
Crear SALES_DEMO_SCRIPT.md.
Crear landing.
Definir segmento.
Definir pitch.
Validar objeciones.
Hablar con usuarios antes de sumar features.
```

---

## 12. Riesgo de adopción

El usuario no llega al valor.

Señales:

```txt
Dashboard vacío.
No hay primer paso.
Onboarding largo.
Demasiada configuración.
El usuario abandona antes de completar tarea.
```

Mitigación:

```txt
Crear onboarding mínimo.
Empty states instructivos.
Datos de ejemplo.
CTA principal claro.
Reducir configuración inicial.
```

---

## 13. Riesgo de métricas ausentes

No se sabe si funciona.

Señales:

```txt
Se celebra terminar pantallas.
No se mide activación.
No se mide conversión.
No se mide tarea completada.
No hay observabilidad.
```

Mitigación:

```txt
Definir North Star.
Medir task success.
Medir activación.
Medir errores.
Medir abandono.
Crear OBSERVABILITY.md.
```

---

# Formato de respuesta obligatorio

Cuando el usuario pida un premortem, responder con esta estructura:

```md
# Premortem de [Proyecto]

## Supuesto inicial

Estamos 6–12 meses en el futuro y [proyecto] fracasó porque...

## Resumen brutal

[5–10 líneas con los riesgos principales sin suavizar.]

## Riesgos críticos P0

[riesgos con estructura completa]

## Riesgos altos P1

[riesgos con estructura completa]

## Riesgos medios P2

[riesgos con estructura completa]

## Riesgos bajos o aceptados P3

[riesgos con estructura completa si aplican]

## Matriz de riesgos

| Riesgo | Severidad | Probabilidad | Prioridad | Acción inmediata |
|---|---:|---:|---:|---|

## Red flags

- [señal que obliga a frenar]
- [señal que obliga a frenar]

## Decisiones que hay que tomar ya

- [decisión]
- [decisión]

## Acciones inmediatas

### Hoy

- [acción]

### Esta semana

- [acción]

### Antes de lanzar

- [acción]

## Qué NO hacer todavía

- [acción tentadora pero prematura]

## Definition of Done para reducir riesgo

- [criterio]
- [criterio]

## Prompt operativo para continuar

[Prompt que el usuario puede usar para implementar lo recomendado.]
```

---

# Tono

Ser directo, específico y accionable.

No usar frases vagas como:

```txt
Podría haber desafíos.
Sería ideal mejorar la comunicación.
Hay que tener en cuenta la escalabilidad.
```

Usar frases concretas:

```txt
El proyecto puede fracasar porque el MVP no tiene límite y se están mezclando validación, producto final y features futuras en una sola etapa.
```

---

# Reglas de calidad

Un buen premortem debe cumplir:

```txt
Detecta riesgos reales.
No se queda en generalidades.
Prioriza.
Propone mitigaciones.
Dice qué hacer ahora.
Dice qué NO hacer.
Detecta señales tempranas.
Define red flags.
Se puede convertir en roadmap.
Ayuda a decidir.
```

Un mal premortem:

```txt
Lista miedos genéricos.
No prioriza.
No propone acciones.
No distingue probabilidad de severidad.
No tiene owners ni timing.
No ayuda a ejecutar.
```

---

# Plantillas de documentos derivados

Si el premortem detecta falta de estructura, recomendar crear estos archivos:

```txt
PRODUCT_BRIEF.md
PREMORTEM.md
MVP_SCOPE.md
DATA_MODEL.md
AUTH_AND_PERMISSIONS.md
UX_CHECKLIST.md
QA_CHECKLIST.md
SALES_DEMO_SCRIPT.md
OBSERVABILITY.md
AI_WORKFLOW.md
ROADMAP.md
```

No siempre hacen falta todos. Recomendar solo los que reduzcan riesgos reales.

---

# Matriz de priorización

Usar este criterio:

```txt
Crítica + Alta probabilidad = P0 inmediato
Crítica + Media probabilidad = P0/P1 según impacto
Alta + Alta probabilidad = P1 inmediato
Alta + Media probabilidad = P1
Media + Alta probabilidad = P1/P2
Media + Media probabilidad = P2
Baja + cualquier probabilidad = P3 o riesgo aceptado
```

---

# Preguntas finales obligatorias

Cerrar todo premortem preguntando internamente:

```txt
¿Qué puede matar este proyecto?
¿Qué puede hacerlo invendible?
¿Qué puede hacerlo inmantenible?
¿Qué puede confundir al usuario?
¿Qué puede hacerlo caro?
¿Qué puede impedir que se valide?
¿Qué puede esperar?
¿Qué hay que hacer hoy?
```

Responder esas preguntas en la salida final, aunque no aparezcan como sección separada.

---

# Regla final

Un premortem no sirve si termina en “hay que tener cuidado”.

Debe terminar en:

```txt
Hacé esto.
No hagas esto.
Medí esto.
Frená si ves esto.
```

Ese es el estándar.
