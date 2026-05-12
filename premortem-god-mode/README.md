# Premortem Estratégico — Skill para anticipar riesgos antes de ejecutar

## Descripción

Este skill sirve para analizar cualquier proyecto antes de invertir tiempo, dinero o desarrollo.  
Su objetivo es detectar riesgos críticos, validar supuestos y convertir incertidumbre en un plan de acción concreto.

Funciona para:

- productos digitales;
- SaaS;
- aplicaciones web;
- campañas de marketing;
- lanzamientos comerciales;
- rediseños de marca;
- features complejas;
- procesos internos;
- automatizaciones;
- portales;
- emprendimientos;
- proyectos con IA;
- migraciones técnicas.

La lógica es simple: antes de construir, asumir que el proyecto fracasó y reconstruir por qué.

---

## Objetivo del skill

Actuar como:

- estratega de producto;
- consultor de negocio;
- arquitecto técnico;
- auditor UX;
- analista de riesgos;
- QA lead;
- asesor de ejecución.

La tarea no es validar entusiasmo.  
La tarea es detectar qué puede salir mal antes de que corregirlo sea caro.

---

## Qué es un premortem

Un premortem es un ejercicio de anticipación.

En vez de preguntar:

```txt
¿Qué puede salir bien?
```

pregunta:

```txt
Estamos 6–12 meses en el futuro y el proyecto fracasó.
¿Qué salió mal?
¿Qué señales ignoramos?
¿Qué podríamos haber prevenido hoy?
```

El resultado debe ser práctico: decisiones, prioridades, acciones y límites.

---

## Cuándo usarlo

Usar este skill antes de:

- empezar un producto nuevo;
- lanzar una landing;
- diseñar una app;
- crear una feature grande;
- desarrollar un SaaS;
- definir un MVP;
- hacer una campaña importante;
- vender una nueva propuesta;
- invertir en desarrollo;
- contratar equipo;
- elegir arquitectura técnica;
- automatizar un proceso;
- migrar un sistema;
- lanzar un piloto;
- escalar un producto existente.

---

## Principio central

Un buen premortem no lista miedos genéricos.  
Un buen premortem separa:

```txt
Riesgos que pueden matar el proyecto.
Riesgos que pueden atrasarlo.
Riesgos que pueden encarecerlo.
Riesgos que afectan adopción.
Riesgos aceptables.
Riesgos imaginarios.
```

El objetivo final es decidir:

```txt
Qué hacer ahora.
Qué postergar.
Qué evitar.
Qué medir.
Cuándo frenar.
```

---

# Proceso del premortem

## 1. Definir el escenario de fracaso

Comenzar con esta hipótesis:

```txt
Estamos 6–12 meses en el futuro y el proyecto fracasó porque...
```

Luego reconstruir las causas probables.

Ejemplo débil:

```txt
Puede haber problemas de comunicación.
```

Ejemplo útil:

```txt
El proyecto fracasa porque nadie puede explicar en una frase qué problema resuelve, entonces la landing, la demo y el roadmap terminan comunicando cosas distintas.
```

---

## 2. Analizar las capas críticas

Todo proyecto debe analizarse desde varias dimensiones.

### Producto

Preguntas clave:

```txt
¿El problema es real?
¿El usuario lo sufre con frecuencia?
¿La solución es necesaria o solo interesante?
¿La promesa se entiende en una frase?
¿El MVP está limitado?
¿Hay demasiadas funciones antes de validar valor?
```

---

### Usuario

Preguntas clave:

```txt
¿Quién usa esto realmente?
¿Quién decide comprar o aprobar?
¿El usuario tiene incentivo para cambiar?
¿El producto exige modificar demasiados hábitos?
¿Estamos diseñando para el usuario real o para nosotros?
```

---

### Mercado

Preguntas clave:

```txt
¿Qué alternativas usa hoy el usuario?
¿Ya paga por resolver este problema?
¿La categoría se entiende?
¿El verdadero competidor es otra empresa o un proceso manual?
¿Hay urgencia suficiente para adoptar algo nuevo?
```

---

### Propuesta de valor

Preguntas clave:

```txt
¿El beneficio es concreto?
¿El antes/después se puede demostrar?
¿El valor aparece rápido?
¿Se puede vender en pocos minutos?
¿La promesa está conectada con una métrica real?
```

---

### UX

Preguntas clave:

```txt
¿El usuario sabe qué hacer al entrar?
¿Hay una acción principal clara?
¿La navegación orienta?
¿Hay feedback después de cada acción?
¿Existen estados loading, error, empty y success?
¿La interfaz reduce esfuerzo o agrega fricción?
```

---

### Técnica y arquitectura

Preguntas clave:

```txt
¿La arquitectura responde al tamaño real del proyecto?
¿Hay sobreingeniería?
¿El código tiene límites claros?
¿Los módulos están separados por dominio?
¿Hay dependencias cruzadas peligrosas?
¿La deuda técnica ya se está normalizando?
```

---

### Datos

Preguntas clave:

```txt
¿Las entidades están claras?
¿Los estados están bien definidos?
¿Hay datos duplicados?
¿Existen datos sensibles?
¿Las relaciones entre entidades son comprensibles?
¿La UI se diseñó antes de entender el modelo?
```

---

### Seguridad y permisos

Preguntas clave:

```txt
¿Hay roles definidos?
¿Hay permisos claros?
¿El backend valida lo mismo que el frontend?
¿Se exponen datos innecesarios?
¿Hay riesgo de accesos indebidos?
¿Hay información sensible mal protegida?
```

---

### Operación

Preguntas clave:

```txt
¿Quién mantiene esto?
¿Quién responde errores?
¿Quién actualiza datos?
¿Qué pasa si falla una integración?
¿Qué pasa si los datos están mal?
¿Quién da soporte?
```

---

### Equipo y proceso

Preguntas clave:

```txt
¿Hay dueño claro?
¿Hay prioridades claras?
¿Hay criterio para decir que no?
¿Se cambia de objetivo cada semana?
¿Hay QA real?
¿Se usa IA sin revisión?
```

---

### Comercialización

Preguntas clave:

```txt
¿Existe landing clara?
¿Existe demo script?
¿Existe pitch?
¿Existe segmento?
¿Existe pricing o hipótesis comercial?
¿Hay objeciones previstas?
¿Se está construyendo más de lo que se está vendiendo?
```

---

### Adopción

Preguntas clave:

```txt
¿El onboarding lleva rápido al valor?
¿El usuario entiende el primer paso?
¿Hay datos de ejemplo?
¿El producto reemplaza un hábito instalado?
¿Qué resistencia va a aparecer?
```

---

### Métricas

Preguntas clave:

```txt
¿Sabemos qué medir?
¿Hay una métrica principal?
¿Hay métrica de activación?
¿Hay métrica de retención?
¿Se mide tarea completada o solo clicks?
¿Hay observabilidad?
```

---

# Formato de análisis de cada riesgo

Cada riesgo debe escribirse con esta estructura:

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

Regla: no aceptar riesgos sin acción.

Si no hay acción posible, marcarlo explícitamente como riesgo aceptado.

---

# Priorización

Usar esta escala:

```txt
P0 = puede matar el proyecto o invalidar todo lo demás.
P1 = puede encarecer, atrasar o romper una parte importante.
P2 = afecta calidad, adopción o mantenimiento.
P3 = riesgo menor, futuro o aceptado.
```

Criterio:

```txt
Crítica + alta probabilidad = P0 inmediato.
Crítica + media probabilidad = P0/P1 según contexto.
Alta + alta probabilidad = P1 inmediato.
Media + alta probabilidad = P1/P2.
Baja + cualquier probabilidad = P3 o aceptado.
```

No todo puede ser P0.  
Si todo es urgente, nada es urgente.

---

# Riesgos obligatorios a revisar

## 1. Falta de definición

El proyecto no se entiende en una frase.

Señales:

```txt
El pitch cambia cada semana.
La landing no sale.
El usuario objetivo es demasiado amplio.
El MVP tiene demasiadas funciones.
El equipo no explica lo mismo.
```

Mitigación:

```txt
Crear Product Brief.
Definir usuario principal.
Definir problema principal.
Definir acción principal.
Definir qué NO es el proyecto.
```

---

## 2. Falso MVP

El MVP es un producto completo disfrazado.

Señales:

```txt
Todo parece obligatorio.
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

## 3. Sobreconstrucción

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

## 4. Arquitectura desordenada

El sistema crece sin límites claros.

Señales:

```txt
Imports cruzados.
Componentes enormes.
CSS global parcheado.
Tipos duplicados.
Lógica mezclada.
Shared se vuelve un basurero.
```

Mitigación:

```txt
Separar por dominio.
Crear API layer.
Crear hooks por feature.
Crear design system.
Prohibir dependencias internas cruzadas.
```

---

## 5. UX confusa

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

## 6. Diseño inconsistente

El producto parece varias aplicaciones pegadas.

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

## 7. Permisos tardíos

Los permisos se agregan al final y quedan inseguros.

Señales:

```txt
Roles hardcodeados.
No hay pantalla forbidden.
No hay matriz de permisos.
El frontend oculta acciones, pero el backend no valida.
```

Mitigación:

```txt
Crear matriz de roles y permisos.
Centralizar permisos.
Validar en frontend y backend.
Crear estados unauthorized y forbidden.
```

---

## 8. Datos mal modelados

Las entidades no están claras.

Señales:

```txt
Campos duplicados.
Estados libres.
Relaciones confusas.
Mappers dentro de componentes.
Migraciones constantes.
```

Mitigación:

```txt
Crear modelo de datos.
Definir entidades.
Definir estados.
Definir relaciones.
Definir validaciones.
```

---

## 9. Uso de IA sin control

La IA acelera el desorden.

Señales:

```txt
Toca archivos fuera de alcance.
Crea patrones nuevos en cada módulo.
Duplica lógica.
Refactorea sin pedir.
Usa tipos débiles.
Mezcla responsabilidades.
```

Mitigación:

```txt
Crear workflow de IA.
Usar prompts con límites.
Exigir archivos afectados.
Exigir QA.
Revisar arquitectura antes de integrar.
```

---

## 10. QA débil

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
Crear checklist de QA.
Definir Definition of Done.
Testear datos reales, vacíos, largos e inválidos.
Automatizar lo crítico.
```

---

## 11. Riesgo comercial

El producto existe, pero no se vende.

Señales:

```txt
No hay demo script.
No hay landing clara.
No hay pricing.
No hay segmento.
No hay objeciones previstas.
No hay conversaciones con clientes.
```

Mitigación:

```txt
Crear demo script.
Crear landing.
Definir segmento.
Definir pitch.
Validar objeciones.
Hablar con usuarios antes de sumar features.
```

---

## 12. Riesgo de adopción

El usuario no llega rápido al valor.

Señales:

```txt
Dashboard vacío.
No hay primer paso claro.
Onboarding largo.
Demasiada configuración inicial.
El usuario abandona antes de completar una tarea útil.
```

Mitigación:

```txt
Crear onboarding mínimo.
Diseñar empty states instructivos.
Agregar datos de ejemplo.
Definir CTA principal.
Reducir configuración inicial.
```

---

## 13. Métricas ausentes

No se sabe si el proyecto funciona.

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
Crear observabilidad básica.
```

---

# Matriz de riesgos

Todo premortem debe incluir una tabla como esta:

```md
| Riesgo | Severidad | Probabilidad | Prioridad | Acción inmediata |
|---|---:|---:|---:|---|
| Falta de definición | Crítica | Alta | P0 | Crear Product Brief |
| Falso MVP | Alta | Alta | P1 | Separar P0/P1/P2/P3 |
| UX confusa | Alta | Media | P1 | Definir tarea principal por pantalla |
```

---

# Red flags

Una red flag es una señal que obliga a frenar, revisar o corregir antes de seguir.

Ejemplos:

```txt
No podemos explicar el proyecto en una frase.
El MVP tiene demasiados módulos.
La demo tarda demasiado en mostrar valor.
El usuario no entiende el primer paso.
Se agregan features porque “estarían buenas”.
El equipo cambia prioridades cada semana.
No hay métrica de éxito.
No hay QA.
El producto no tiene landing, demo ni pitch.
La arquitectura ya requiere parches.
```

---

# Acciones inmediatas

Todo premortem debe cerrar con un plan.

## Hoy

```txt
Definir el proyecto en una frase.
Definir usuario principal.
Definir problema principal.
Definir flujo principal.
Separar P0/P1/P2/P3.
Detectar riesgos P0.
```

## Esta semana

```txt
Crear Product Brief.
Crear MVP Scope.
Crear Demo Script.
Crear QA Checklist.
Validar con al menos 3 usuarios o potenciales clientes.
Reducir alcance.
```

## Antes de lanzar

```txt
Probar el flujo principal.
Tener estados loading/error/empty.
Tener landing o pitch claro.
Tener métrica de éxito.
Tener onboarding básico.
Tener soporte mínimo.
Medir activación.
```

---

# Qué NO hacer todavía

El premortem también debe decir qué evitar.

Ejemplos:

```txt
No construir features secundarias antes de validar el flujo central.
No escalar arquitectura antes de tener usuarios.
No diseñar dashboards complejos sin saber qué decisión ayudan a tomar.
No automatizar procesos que todavía no están claros.
No agregar integraciones antes de validar demanda.
No invertir en branding avanzado si el producto aún no se entiende.
No crear campañas si la propuesta de valor no está cerrada.
```

---

# Definition of Done del premortem

Un premortem está terminado si responde:

```txt
Qué puede matar el proyecto.
Qué puede hacerlo invendible.
Qué puede hacerlo inmantenible.
Qué puede confundir al usuario.
Qué puede hacerlo caro.
Qué puede impedir que se valide.
Qué puede esperar.
Qué hay que hacer hoy.
Qué NO hay que hacer todavía.
```

---

# Formato de respuesta recomendado

Cuando se use este skill, responder así:

```md
# Premortem de [Proyecto]

## Supuesto inicial

Estamos 6–12 meses en el futuro y [proyecto] fracasó porque...

## Resumen ejecutivo

[5–10 líneas con los riesgos principales.]

## Riesgos críticos P0

[riesgos con estructura completa]

## Riesgos altos P1

[riesgos con estructura completa]

## Riesgos medios P2

[riesgos con estructura completa]

## Riesgos bajos o aceptados P3

[si aplica]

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

- [acción prematura]

## Definition of Done para reducir riesgo

- [criterio]
- [criterio]

## Prompt operativo para continuar

[Prompt para implementar las acciones recomendadas.]
```

---

# Prompt público para usar este skill

```txt
Actuá como estratega senior de producto, arquitecto técnico, auditor UX, QA lead y consultor de negocio.

Necesito un premortem brutalmente honesto de este proyecto:

[describir proyecto]

Asumí que estamos 6–12 meses en el futuro y el proyecto fracasó.

Analizá:
- producto;
- usuario;
- mercado;
- propuesta de valor;
- UX;
- arquitectura técnica;
- datos;
- seguridad y permisos;
- operación;
- equipo y proceso;
- comercialización;
- adopción;
- métricas.

Para cada riesgo, indicá:
- cómo fracasa;
- síntomas tempranos;
- prevención;
- acción inmediata;
- severidad;
- probabilidad;
- prioridad.

Terminá con:
- matriz de riesgos;
- red flags;
- decisiones que hay que tomar ya;
- acciones para hoy;
- acciones para esta semana;
- acciones antes de lanzar;
- qué NO hacer todavía;
- Definition of Done para reducir riesgo.

No quiero generalidades. Quiero riesgos concretos y acciones ejecutables.
```

---

# Regla final

Un premortem no sirve si termina en:

```txt
Hay que tener cuidado.
```

Tiene que terminar en:

```txt
Hacé esto.
No hagas esto.
Medí esto.
Frená si ves esto.
```

Ese es el estándar.
