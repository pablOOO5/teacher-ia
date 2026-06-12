# 🎓 Teacher-IA — tu profe de inglés particular

> Convertí la IA en tu **profe de inglés particular 24/7**: primero te conoce, después te hace
> practicar exactamente donde más lo necesitás, y te corrige para que **aprendas** (no para que solo
> traduzcas). Pensado para hispanohablantes — habla en **español rioplatense** y te hace practicar en
> inglés, atacando los errores típicos del que **piensa en español**.

No es "aprendé inglés". Es: **convertí la IA en tu profe que te corrige lo que necesitás para tu
laburo, tus viajes o tu contenido.** El inglés es la ventaja competitiva que tenés pendiente.

> ℹ️ **Marca:** este producto se llama **Teacher-IA**. ¿Querés renombrarlo? Cambiá el nombre en este
> README, en `teacher-ia/SKILL.md` (frontmatter `name` + título + footer) y en
> `app/teacher-ia-instrucciones-app.md`.

---

## ✨ Qué hace

| Comando | Qué hace |
|---|---|
| `nivel` | Diagnóstico corto y conversacional → te ubica en el marco CEFR (A1–C2) y arma tu perfil. |
| `conversar [situación]` | Role-play de escenarios reales (entrevista, reunión, restaurante, aeropuerto…). El profe actúa el personaje y te corrige al final, sin cortar el flujo. |
| `corregí: [texto]` | Corrige un escrito en 3 capas: versión corregida + explicación + versión que **suena nativa**. |
| `vocabulario [tema]` | Vocabulario en contexto y a tu nivel, con **uso activo** (nunca una lista muerta). |
| `hoy` | Sesión mixta y corta (5–10 min) que genera hábito. |
| `repaso` | Repaso espaciado de lo visto y de tus errores recurrentes. |
| `explicá [tema]` | Gramática a demanda, con ejemplos y mini-ejercicios a tu nivel. |
| `escribir [tipo]` | Práctica guiada de escritura (emails, mensajes de LinkedIn, posts). |

---

## 📦 Dos versiones

| | **App** (Claude Project / Custom GPT) | **Claude Code** (versión pro) |
|---|---|---|
| Para quién | Toda la comunidad, sin saber programar | Los más técnicos |
| Instalación | Copiar y pegar un texto | Copiar una carpeta |
| Progreso | En la conversación (best-effort) | **Archivos reales** (perfil/progreso/errores) |
| Repaso espaciado | Best-effort | **Real** (hay historia persistida) |
| Modo voz | Sí, en la app de Claude → speaking de verdad | — |
| Ventaja | Máxima difusión, cero fricción, lo más regalable | Más potente y personalizado |

Comparten el mismo diseño pedagógico y la misma base de errores; cambian solo en cómo guardan el progreso.

---

## 🚀 Instalación

### Versión App (recomendada para regalar)
1. Abrí `app/teacher-ia-instrucciones-app.md`.
2. Copiá el bloque entre `==== COPIAR DESDE ACÁ ====` y `==== COPIAR HASTA ACÁ ====`.
3. Pegalo en las instrucciones de un **Claude Project** (claude.ai) o un **Custom GPT** (ChatGPT).
4. Escribí `nivel` y arrancá. (En la app de Claude, probá `conversar` **por voz**.)

### Versión Claude Code (pro)
1. Copiá la carpeta `teacher-ia/` a tus skills de usuario:
   - Windows: `C:\Users\<vos>\.claude\skills\teacher-ia\`
   - macOS/Linux: `~/.claude/skills/teacher-ia/`
2. Abrí Claude Code en cualquier carpeta y escribí `nivel` (o `/teacher-ia`).
3. El progreso se guarda en `teacher-ia-data/` dentro de esa carpeta (`perfil.md`, `progreso.md`,
   `errores.md`). Si trabajás siempre en la misma carpeta, tu profe te recuerda entre sesiones.

---

## 🗂️ Estructura del repo

```
teacher-ia/                         → la skill de Claude Code (esto se instala)
├── SKILL.md                        → instrucciones del profe + router de comandos
└── references/                     → se cargan bajo demanda
    ├── errores-hispanohablante.md  → ★ base de errores del que piensa en español (el diferencial)
    ├── cefr-calibracion.md         → test de nivel + cómo hablar por nivel
    ├── escenarios-conversar.md     → escenarios de role-play
    ├── vocabulario-recuerdo-activo.md
    ├── pedagogia-y-tono.md         → voz rioplatense + corregir sin humillar
    └── plantillas/                 → perfil.md, progreso.md, errores.md
app/
└── teacher-ia-instrucciones-app.md → versión copy-paste para Project / GPT
spec-skill-profe-ingles.md          → especificación del producto
```

---

## 📣 Distribución (lead magnet)

**Ángulo de comunicación:** no es "aprendé inglés", es *convertí la IA en tu profe particular que te
corrige lo que necesitás para tu laburo*.

Embudo sugerido (ajustalo a tu funnel):
1. **Contenido (Instagram/TikTok):** un reel/carrusel mostrando una corrección real con las 3 capas o
   un role-play de entrevista. El gancho: "te regalo la herramienta, no un prompt que se pierde".
2. **Keyword (ej. ManyChat):** "Comentá **INGLÉS** y te mando el profe." → DM automático con el link.
3. **Entrega:** link a las instrucciones de la App (cero fricción para toda la comunidad).
4. **Escalón pro:** para los técnicos, ofrecé la versión Claude Code con progreso real → segunda
   pieza de contenido, sin rehacer nada.

> La base `errores-hispanohablante.md` está pensada para **crecer**: cada vez que detectes un patrón
> nuevo y frecuente, sumalo. Eso hace que la corrección se sienta cada vez más personalizada.

---

## ⚠️ Qué NO es
No es un traductor, no es un curso con currícula cerrada, no reemplaza certificaciones oficiales
(TOEFL/IELTS) y no promete fluidez en X días.
