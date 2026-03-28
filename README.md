# Chatbot Sales API

API backend para un chatbot conversacional enfocado en ventas, catálogo de productos y simulación de pedidos.

---

## Descripción

Esta API permite simular un asistente virtual de ventas que guía al usuario a través de un flujo conversacional estructurado.

El sistema está diseñado como una base escalable para soluciones más avanzadas, incluyendo integración futura con inteligencia artificial, WhatsApp bots o plataformas de e-commerce.

---

## Tecnologías

* Node.js
* TypeScript
* Express
* CORS
* Arquitectura modular

---

## Endpoints

### Health Check

GET `/health`

Verifica que la API está activa.

**Respuesta:**

```json
{
  "success": true,
  "message": "Chatbot API is running"
}
```

---

### Chat

POST `/api/chat`

Endpoint principal para interactuar con el chatbot.

**Body:**

```json
{
  "message": "hola"
}
```

**Respuesta:**

```json
{
  "botReply": "Hola! Soy tu asistente virtual..."
}
```

---

## Flujo del chatbot

El chatbot sigue un flujo guiado:

1. Saludo inicial
2. Selección de categoría (bebidas, botanas, etc.)
3. Selección de producto
4. Selección de cantidad
5. Confirmación de pedido

---

## Deploy

API disponible en producción:

```
https://chatbot-sales-api-production.up.railway.app
```

---

## Instalación local

```bash
git clone <repo>
cd chatbot-sales-api
npm install
npm run dev
```

---

## Scripts

```bash
npm run dev     # modo desarrollo
npm run build   # compila TypeScript
npm start       # ejecuta en producción
```

---

## Variables de entorno

Este proyecto no requiere variables obligatorias para funcionar.

Ejemplo opcional:

```env
PORT=3000
```

---

## Notas

* Este proyecto representa una implementación base sin IA
* Diseñado para evolucionar a chatbot inteligente
* Ideal para integraciones con CRM, e-commerce o automatización

---

## Autor

Martín Hernández

Full-Stack Developer | API Integrations | Microservices
