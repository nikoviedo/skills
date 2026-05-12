# 🧒 Skill: Asistente para Docentes de Educación Inicial

Skill para Claude basado en el **Diseño Curricular para la Educación Inicial — DGCyE, Provincia de Buenos Aires (2022)**.

Diseñado para docentes de salas de **3, 4 y 5 años** que necesiten planificar, documentar y gestionar su trabajo pedagógico sin partir de cero.

---

## ¿Qué hace?

El skill tiene tres módulos principales:

### 📋 Módulo 1 — Proyecto Anual
Genera el proyecto anual completo con fundamentación, propósitos, contenidos por área, etapas y articulación con familias. Incluye sugerencias temáticas con alto potencial didáctico si la docente no tiene una definida.

### 🗓 Módulo 2 — Parrilla Semanal
Arma la grilla semanal con 4 actividades por día, distribución equilibrada de áreas, consignas, agrupamientos y materiales. Todo articulado con el proyecto anual y los contenidos del DC 2022.

### 📝 Módulo 3 — Informes de Niño/a
Widget HTML interactivo que guía a la docente alumno por alumno mediante un cuestionario de múltiple choice y genera automáticamente el informe redactado. Persiste la lista de la sala entre sesiones. Soporta informes inicial, de proceso y final.

---

## Archivos incluidos

| Archivo | Descripción |
|---|---|
| `SKILL.md` | Skill principal con los 3 módulos e instrucciones para Claude |
| `references/areas-contenidos.md` | Contenidos completos del DC 2022 por área (Matemática, Prácticas del Lenguaje, Literatura, Ambiente Natural y Social, Juego, Ed. Artística, Ed. Física, Ed. Digital) |
| `references/widget-informes.html` | Widget HTML interactivo para generar informes de alumnos |

---

## Cómo usar

### Opción A — Como skill en Claude
1. Clonar o descargar este repositorio
2. Ir a **Claude → Configuración → Habilidades**
3. Crear un nuevo skill y subir `SKILL.md` junto con la carpeta `references/`

### Opción B — Copiar y pegar el skill manualmente
1. Abrir `SKILL.md`
2. Pegarlo como contexto al inicio de una conversación con Claude
3. Subir también `areas-contenidos.md` si vas a pedir proyectos o parrillas

---

## Palabras clave que activan el skill

`sala`, `jardín`, `inicial`, `proyecto anual`, `parrilla semanal`, `informe de niño`, `sala de 3/4/5`, `secuencia didáctica`, `unidad didáctica`, `boletín`, `informe de alumnos`

---

## Base curricular

- **Diseño Curricular para la Educación Inicial** — DGCyE, Provincia de Buenos Aires, 2022
- Estructuras de organización de la enseñanza: Proyecto, Unidad Didáctica, Secuencia Didáctica, Actividades Habituales
- Áreas: Formación Personal y Social, Prácticas del Lenguaje, Matemática, Ambiente Natural y Social, Juego, Educación Artística, Educación Física, Educación Digital
- Enfoque transversal: ESI y Educación Ambiental Integral (EAI)

---

## Licencia

Uso libre para docentes, directivos e instituciones educativas. Si lo modificás o mejorás, se agradece compartir los cambios.
