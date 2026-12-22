<div align="center">

  <img src="Recursos/Escudo IE Rodolfo Castro.png" alt="Escudo Institución Educativa Rodolfo Castro Castro" width="140" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="Recursos/Logo Sena.png" alt="Logo SENA" width="140" />

  # 🤖 RodiBot

  **Tu amigo digital de bienestar escolar**

  Chatbot educativo diseñado para acompañar emocionalmente a estudiantes de secundaria en temas como convivencia, estrés académico, motivación, situaciones familiares y seguridad digital.

  <br/>

  ![Estado](https://img.shields.io/badge/estado-proyecto%20de%20portafolio-blue)
  ![Año](https://img.shields.io/badge/año-2025-6aa84f)
  ![Plataforma](https://img.shields.io/badge/plataforma-Telegram-26A5E4?logo=telegram&logoColor=white)
  ![Hecho con](https://img.shields.io/badge/hecho%20con-BotPenguin-7B61FF)
  ![Licencia](https://img.shields.io/badge/licencia-MIT-orange)

</div>

<br/>

<p align="center">
  <img src="Recursos/Afiche RodiBot.jpg" alt="Afiche promocional de RodiBot" width="720" />
</p>

---

## 📌 Descripción

**RodiBot** fue creado en 2025 como un proyecto escolar para la **Institución Educativa Rodolfo Castro Castro** (Valledupar, Colombia), en articulación con el **SENA**, y presentado en la feria tecnológica del SENA (24 de octubre de 2025).

Nace como respuesta a una necesidad concreta: ofrecer un **primer recurso de escucha y orientación básica** a estudiantes en contextos donde el acceso a acompañamiento profesional puede ser limitado. RodiBot no reemplaza la labor de orientadores o psicólogos; su función es orientar, contener y redirigir a canales de ayuda cuando la situación lo requiere.

> **Estado del proyecto:** conservado como pieza de portafolio. El flujo conversacional fue construido en BotPenguin y exportado en este repositorio; la plataforma puede haber cambiado desde entonces, por lo que la importación directa podría requerir ajustes.

---

## 📑 Tabla de contenidos

- [Descripción](#-descripción)
- [Propósito](#-propósito)
- [Contexto institucional](#-contexto-institucional)
- [Funcionalidades principales](#-funcionalidades-principales)
- [Tecnologías utilizadas](#-tecnologías-utilizadas)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Documentación incluida](#-documentación-incluida)
- [Acceso y demo](#-acceso-y-demo)
- [Cómo replicar el proyecto](#-cómo-replicar-el-proyecto)
- [Resultados](#-resultados)
- [Consideraciones éticas](#-consideraciones-éticas)
- [Autores y créditos](#-autores-y-créditos)
- [Licencia](#-licencia)

---

## 🌟 Propósito

Brindar a estudiantes de secundaria un espacio digital seguro y cercano donde puedan:

- Recibir orientación inicial frente a situaciones de convivencia o malestar emocional.
- Encontrar consejos prácticos para manejar el estrés académico y la motivación.
- Conocer pautas básicas de seguridad digital.
- Ser redirigidos a líneas oficiales de ayuda en Colombia cuando la situación lo amerite.

---

## 🏫 Contexto institucional

Proyecto desarrollado para:

| Institución | Rol |
|---|---|
| **Institución Educativa Rodolfo Castro Castro** | Institución educativa donde se identificó la necesidad y se validó el proyecto con estudiantes. |
| **SENA (Servicio Nacional de Aprendizaje)** | Marco de la feria tecnológica en la que se presentó el proyecto (Valledupar, Cesar). |

<p align="center">
  <img src="Recursos/Escudo IE Rodolfo Castro.png" alt="Escudo IE Rodolfo Castro Castro" height="110" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="Recursos/Logo Sena.png" alt="Logo SENA" height="110" />
</p>

---

## 📚 Funcionalidades principales

- **Menú temático con botones interactivos:**
  - 🎒 Bullying y convivencia
  - 📚 Estrés académico
  - 💡 Motivación
  - 🏠 Problemas en casa
  - 🌐 Seguridad digital
  - 🗣️ Conversación libre con IA
- **Respuestas empáticas** con lenguaje cercano, emojis y consejos prácticos.
- **Técnicas de apoyo** (por ejemplo, respiración 4-4-4 y Pomodoro 25/5).
- **Protocolo de emergencia** con redirección a líneas de atención en Colombia: **123** y **Línea 141 (ICBF)**.
- **Agente de IA** para interpretar mensajes abiertos (por ejemplo: "estoy triste", "no sé qué hacer").
- **Flujo de retorno al menú** para explorar varios temas en una misma conversación.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| **BotPenguin** | Construcción de los flujos conversacionales (plataforma no-code). |
| **Telegram** | Canal de despliegue del chatbot. |
| **Google Gemini** | Agente de IA para respuestas abiertas. |
| **JSON** | Exportación/estructura de los guiones conversacionales. |
| **Excel** | Registro y análisis de encuestas de validación. |
| **Word** | Documentación técnica y tutorial de replicación. |

---

## 🗂️ Estructura del repositorio

```text
RodiBot/
├── Documentacion/          # Documentación técnica, tutorial y material de apoyo
│   ├── Documentacion RodiBot.docx
│   ├── Tutorial Claro y Práctico – RodiBot con BotPenguin.docx
│   ├── Persona - RodiBot.docx
│   └── Enlace de RodiBot.docx
├── Encuesta/               # Evidencia de validación con estudiantes
│   └── Encuesta - RodiBot.xlsx
├── Flujos/                 # Exportación de los flujos del bot (BotPenguin)
│   ├── Guion 1.json
│   └── Agente IA.json
├── Recursos/               # Identidad visual, afiche, QR y material gráfico
│   ├── Afiche RodiBot.jpg
│   ├── Escudo IE Rodolfo Castro.png
│   ├── Logo Sena.png
│   ├── RodiBot.png / RodiBot Sin Fondo.png
│   ├── QR Telegram.jpg
│   └── ...
├── LICENSE
└── README.md
```

---

## 🧠 Documentación incluida

- `Documentacion/Documentacion RodiBot.docx` — marco conceptual, metodología y resultados.
- `Documentacion/Tutorial Claro y Práctico – RodiBot con BotPenguin.docx` — guía paso a paso para replicar el bot.
- `Documentacion/Persona - RodiBot.docx` — definición de la personalidad/voz de RodiBot.
- `Documentacion/Enlace de RodiBot.docx` — enlace y QR de acceso.
- `Encuesta/Encuesta - RodiBot.xlsx` — opiniones reales de estudiantes sobre la utilidad del bot.
- `Flujos/Guion 1.json` — flujo conversacional principal.
- `Flujos/Agente IA.json` — configuración del agente de IA.
- `Recursos/` — afiche, logos institucionales, QR e imágenes del personaje.

---

## 🔗 Acceso y demo

- **Bot en Telegram:** [@rccrodi_bot](https://t.me/rccrodi_bot)  
  > Nota: al ser un proyecto de 2025, la disponibilidad del bot depende de la configuración vigente en BotPenguin/Telegram.
- **Video tutorial (flujo normal):** [Ver en Google Drive](https://drive.google.com/file/d/1naUmHqPCOKiY7uTd_UyfVkkY1eNIylGF/view?usp=sharing)
- **Video tutorial (agente IA):** [Ver en Google Drive](https://drive.google.com/file/d/1zwscqab74kKhZOHojLGrcGXYyroOAYCU/view?usp=sharing)

<p align="center">
  <img src="Recursos/QR Telegram.jpg" alt="QR de acceso a RodiBot en Telegram" width="220" />
</p>

---

## 🚀 Cómo replicar el proyecto

> La interfaz de BotPenguin puede haber cambiado desde 2025. Los pasos siguientes describen el proceso original y sirven como referencia.

1. Crea una cuenta en [BotPenguin](https://botpenguin.com).
2. Revisa el tutorial incluido en `Documentacion/Tutorial Claro y Práctico – RodiBot con BotPenguin.docx`.
3. Importa o reconstruye los flujos conversacionales usando `Flujos/Guion 1.json` y `Flujos/Agente IA.json`.
4. Personaliza el avatar, el menú y las respuestas según el contexto de tu institución.
5. Conecta el bot a Telegram mediante el token del bot.
6. Prueba el flujo con estudiantes y ajusta el contenido con base en la retroalimentación.

---

## 🧪 Resultados

- Bot funcional probado con estudiantes de secundaria.
- Alta aceptación en encuestas: el **100%** de los participantes consideró que el bot cumple con el propósito del proyecto.
- Proyecto presentado en la **feria tecnológica del SENA** (Valledupar, 24 de octubre de 2025).
- Material replicable para otras instituciones educativas (flujos, tutorial y documentación).

---

## ⚠️ Consideraciones éticas

- RodiBot **no solicita datos personales sensibles**.
- **No reemplaza** la labor de orientadores, psicólogos ni profesionales de la salud.
- Ante situaciones delicadas, el bot redirige al estudiante hacia un adulto de confianza o a líneas oficiales de ayuda en Colombia:
  - **123** — línea de emergencias.
  - **141** — Línea de protección infantil del ICBF.

---

## 👤 Autores y créditos

**Autores**
- **Andrés Zapata**
- **Maira Torres**

**Contexto académico**
- Institución Educativa Rodolfo Castro Castro — Valledupar, Cesar, Colombia.
- Proyecto presentado en la feria tecnológica del SENA (2025).

**Agradecimientos**
- Docentes de la Institución Educativa Rodolfo Castro Castro por el acompañamiento.
- SENA, por el espacio de la feria tecnológica.
- Estudiantes que participaron en las pruebas y encuestas.
- Docentes orientadores que validaron los flujos conversacionales.

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia [MIT](./LICENSE), con fines educativos y sociales.  
Si deseas replicarlo en tu institución, puedes hacerlo mencionando a RodiBot y a sus autores.
