# Guía de instalación

Cómo clonar, probar y desplegar tu propia copia de **Asistente Nova**.

## 1. Requisitos

- **Node.js 20** y **Git**
- **ASK CLI:** `npm install -g ask-cli`
- Cuenta de [Amazon Developer](https://developer.amazon.com/)
- API key de Gemini, en [Google AI Studio](https://aistudio.google.com/)

## 2. Clonar e instalar

```bash
git clone https://github.com/Stiven-Chacon/alexa-gemini-skill.git
cd alexa-gemini-skill
npm install
```

Solo en la raíz. No hace falta `npm install` en `lambda/`: Alexa instala esas dependencias al desplegar.

## 3. Crear el `.env`

```bash
cp .env.example .env
```

Edita el archivo (está en `.gitignore`: no se sube a GitHub):

```
GEMINI_API_KEY=tu_api_key
GEMINI_MODEL=gemini-3.1-flash-lite
```

En local, este `.env` de la raíz sirve para las pruebas y para `npm run ask:gemini`. En Alexa, la skill lee `lambda/.env` (paso 5).

## 4. Correr las pruebas

```bash
npm test
npm run lint
```

Opcional: `npm run ask:gemini -- "¿Cuál es el río más largo del mundo?"`

## 5. Desplegar a Alexa-hosted

1. En la [consola de Alexa](https://developer.amazon.com/alexa/console/ask), crea un skill **Alexa-hosted** (Node.js), idioma **es-US**.
2. En la pestaña **Code**, copia la URL de Git y añádela como remoto (usa las credenciales de esa pestaña si te las pide):

```bash
git remote add alexa <url-de-la-consola>
```

3. Copia la clave a `lambda/.env`, déjala en una rama local (`deploy/alexa`) y súbela **solo** al remoto `alexa`, nunca a GitHub:

```bash
cp .env lambda/.env
git checkout -b deploy/alexa
git add -f lambda/.env
git commit -m "chore: add lambda env for Alexa-hosted"
git push alexa deploy/alexa:master
```

Para actualizar: `git checkout deploy/alexa`, `git merge dev` y `git push alexa deploy/alexa:master`.

## 6. Build y probar

1. Pestaña **Build** → **Build Model** (el push también reconstruye el modelo).
2. Pestaña **Test** → activa **Development**.
3. Di: "abre asistente nova".

## Problemas comunes

- Si fallan los tests, corre `npm install` en la raíz, no en `lambda/`.
- Si Nova no conecta con Gemini, confirma que `lambda/.env` está en lo que subiste a `alexa` (y no a GitHub).
- Si no entiende las frases, vuelve a pulsar **Build Model** y prueba otra vez en **Test**.
