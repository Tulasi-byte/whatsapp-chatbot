# WhatsApp Chatbot Backend Simulation
### Built with Java 17 + Spring Boot 3.2

A REST API that simulates a WhatsApp chatbot webhook — receives messages and responds with predefined replies.

---

## 🚀 Features
- `POST /webhook` — accepts JSON messages and returns bot replies
- `GET /webhook` — health check endpoint
- Predefined replies: Hi → Hello, Bye → Goodbye, Help, Hours, About
- All messages logged with timestamps to the console

---

## 📦 Prerequisites
- Java 17+
- Maven 3.8+

---

## ▶️ Run Locally

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/whatsapp-chatbot.git
cd whatsapp-chatbot

# Build & run
mvn spring-boot:run
```

Server starts at: `http://localhost:8080`

---

## 🧪 Test the API

### Health Check
```bash
curl http://localhost:8080/webhook
```

### Send a message
```bash
curl -X POST http://localhost:8080/webhook \
  -H "Content-Type: application/json" \
  -d '{"from": "+91-9876543210", "message": "Hi"}'
```

**Response:**
```json
{
  "to": "+91-9876543210",
  "reply": "Hello! How can I help you today?",
  "status": "delivered"
}
```

### Try other messages
```bash
# Bye
curl -X POST http://localhost:8080/webhook \
  -H "Content-Type: application/json" \
  -d '{"from": "+91-9876543210", "message": "Bye"}'

# Help
curl -X POST http://localhost:8080/webhook \
  -H "Content-Type: application/json" \
  -d '{"from": "+91-9876543210", "message": "Help"}'
```

---

## 💬 Supported Commands

| Message  | Reply                                                          |
|----------|----------------------------------------------------------------|
| Hi/Hello | Hello! How can I help you today?                               |
| Bye/Goodbye | Goodbye! Have a great day!                                  |
| Help     | Available commands: Hi, Bye, Help, Hours, About                |
| Hours    | We are available 24/7 for your queries!                        |
| About    | I am a WhatsApp chatbot simulation built with Java & Spring Boot. |
| (other)  | Sorry, I didn't understand that. Type 'Help'...                |

---

## ☁️ Deploy on Render (Free Hosting)

1. Push this repo to GitHub
2. Go to [render.com](https://render.com) → New → Web Service
3. Connect your GitHub repo
4. Set:
   - **Runtime:** Java
   - **Build Command:** `mvn clean package -DskipTests`
   - **Start Command:** `java -jar target/whatsapp-chatbot-0.0.1-SNAPSHOT.jar`
5. Click **Deploy** — your public URL will appear in ~2 minutes

---

## 📁 Project Structure

```
src/
├── main/java/com/chatbot/whatsapp/
│   ├── WhatsappChatbotApplication.java   ← Entry point
│   ├── controller/
│   │   └── WebhookController.java        ← REST endpoints
│   ├── model/
│   │   ├── MessageRequest.java           ← Input JSON model
│   │   └── MessageResponse.java          ← Output JSON model
│   └── service/
│       └── ChatbotService.java           ← Reply logic + logging
└── resources/
    └── application.properties
```

---

## 👤 Author
Built for internship assignment submission — [Your Name]
