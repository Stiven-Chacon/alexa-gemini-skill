# alexa-gemini-skill

![CI](https://github.com/Stiven-Chacon/alexa-gemini-skill/actions/workflows/ci.yml/badge.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Node.js](https://img.shields.io/badge/Node.js-16-339933?logo=node.js&logoColor=white)
![Alexa Skill](https://img.shields.io/badge/Alexa-Skill-00CAFF?logo=amazonalexa&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini-8E75B2?logo=googlegemini&logoColor=white)
![DynamoDB](https://img.shields.io/badge/AWS-DynamoDB-4053D6?logo=amazondynamodb&logoColor=white)
![Tests](https://img.shields.io/badge/tests-290%20passing-brightgreen)

Skill personal de Alexa en español que responde preguntas usando la IA de **Google Gemini**, para que Alexa sea más inteligente de forma gratuita.

Es un proyecto **open source**: quien quiera usarla despliega su propia copia con su propia API key de Gemini.

## Objetivo

- Hacer preguntas a Alexa en lenguaje natural y recibir respuestas generadas por Gemini.
- Respuestas cortas y naturales, pensadas para escucharse.
- Mantener el contexto de la conversación durante la sesión y recordar un perfil breve entre visitas.
- Código limpio, probado y fácil de desplegar.

## Qué hace hoy

- Invocación: **asistente nova**, locale **es-US**.
- Preguntas en lenguaje libre (`AskGeminiIntent`). El modelo de interacción cubre frases con y sin tildes, y formas coloquiales o formales (por ejemplo, "quién fue" / "quien fue", "explícame", "dígame").
- Recuerda lo hablado **durante la sesión**: puedes hacer preguntas de seguimiento o decir **cuéntame más**, **dame un ejemplo**, **explícalo más sencillo**, **resume** o **repite**. **Nueva conversación** (o "empezar de nuevo") borra solo el historial de esa sesión.
- Tras cada respuesta, pregunta si quieres algo más: **sí** sigue la conversación y **no** (u otras negaciones) cierra la sesión.
- Memoria **entre sesiones**: guarda un perfil breve (intereses y visitas) y saluda de forma personalizada a quienes vuelven. Si no entiende una pregunta, puede sugerir el interés guardado.
- Puedes decir **olvídame** o **borra mis datos** para borrar ese perfil, con confirmación de sí o no.
- Ayuda, cancelar, salir y mensajes de error claros (timeout, servicio ocupado, pregunta vacía o demasiado larga, etc.).
- Llamadas a Gemini con conexión persistente (keep-alive), presupuesto total de 7 segundos y un reintento si la API responde 503 o 429.

### Ejemplos

- "Alexa, abre asistente nova"
- "cuál es el río más largo del mundo" / "quién ganó el mundial de fútbol de 1930"
- "cuéntame más" / "dame un ejemplo"
- "olvídame" / "borra mis datos"

## Memoria entre sesiones

Nova no guarda las conversaciones completas. Entre una visita y otra solo recuerda un perfil corto, identificado con el `userId` anónimo de Alexa (único por skill; se renueva si desactivas y vuelves a activar la skill).

El perfil guarda:

- Hasta **5 intereses**, ordenados del más reciente al más antiguo. Se deduplican sin importar mayúsculas, tildes o espacios, y cada uno tiene como máximo 40 caracteres.
- `visitCount`, `lastVisitAt`, `createdAt`, `updatedAt` y `schemaVersion` (por si el formato del perfil cambia en el futuro).

### Cómo se actualiza

- Al **abrir** la skill se registra la visita (`visitCount`).
- Al **cerrar** la sesión (cuando dices no, cancelar o salir, o cuando Alexa envía `SessionEnded`) Gemini extrae 1 a 3 temas generales de las preguntas de esa sesión, con un presupuesto de 2,5 segundos. Si no hay un tema claro o la extracción falla, el perfil no se modifica.
- Esa actualización tiene un tope de 3 segundos, para no retrasar el cierre. Si DynamoDB o Gemini fallan o tardan demasiado, Nova sigue respondiendo como si no hubiera perfil.

### Saludo y fallback personalizados

- Primera visita: "Hola, soy Nova. ¿Qué quieres saber?"
- Quien vuelve, sin intereses todavía: "¡Hola de nuevo! Soy Nova. ¿Qué quieres saber hoy?"
- Quien vuelve, con un interés: "¡Hola de nuevo! La última vez hablamos de fútbol. ¿Seguimos con eso o quieres saber otra cosa?"
- Si Nova no entiende una frase y hay un interés guardado: "Perdona, no te entendí. Como te interesa fútbol, puedes preguntarme algo sobre fútbol…". Si no hay interés o no se puede leer el perfil, usa el mensaje genérico.

### Olvídame

Di **olvídame**, **borra mis datos** o una frase parecida. Nova pide confirmación ("¿Seguro que quieres que olvide todo lo que sé de ti?"). **Sí** borra el perfil almacenado y el historial de la sesión; **no** lo deja como está. Si después dices otra cosa (no un sí o un no), la confirmación se cancela y un "sí" posterior no borra nada por error.

Esto no es lo mismo que **nueva conversación**, que solo olvida lo hablado en la sesión actual.

### Dónde se guarda

En una skill **Alexa-hosted**, el perfil vive en la tabla de DynamoDB que Amazon ya proporciona (`DYNAMODB_PERSISTENCE_TABLE_NAME`). La clave de partición es `id` (el `userId` de Alexa). DynamoDB no tiene un esquema fijo: la forma del registro la define la entidad `UserProfile`. No hace falta ninguna migración SQL.

En local y en las pruebas, si esa variable no está definida, el perfil se guarda en memoria y solo dura mientras el proceso esté en marcha.

Para ver los registros en la consola de Alexa: pestaña **Code** → botón **DynamoDB** → **Explore table items** (Explorar elementos).

## Stack

- **Lenguaje:** JavaScript (Node.js, CommonJS).
- **Alexa:** ASK SDK (`ask-sdk-core`) y ASK CLI.
- **IA:** Google Gemini, llamado con el módulo nativo `https` (keep-alive). No se usa el paquete `@google/genai`.
- **Modelo por defecto:** `gemini-3.1-flash-lite` (configurable con `GEMINI_MODEL`).
- **Hosting:** skill Alexa-hosted (AWS Lambda).
- **Persistencia:** tabla DynamoDB de Alexa-hosted para el perfil de usuario; en local y en las pruebas se usa un repositorio en memoria.
- **Calidad:** Jest 29, ESLint 9 y Prettier 3 en la raíz del repositorio.
- **CI:** GitHub Actions corre lint, revisión de formato y tests en cada push y pull request a `main` y `dev`.

El builder de Alexa-hosted usa **Node 16**. Por eso `lambda/package.json` solo incluye dependencias de runtime. Jest, ESLint, Prettier y los scripts de desarrollo viven en el `package.json` de la raíz, que Amazon no instala.

## Arquitectura

El código del Lambda sigue **Arquitectura Limpia**, con las dependencias apuntando siempre hacia el dominio:

```
lambda/src/
├── domain/            # Entidades (Question, Conversation, Message, UserProfile), puertos y errores
├── application/       # Casos de uso (preguntas, saludo, perfil, olvídame y reset de conversación)
├── infrastructure/    # GeminiProvider, configuración y persistencia (DynamoDB, memoria y sesión)
├── presentation/      # Handlers de Alexa, interceptores, messages y speech
└── container.js       # Composición de dependencias
lambda/tests/          # Pruebas unitarias (Jest, se ejecutan desde la raíz)
```

```mermaid
flowchart LR
    U[Usuario] --> A[Alexa]
    A --> P[Presentation: Handlers]
    P --> C[Application: Casos de uso]
    C --> D[Domain: Puertos]
    I[Infrastructure: Gemini] -.implementa.-> D
    I --> G[(Google Gemini API)]
    R[Infrastructure: DynamoDB o memoria] -.implementa.-> D
    R --> T[(Tabla de perfiles)]
```

## Cómo empezar

Guía de instalación: [docs/INSTALACION.md](docs/INSTALACION.md).

1. Clona el repositorio y, en la raíz, copia `.env.example` a `.env`. Completa `GEMINI_API_KEY` con tu clave de [Google AI Studio](https://aistudio.google.com/).
2. Instala las dependencias de desarrollo y ejecuta las pruebas:

```bash
npm install
npm test
npm run test:coverage
```

3. Revisa y corrige el estilo del código:

```bash
npm run lint          # revisa el código con ESLint
npm run lint:fix      # corrige lo que ESLint pueda arreglar solo
npm run format        # formatea con Prettier
npm run format:check  # verifica el formato sin cambiar archivos
```

4. Para probar Gemini en local (usa el `.env` de la raíz):

```bash
npm run ask:gemini -- "¿Cuál es el río más largo del mundo?"
```

En local, el perfil de usuario se guarda en memoria (no se usa DynamoDB) salvo que definas `DYNAMODB_PERSISTENCE_TABLE_NAME`.

La API key se configura fuera del repositorio (variable de entorno o archivo `.env` local, que está en `.gitignore`). Nunca se sube a GitHub.

### Integración continua

El workflow `.github/workflows/ci.yml` instala dependencias y corre `lint`, `format:check` y `npm test`. Si el nombre de la rama contiene `hotfix`, los tests se saltan para agilizar correcciones urgentes. El lint y el formato se revisan siempre.

### Despliegue

Este skill está pensado para **Alexa-hosted**. El código del Lambda se publica haciendo push al repositorio CodeCommit que Alexa asocia a la skill. Si cambias el modelo de interacción (`skill-package/interactionModels`), hay que pulsar **Build skill** en la consola de Alexa para que el cambio tenga efecto. Después puedes probarla en la pestaña **Test**.

La tabla de DynamoDB del perfil ya viene con el hosting: no hay que crearla ni migrarla a mano. Para consultar los elementos, usa el botón **DynamoDB** de la pestaña **Code**.

## Variables de entorno

Ver `.env.example`. La API key nunca se sube al repositorio.

| Variable                          | Descripción                                                                                    |
| --------------------------------- | ---------------------------------------------------------------------------------------------- |
| `GEMINI_API_KEY`                  | API key gratuita de Google AI Studio                                                           |
| `GEMINI_MODEL`                    | Modelo a usar (por defecto `gemini-3.1-flash-lite`)                                            |
| `DYNAMODB_PERSISTENCE_TABLE_NAME` | Tabla del perfil. En Alexa-hosted la define Amazon; si no está, el perfil se guarda en memoria |
| `DYNAMODB_PERSISTENCE_REGION`     | Región de la tabla, cuando aplica. También la suele proporcionar el hosting                    |

No hace falta añadir las variables de DynamoDB a tu `.env` local, salvo que quieras apuntar a una tabla concreta.

## Licencia

MIT © 2026 [Stiven Chacon](https://github.com/Stiven-Chacon) · [Portafolio](https://stivenchacon.netlify.app/)
