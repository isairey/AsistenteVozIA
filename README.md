<div align="center">

<img width="220" src="https://cdn-icons-png.flaticon.com/512/4712/4712027.png" />

# 🤖 LLM Powered Voice Assistant

### Asistente de voz inteligente con IA desarrollado en Python 🚀

<p align="center">
  <b>LLM Powered Voice Assistant</b> es un asistente de voz impulsado por modelos de lenguaje e inteligencia artificial, diseñado para funcionar en Raspberry Pi, Windows, Mac y otros sistemas, ofreciendo entrada y salida de voz en tiempo real.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-VoiceAssistant-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/LLM-AI_Assistant-blueviolet?style=for-the-badge">
  <img src="https://img.shields.io/badge/WebRTC-VAD-ff9800?style=for-the-badge">
  <img src="https://img.shields.io/badge/RaspberryPi-Compatible-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white">
</p>

<p align="center">
  <a href="#-acerca-del-proyecto">Acerca</a> •
  <a href="#-características">Características</a> •
  <a href="#-tecnologías-utilizadas">Tecnologías</a> •
  <a href="#-instalación">Instalación</a> •
  <a href="#-configuración">Configuración</a>
</p>

</div>

---

# 🌌 Acerca del proyecto

**LLM Powered Voice Assistant** es un proyecto de inteligencia artificial diseñado para crear asistentes virtuales con reconocimiento y respuesta por voz utilizando modelos LLM y procesamiento de audio en tiempo real.

El sistema permite:

- 🎤 Capturar voz en tiempo real
- 🧠 Procesar lenguaje natural con IA
- 🔊 Generar respuestas de voz
- 🤖 Integrar agentes conversacionales
- ⚡ Detectar actividad de voz automáticamente
- 🌐 Funcionar en múltiples plataformas
- 📡 Conectarse con APIs de IA
- 🚀 Crear asistentes personalizados

---

# ✨ Características

## 🎙️ Reconocimiento de voz

- Captura de audio en tiempo real
- Detección automática de voz (VAD)
- Procesamiento eficiente
- Soporte multiplataforma

---

## 🧠 Inteligencia artificial

- Integración con LLMs
- Conversaciones dinámicas
- Respuestas inteligentes
- Personalización de agentes

---

## 🔊 Síntesis de voz

- Generación de audio automática
- Respuestas habladas
- Comunicación bidireccional
- Experiencia inmersiva

---

## 🌐 Compatibilidad

- 🍓 Raspberry Pi
- 💻 Windows
- 🍎 macOS
- 🐧 Linux

---

# 👨‍💻 Arquitectura del sistema

## 🎤 Entrada de voz

Sistema encargado de capturar y procesar audio desde el micrófono.

### Funcionalidades

- Captura de voz
- Filtrado de audio
- Detección VAD
- Procesamiento en tiempo real

---

## 🧠 Motor de IA

Módulo principal encargado de interpretar y responder mensajes.

### Funcionalidades

- Procesamiento NLP
- Integración Carter API
- Gestión conversacional
- Generación de respuestas

---

## 🔊 Salida de voz

Sistema encargado de reproducir respuestas generadas.

### Funcionalidades

- Conversión texto a voz
- Streaming de audio
- Reproducción dinámica
- Comunicación natural

---

# 🛠️ Tecnologías utilizadas

## ⚙️ Backend & IA

<p>
  <img src="https://skillicons.dev/icons?i=python" />
</p>

- Python
- Carter API
- PyWebRTCVad
- AI Assistants

---

## 🎧 Audio Processing

- PyAudio
- PortAudio
- Voice Activity Detection
- Audio Streaming

---

## 🧰 Herramientas

<p>
  <img src="https://skillicons.dev/icons?i=git,github,vscode" />
</p>

- Git
- GitHub
- VS Code
- Raspberry Pi

---

# 📂 Estructura del proyecto

```bash
LLM-Voice-Assistant/
│
├── app.py
├── requirements.txt
├── audio/
├── models/
├── utils/
├── config/
├── assets/
└── README.md
```

---

# ⚡ Instalación

## 📋 Requisitos

- Python 3
- Pip
- Micrófono
- Carter API Key
- PortAudio

---

# 🚀 Configuración del proyecto

## 1️⃣ Clonar repositorio

```bash
git clone https://github.com/usuario/llm-voice-assistant.git
```

---

## 2️⃣ Entrar al proyecto

```bash
cd llm-voice-assistant
```

---

## 3️⃣ Instalar dependencias

```bash
pip install -r requirements.txt
```

---

# 🍎 Configuración para Mac M1

## 1️⃣ Instalar PortAudio

```bash
brew install portaudio
```

---

## 2️⃣ Crear archivo de configuración

```bash
nano ~/.pydistutils.cfg
```

---

## 3️⃣ Agregar configuración

```ini
[build_ext]
include_dirs=/opt/homebrew/Cellar/portaudio/19.7.0/include/
library_dirs=/opt/homebrew/Cellar/portaudio/19.7.0/lib/
```

> Reemplaza `19.7.0` por tu versión instalada de PortAudio.

---

# ▶️ Ejecutar aplicación

## 🚀 Iniciar asistente

```bash
python app.py --key your-api-key --user=UNIQUE_STRING
```

---

# 🤖 Funcionalidades principales

## 🎤 Captura de voz

- Audio en tiempo real
- Reconocimiento automático
- Detección inteligente
- Entrada por micrófono

---

## 🧠 Procesamiento IA

- Conversaciones dinámicas
- Respuestas contextuales
- Integración con APIs
- Agentes inteligentes

---

## 🔊 Respuesta hablada

- Audio generado automáticamente
- Voz sintetizada
- Comunicación natural
- Output en tiempo real

---

# 📡 API & Servicios

## 🌐 Carter API

El sistema utiliza Carter AI para:

- Gestión conversacional
- Respuestas inteligentes
- Personalización de personajes
- Integración de asistentes IA

---

# 📊 Funcionalidades avanzadas

## ⚡ Voice Activity Detection

- Activación automática
- Optimización de recursos
- Detección de silencio
- Procesamiento inteligente

---

## 🌍 Compatibilidad multiplataforma

- Raspberry Pi
- Windows
- Linux
- macOS

---

# 🧠 Objetivos del proyecto

## 🎯 Aprendizaje y desarrollo

- Inteligencia artificial
- Procesamiento de voz
- NLP y asistentes virtuales
- Sistemas conversacionales
- APIs de IA
- Python avanzado
- Automatización inteligente

---

# 🚧 Roadmap

## 🔮 Próximas mejoras

- 🤖 Integración con más LLMs
- 🌐 Modo offline
- 📱 Aplicación móvil
- 🧠 Mejor reconocimiento de voz
- 🔊 Voces más naturales
- ☁️ Integración cloud
- 🎛️ Dashboard de configuración

---

# 🤝 Contribuciones

Las contribuciones son bienvenidas ❤️

## Cómo contribuir

1. Fork del proyecto

```bash
git checkout -b feature/new-feature
```

2. Commit

```bash
git commit -m "✨ Add new feature"
```

3. Push

```bash
git push origin feature/new-feature
```

4. Pull Request 🚀

---

# 👨‍💻 Desarrollador

<div align="center">

## AI Voice Assistant Developer

Desarrollador enfocado en asistentes virtuales, procesamiento de voz e inteligencia artificial 🚀

</div>

---

# 🌟 Apoya el proyecto

⭐ Dale una estrella  
🍴 Haz fork  
📢 Comparte el proyecto

---

# 📜 Licencia

Proyecto open source orientado al aprendizaje de asistentes virtuales, inteligencia artificial y procesamiento de voz en Python.

---

<div align="center">

### 🤖 LLM Powered Voice Assistant — inteligencia artificial conversacional con voz 🚀

</div>
