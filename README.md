# Chat Messenger Java

A simple, beginner-friendly command-line chat application built with **Java Socket Programming** over **TCP/IP**.

## About the Project

**Chat-Messenger-Java** demonstrates fundamental client-server networking concepts in Java using `ServerSocket` and `Socket`. A server listens on port `2100`, accepts a connection from a client, and allows both sides to exchange text messages interactively through the console.

## Features

- Two-way console messaging between a client and a server over TCP/IP
- Simple turn-based message exchange using `BufferedReader` and `PrintStream`
- Clean session termination when the client sends `end`
- Lightweight, zero-dependency core Java implementation

## Technologies Used

- **Java** (JDK 8 or higher)
- **Java Networking (`java.net`)** — `ServerSocket`, `Socket`
- **Java I/O (`java.io`)** — `BufferedReader`, `InputStreamReader`, `PrintStream`
- **TCP/IP**

## How the Application Works

1. [`ChatServer`](src/ChatServer.java) opens a `ServerSocket` on port `2100` and waits for an incoming client connection via `accept()`.
2. [`ChatClient`](src/ChatClient.java) connects to the server at `localhost` on port `2100`.
3. Once connected, the client reads a line of input from the console (`System.in`) and sends it to the server over the socket output stream.
4. The server displays the received message, prompts the server user to enter a reply, and sends the reply back to the client.
5. The exchange continues until the client user types `end`, which closes the client socket and ends the session on both sides.

## Project Folder Structure

```text
Chat-Messenger-Java/
│
├── src/
│   ├── ChatClient.java
│   └── ChatServer.java
│
├── screenshots/
│   ├── README.md
│   ├── server-output.png
│   ├── client-output.png
│   └── chat-demo.png
│
├── output/
│   └── sample-output.txt
│
├── README.md
├── .gitignore
└── LICENSE
```

## Prerequisites

- **Java Development Kit (JDK)** installed (JDK 8 or newer recommended)
- Verify your installation in a terminal:

```bash
java -version
javac -version
```

## How to Compile and Run

> **Note:** Start the server first so it is listening on port `2100` before the client attempts to connect.

### 1. Compile and Run the Server

1. Clone or open the repository and navigate to the project root:
   ```bash
   cd Chat-Messenger-Java
   ```
2. Compile both Java source files:
   ```bash
   javac src/ChatClient.java src/ChatServer.java
   ```
3. Start the server:
   ```bash
   java -cp src ChatServer
   ```
4. Wait until you see:
   ```text
   Server application is running...
   Server is waiting at port 2100
   ```

### 2. Run the Client

1. Open a **second terminal** in the `Chat-Messenger-Java` root directory.
2. Start the client:
   ```bash
   java -cp src ChatClient
   ```
3. Once connected, type a message in the client terminal and press **Enter**.
4. Switch to the server terminal to read the message and type a reply.
5. Type `end` in the client terminal when you want to close the chat session.

## Output Screenshots

The following screenshots demonstrate the application running in the Windows command-line terminal.

### 1. Server Output

Shows the server starting successfully and accepting client connections.

![Server Output](screenshots/server-output.png)

### 2. Client Output

Shows the client connecting to the server and exchanging messages.

![Client Output](screenshots/client-output.png)

### 3. Chat Demonstration

Shows the two-way communication between the server and client.

![Chat Demo](screenshots/chat-demo.png)

## Sample Output

A sample execution of the application is available here:

[View Sample Output](output/sample-output.txt)

## Future Improvements

- **Multi-Client Support:** Use multithreading (`Thread` / `ExecutorService`) so the server can handle multiple clients concurrently.
- **Asynchronous Messaging:** Separate read and write threads so either side can send messages without waiting for a reply first.
- **Timestamped Chat Logging:** Save chat history with timestamps to a log file.
- **Configurable Host & Port:** Accept the server IP/hostname and port number via command-line arguments.
- **Improved Error Handling:** Handle unexpected disconnects and port-in-use errors gracefully.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.