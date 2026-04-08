# 💬 WhatsApp Chatbot Backend – Spring Boot

A simple WhatsApp chatbot backend simulation built with **Java** and **Spring Boot** as part of an internship assignment. It exposes a REST API webhook endpoint that accepts simulated WhatsApp messages and responds with predefined replies.

---

## 📌 Features

- ✅ REST API endpoint (`POST /webhook`) to receive simulated WhatsApp messages
- ✅ Accepts JSON input with `from` and `message` fields
- ✅ Predefined smart replies:
  - `Hi` / `Hello` → `"Hello! How can I help you today?"`
  - `Bye` → `"Goodbye! Have a great day!"`
  - `Help` → Lists available commands
  - Unknown input → `"Sorry, I didn't understand that. Type 'Help' to see available commands."`
- ✅ Logs all incoming messages and replies to the console
- ✅ Tested locally using Postman

---

## 🛠️ Tech Stack

| Technology     | Details              |
|----------------|----------------------|
| Language       | Java 21              |
| Framework      | Spring Boot v3.2.0   |
| Server         | Apache Tomcat (embedded) |
| Build Tool     | Maven                |
| IDE            | Eclipse              |
| Testing Tool   | Postman              |

---

## 📂 Project Structure

```
whatsapp-chatbot/
├── src/
│   └── main/
│       └── java/
│           └── c.c.w/
│               ├── WhatsappChatbotApplication.java
│               ├── controller/
│               │   └── WebhookController.java
│               ├── service/
│               │   └── ChatbotService.java
│               └── model/
│                   └── MessageRequest.java
├── pom.xml
└── README.md
```

---

## 🚀 How to Run Locally

### Prerequisites
- Java 21+
- Maven
- Eclipse IDE (or any IDE)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/Tulasi-byte/whatsapp-chatbot.git
   cd whatsapp-chatbot
   ```

2. **Build the project**
   ```bash
   mvn clean install
   ```

3. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

4. The server starts on **`http://localhost:8080`**

---

## 🧪 Testing with Postman

Send a `POST` request to:
```
http://localhost:8080/webhook
```

### Request Body (JSON)
```json
{
  "from": "+91-9876543210",
  "message": "Hi"
}
```

### Sample Responses

| Message Sent | Bot Reply |
|---|---|
| `Hi` | `Hello! How can I help you today?` |
| `Hello` | `Hello! How can I help you today?` |
| `Bye` | `Goodbye! Have a great day!` |
| `Help` | Lists available commands |
| `Good Day` | `Sorry, I didn't understand that. Type 'Help' to see available commands.` |

### Example Response Body
```json
{
  "to": "+91-9876543210",
  "reply": "Hello! How can I help you today?",
  "status": "delivered"
}
```

---

## 📸 Screenshots

### Spring Boot Server Running
> Console showing the app started successfully on port 8080 with incoming messages being logged and replied to.

### Postman – Webhook Test
> POST request to `localhost:8080/webhook` returning `200 OK` with the bot's reply.

---

## 📋 API Reference

### `POST /webhook`

**Request:**
```json
{
  "from": "<phone_number>",
  "message": "<user_message>"
}
```

**Response:**
```json
{
  "to": "<phone_number>",
  "reply": "<bot_reply>",
  "status": "delivered"
}
```

---

## 📝 Assignment Requirements Checklist

- [x] REST API endpoint (`/webhook`) accepting POST requests
- [x] JSON input simulating WhatsApp messages
- [x] Predefined replies (Hi → Hello, Bye → Goodbye)
- [x] All incoming messages are logged
- [x] Deployed locally and tested with screenshots
- [ ] Bonus: Deploy on Render (in progress)

---

## 👤 Author

**TULASI HR**  
Internship Assignment Submission  
[GitHub](https://github.com/Tulasi-byte/whatsapp-chatbot.git)
