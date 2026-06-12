# Especificación de Desarrollo — Skill "Profe de Inglés Particular"

> Documento de requerimientos, especificaciones, alcances y casos de uso.
> Producto: skill de IA que actúa como profesor de inglés particular para hispanohablantes.
> Distribución: regalo / lead magnet para comunidad (Instagram, TikTok).
> Idioma de la interfaz: español rioplatense. Idioma a practicar: inglés.

---

## 1. Visión

Convertir un modelo de IA en un **profe de inglés particular 24/7** que primero conoce al alumno, después lo hace practicar exactamente donde más lo necesita, y lo corrige de una forma que aprenda — no que solo traduzca.

El salto de valor es claro: el carrusel viral regala *prompts* (que se copian y se pierden); esta skill regala la *herramienta con comandos* (que se instala, se usa todos los días y queda asociada a la marca). El alumno no aprende "inglés genérico": aprende el inglés que necesita para su laburo, sus viajes o su contenido, y se le atacan los errores típicos del que piensa en español.

**Ángulo de comunicación:** no es "aprendé inglés", es *convertí la IA en tu profe particular que te corrige lo que necesitás para tu laburo*. Inglés = la ventaja competitiva pendiente de la audiencia.

---

## 2. Objetivos y no-objetivos

### Objetivos
- Que cualquier persona de la comunidad pueda instalar y usar la skill sin saber programar (versión app).
- Que la skill diagnostique el nivel del alumno (marco CEFR, A1–C2) y adapte todo a ese nivel.
- Que la práctica se enfoque en el objetivo real del alumno (laburo, viajes, entrevistas, contenido).
- Que la corrección apunte a los errores típicos del hispanohablante, no a errores abstractos.
- Que genere hábito (sesiones cortas, repaso) y se sienta como un profe de verdad.

### No-objetivos (lo que esta skill NO es)
- No es un traductor.
- No es un curso con currícula cerrada y lineal: es práctica adaptada a demanda.
- No reemplaza certificaciones oficiales (no emite títulos ni puntajes oficiales TOEFL/IELTS).
- No promete fluidez en X días (sin promesas mágicas).

---

## 3. Personas (público objetivo)

| Persona | Nivel típico | Objetivo | Qué necesita del profe |
|---|---|---|---|
| **El que arranca de cero** | A1–A2 | Perderle el miedo, bases | Paciencia, español de apoyo, micro-logros |
| **El que quiere laburo** | B1–B2 | Entrevistas, reuniones, emails | Role-play profesional, corrección de escritos |
| **El que viaja** | A2–B1 | Defenderse en situaciones reales | Conversación situacional, vocabulario práctico |
| **El que pule** | C1–C2 | Sonar nativo, matices | Corrección fina, naturalidad, registro |
| **El creador / emprendedor** | B1–C1 | Contenido, networking global | Escritura, small talk, vocabulario de nicho |

---

## 4. Requerimientos funcionales (comandos)

### 4.1 Comandos del MVP (v1)

#### `nivel`
Diagnóstico conversacional que ubica al alumno en el marco CEFR (A1–C2) y arma su perfil.
- Hace un test corto (no un examen tedioso): unas preguntas que escalan en dificultad.
- Pregunta el **objetivo** (laburo / viajes / entrevistas / contenido) y el **tiempo diario** disponible.
- Devuelve el nivel estimado + un resumen del perfil.
- Sirve también para **re-evaluar** cada cierto tiempo y mostrar progreso.

#### `conversar [situación]`
El corazón de "hablar". Role-play de escenarios reales.
- Situaciones: entrevista de trabajo, reunión de negocios, networking, restaurante, small talk, aeropuerto, etc.
- El profe **actúa el personaje** y mantiene la conversación en inglés al nivel del alumno.
- Corrige **al final** (o en bloques), sin cortar el flujo conversacional.
- Si no se pasa situación, ofrece un menú de escenarios según el objetivo del perfil.

#### `corregí: [texto]`
Corrección de escritos reales (email, mensaje de LinkedIn, párrafo).
- Devuelve: (1) versión corregida, (2) explicación de cada error, (3) una versión que **suene nativa** (no solo "correcta").
- Marca específicamente errores típicos del hispanohablante cuando aparecen.

#### `vocabulario [tema]`
Vocabulario en contexto, no listas muertas.
- Palabras filtradas por nivel CEFR y por nicho/objetivo del alumno.
- Usa **recuerdo activo**: hace usar las palabras, no solo leerlas.
- Cada palabra va con ejemplo en contexto real.

### 4.2 Comandos de v2 (hábito y expansión)

#### `hoy`
Sesión del día, mixta y corta (5–10 min). El comando que genera el hábito.
- Combina un poco de conversación + vocabulario + repaso, según el perfil.

#### `repaso`
Repaso espaciado de lo ya visto (vocabulario y errores recurrentes).
- **Depende del formato** (ver sección 6): real en Claude Code, best-effort en app.

#### `explicá [tema]`
Gramática a demanda, con ejemplos y mini-ejercicios al nivel del alumno.

#### `escribir [tipo]`
Práctica guiada de producción escrita (emails, mensajes profesionales, posts).

---

## 5. Requerimientos no funcionales

- **Idioma de interfaz:** español rioplatense (voseo) en todas las instrucciones, menús y explicaciones. El contenido a practicar, en inglés.
- **Adaptación de nivel:** el lenguaje del profe se calibra al CEFR del alumno (a un A1 se le apoya en español; a un C1 se le habla casi todo en inglés).
- **Tono:** profe particular cercano, motivador, que no abruma. Corrige sin humillar.
- **Accesibilidad:** la versión app debe poder usarla alguien no técnico, en menos de 5 minutos desde el regalo hasta la primera práctica.
- **Bajo abandono:** sesiones cortas, micro-logros visibles, sin paredes de texto.
- **Privacidad:** no pide datos personales sensibles; el perfil es solo pedagógico.

---

## 6. Especificaciones técnicas — las dos versiones

El producto se entrega en **dos formatos** que comparten el mismo diseño pedagógico pero difieren en persistencia de progreso. La diferencia central es **cómo se guarda la memoria del alumno**.

### 6.1 Versión App (Claude Project / GPT) — *regalo principal*
- **Instalación:** un clic / copiar-pegar instrucciones. Pensada para toda la comunidad.
- **Persistencia:** memoria limitada (la del propio Project + lo que se mantenga en la conversación). El perfil y el progreso viven en las instrucciones y la memoria de la app.
- **Repaso espaciado:** best-effort. Funciona dentro de la sesión / memoria disponible, no con tracking histórico exacto.
- **Modo voz:** si se usa en la app de Claude con voz, la conversación se vuelve **oral de verdad** — argumento fuerte para la parte de "hablar".
- **Ventaja:** máxima difusión, cero fricción, lo más *regalable* y viral.

### 6.2 Versión Claude Code — *versión "pro"*
- **Instalación:** `SKILL.md` + archivos de soporte en el repo/skill. Para los más técnicos de la audiencia.
- **Persistencia:** **progreso real en archivos**. Escribe y lee:
  - `perfil.md` → nivel CEFR, objetivo, tiempo diario.
  - `progreso.md` → vocabulario visto, fecha, estado de repaso.
  - `errores.md` → errores recurrentes del alumno (para atacarlos a propósito).
- **Repaso espaciado:** **real**, porque hay historia persistida. Este es su gran diferencial de venta.
- **Ventaja:** mucho más potente y personalizado; encaja en lógica de lead magnet escalonado (gratis app → pro Claude Code).

### 6.3 Componente compartido — Base de conocimiento
Ambas versiones consultan un activo común que es el verdadero diferencial:

**`errores-hispanohablante.md`** — referencia de errores típicos del que piensa en español:
- False friends: *actually*, *eventually*, *assist*, *sensible*, *carpet*, *library*, etc.
- Calcos: *"I have 20 years"*, *"how do you call…?"*, *"people is"*.
- Preposiciones (depend on, married to, good at…).
- Orden de adjetivos.
- Pronunciación / fonética problemática (en texto: tips; en voz: corrección real).

Este archivo se va **engordando con el tiempo** y es lo que hace que la corrección se sienta personalizada al alumno, no genérica.

### 6.4 Arquitectura lógica (flujo)
```
[Primer uso] → comando `nivel` → genera PERFIL (CEFR + objetivo + tiempo)
                                        │
                                        ▼
              ┌─────────── PERFIL calibra todos los comandos ───────────┐
              ▼                          ▼                               ▼
         `conversar`                `vocabulario`                    `corregí`
         (role-play)            (recuerdo activo)              (corrección nativa)
              │                          │                               │
              └──────── consultan ───────┴───── errores-hispanohablante.md
                                        │
                                        ▼
                    [v2] `hoy` y `repaso` ← progreso persistido
                         (real en Claude Code / best-effort en app)
```

---

## 7. Alcance

### Dentro del alcance — MVP (v1, publicable)
- Comandos `nivel`, `conversar`, `corregí`, `vocabulario`.
- Sistema de perfil (diagnóstico + calibración por nivel).
- Base de errores del hispanohablante (versión inicial).
- Interfaz completa en rioplatense.
- Las **dos versiones** empaquetadas (app + Claude Code).

### Dentro del alcance — v2
- Comandos `hoy`, `repaso`, `explicá`, `escribir`.
- Persistencia de progreso a archivos (Claude Code).
- Repaso espaciado real.
- Modo voz documentado y optimizado.

### Fuera del alcance (por ahora)
- Reconocimiento de voz propio / evaluación de pronunciación con scoring numérico.
- Currícula cerrada tipo curso por niveles.
- Integración con apps externas (Anki, etc.) — posible a futuro.
- Certificaciones o puntajes oficiales.

---

## 8. Casos de uso

### CU-1 — Diagnóstico inicial
**Actor:** alumno nuevo.
**Flujo:** instala la skill → escribe `nivel` → responde preguntas que escalan + objetivo + tiempo → recibe su nivel CEFR y perfil.
**Resultado:** la skill queda calibrada a ese alumno.

### CU-2 — Practicar una entrevista de trabajo (el que quiere laburo)
**Actor:** B1–B2 con objetivo "laburo".
**Flujo:** `conversar entrevista de trabajo` → el profe actúa de entrevistador en inglés a su nivel → al final le devuelve correcciones y 3 frases que podría haber dicho mejor.
**Resultado:** practica el escenario real que le da nervios, en privado, las veces que quiera.

### CU-3 — Corregir un email antes de mandarlo (el creador / profesional)
**Actor:** B1–C1.
**Flujo:** `corregí: [pega el email]` → recibe versión corregida + explicación + versión que suena nativa.
**Resultado:** manda el email con confianza y aprende del error.

### CU-4 — Vocabulario de un tema puntual (el que viaja)
**Actor:** A2–B1, objetivo "viajes".
**Flujo:** `vocabulario aeropuerto` → palabras clave en contexto, a su nivel, y el profe lo hace usarlas en mini-situaciones.
**Resultado:** vocabulario que se fija porque lo usó, no que leyó.

### CU-5 — Sesión diaria para generar hábito (cualquier persona) [v2]
**Actor:** cualquiera con poco tiempo.
**Flujo:** `hoy` → sesión de 5–10 min mixta y adaptada.
**Resultado:** constancia sin fricción; el hábito que hace que la skill se quede en la rutina.

### CU-6 — Repaso de lo aprendido [v2, fuerte en Claude Code]
**Actor:** alumno con historia previa.
**Flujo:** `repaso` → la skill trae lo visto hace días y los errores recurrentes.
**Resultado:** retención real por repaso espaciado.

### CU-7 — Conversación oral (versión app con voz) [v2]
**Actor:** el que quiere "hablar" de verdad.
**Flujo:** usa `conversar` por voz en la app de Claude → conversación oral con corrección.
**Resultado:** práctica de speaking real, no solo escrita.

---

## 9. Roadmap por fases

| Fase | Entrega | Estado de publicación |
|---|---|---|
| **0** | Decisiones de diseño: nombre, formato, alcance MVP | — |
| **1** | Arquitectura + sistema de perfil + base de errores | — |
| **2** | Comandos core (`nivel`, `conversar`, `corregí`, `vocabulario`) | ✅ MVP publicable |
| **3** | Hábito y progreso (`hoy`, `repaso`) + persistencia | Versión pro |
| **4** | Pulido pedagógico (calibración por nivel, tono, voz) | — |
| **5** | Testeo de personajes (A1 / B1 / C1) | — |
| **6** | Empaquetado y distribución (README, ManyChat, comunicación) | Lanzamiento |

**Criterio para no sobre-construir:** Fases 0–2 = regalo mínimo viable y publicable. Fases 3+ = versión pro o segunda entrega de contenido para la comunidad, sin rehacer nada.

---

## 10. Criterios de aceptación

- [ ] Un usuario no técnico instala la versión app y hace su primera práctica en menos de 5 minutos.
- [ ] `nivel` produce un CEFR coherente y un perfil que efectivamente cambia el comportamiento de los demás comandos.
- [ ] `conversar` mantiene el rol y corrige sin cortar el flujo.
- [ ] `corregí` devuelve siempre las tres capas: corregido + explicación + versión nativa.
- [ ] `vocabulario` nunca entrega una lista pasiva: siempre hay uso activo.
- [ ] Toda la interfaz está en rioplatense; nada en español neutro ni en inglés (salvo el contenido a practicar).
- [ ] La corrección detecta al menos los errores típicos del hispanohablante listados en la base.
- [ ] La versión Claude Code persiste perfil, progreso y errores en archivos legibles.
- [ ] La skill no se rompe ni pierde el personaje al segundo o tercer mensaje (testeo de personajes superado).

---

## 11. Pendientes de definición (Fase 0)

1. **Nombre / marca** de la skill.
2. Confirmar **prioridad de build**: ¿se construye primero la app (difusión) o Claude Code (potencia)?
3. **Mecanismo de entrega**: keyword en ManyChat (ej. "INGLÉS"), lead magnet en sitio, etc.
4. Alcance final de la **base de errores** inicial (cuántos errores cubre la v1).
