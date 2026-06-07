# ChatApp

A real-time group chat application built with Spring Boot and WebSockets. Users join a shared chat room, see join/leave notifications, and exchange messages instantly using STOMP over SockJS.

## Features

- Real-time messaging with WebSocket (STOMP + SockJS)
- Public chat room broadcast to all connected users
- Join and leave notifications
- Simple browser UI with username entry and message input
- In-memory message broker (no external dependencies required)

## Tech Stack 

| Layer | Technology |
|-------|------------|
| Backend | Java 17, Spring Boot 4.0.6 |
| WebSocket | Spring WebSocket, STOMP, SockJS |
| Frontend | HTML, CSS, JavaScript |
| Client libraries | SockJS Client, StompJS |
| Build | Maven |

## Prerequisites

- Java 17 or later
- Maven (or use the included Maven Wrapper)

## Getting Started

### 1. Clone or open the project

```bash
cd ChatApp
```

### 2. Run the application

Using the Maven Wrapper:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

The app starts on **http://localhost:8080** by default.

### 3. Open the chat UI

1. Go to [http://localhost:8080](http://localhost:8080)
2. Enter a username
3. Click **Start Chatting**
4. Send messages in the chat room

Open the same URL in another browser tab or window to test multi-user chat.

## How It Works

```
Browser (SockJS + STOMP)
        |
        v
   /ws endpoint
        |
        v
 STOMP Message Broker
        |
   +----+----+
   |         |
/app/*    /topic/*
   |         |
ChatController  subscribers
```

- Clients connect to `/ws` using SockJS.
- Messages sent to `/app/*` are routed to server-side handlers.
- Messages published to `/topic/*` are broadcast to subscribed clients.

### STOMP Destinations

| Destination | Direction | Purpose |
|-------------|-----------|---------|
| `/app/chat.addUser` | Client → Server | Register username and announce join |
| `/app/chat.sendMessage` | Client → Server | Send a chat message |
| `/topic/public` | Server → Clients | Broadcast join, leave, and chat events |

### Message Types

| Type | Description |
|------|-------------|
| `JOIN` | User entered the chat room |
| `LEAVE` | User disconnected |
| `CHAT` | Standard chat message |

Example payload:

```json
{
  "sender": "alice",
  "message": "Hello everyone!",
  "type": "CHAT"
}
```

## Project Structure

```
src/main/java/com/vertexlab/ChatApp/
├── ChatAppApplication.java          # Application entry point
├── config/
│   ├── WebSocketConfig.java         # STOMP/WebSocket broker setup
│   ├── WebConfig.java               # Static UI resource mapping
│   └── WebSocketEventListner.java   # Handles disconnect/leave events
├── controller/
│   └── ChatController.java          # Chat message handlers
├── model/
│   └── ChatMessage.java             # Chat message model
└── util/
    └── MessageType.java             # JOIN, LEAVE, CHAT enum

src/main/resources/
├── application.yaml                 # App configuration
└── view/
    ├── index.html                   # Chat UI
    ├── css/style.css                # Styles
    └── js/chat.js                   # WebSocket client logic
```

## Configuration

Default settings are in `src/main/resources/application.yaml`:

```yaml
spring:
  application:
    name: ChatApp
```

To change the server port:

```yaml
server:
  port: 8081
```

## Development

### Build

```bash
./mvnw clean package
```

### Run tests

```bash
./mvnw test
```

### Run the packaged JAR

```bash
java -jar target/ChatApp-0.0.1-SNAPSHOT.jar
```

## Troubleshooting

### "Start Chatting" does nothing or the page reloads

- Make sure you open the app at **http://localhost:8080**, not by opening `index.html` directly from the filesystem.
- Hard refresh the page (Cmd+Shift+R on macOS, Ctrl+Shift+R on Windows).
- Check the browser console for JavaScript errors. The STOMP library must load successfully from the CDN.

### Could not connect to WebSocket server

- Confirm the Spring Boot app is running.
- Verify port 8080 is free, or update the port in `application.yaml`.
- Check that `/ws/info` returns a JSON response when the server is up.

### Port already in use

Stop the process using port 8080, or configure a different port in `application.yaml`.

## License

This project is provided as-is for learning and development purposes.
