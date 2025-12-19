# CSocket - Multi-Client TCP Chat Server

A multi-threaded TCP chat server implementation in C that allows multiple clients to connect simultaneously and broadcast messages to each other. Built using POSIX sockets and pthreads for concurrent client handling.

## Features

- ✅ **Multi-client support** - Server handles up to 10 concurrent clients
- ✅ **Multi-threaded architecture** - Each client connection runs in a separate thread
- ✅ **Real-time messaging** - Messages are broadcasted to all connected clients instantly
- ✅ **Concurrent I/O** - Clients can send and receive messages simultaneously
- ✅ **Cross-platform** - Works on Linux, macOS, and Windows (via WSL)

## Project Structure

```
CSocket/
├── SocketUtil/          # Utility library for socket operations
│   ├── socketutil.h     # Header file with function declarations
│   ├── socketutil.c     # Implementation of socket utility functions
│   └── CMakeLists.txt   # CMake configuration for the library
│
├── SocketServer/        # Server application
│   ├── main.c          # Server implementation with multi-threading
│   └── CMakeLists.txt   # CMake configuration for the server
│
├── SocketClient/        # Client application
│   ├── main.c          # Client implementation with concurrent I/O
│   └── CMakeLists.txt   # CMake configuration for the client
│
├── .gitignore          # Git ignore file for build artifacts
└── README.md           # This file
```

## Prerequisites

### Required Tools

- **CMake** (version 3.23 or higher)
- **C Compiler** (GCC, Clang, or MSVC)
- **pthread library** (usually included with Unix-like systems)

### Platform-Specific Notes

- **Linux/macOS**: Works natively
- **Windows**: Requires WSL (Windows Subsystem for Linux) or MinGW with pthread support

### Installing Prerequisites

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install build-essential cmake
```

**macOS:**
```bash
brew install cmake
# Xcode Command Line Tools should provide gcc/clang
```

**Windows (WSL):**
```bash
wsl --install
# Then in WSL:
sudo apt update
sudo apt install build-essential cmake
```

## Building the Project

### Step 1: Build SocketUtil Library

```bash
cd SocketUtil
mkdir -p cmake-build-debug
cd cmake-build-debug
cmake ..
cmake --build .
cd ../..
```

### Step 2: Build SocketServer

```bash
cd SocketServer
mkdir -p cmake-build-debug
cd cmake-build-debug
cmake ..
cmake --build .
cd ../..
```

### Step 3: Build SocketClient

```bash
cd SocketClient
mkdir -p cmake-build-debug
cd cmake-build-debug
cmake ..
cmake --build .
cd ../..
```

### Quick Build Script (Linux/macOS/WSL)

```bash
#!/bin/bash
# Build all components
for dir in SocketUtil SocketServer SocketClient; do
    cd $dir
    mkdir -p cmake-build-debug
    cd cmake-build-debug
    cmake ..
    cmake --build .
    cd ../..
done
```

## Running the Application

### Step 1: Start the Server

Open Terminal 1:

```bash
cd SocketServer/cmake-build-debug
./SocketServer
```

**Expected output:**
```
socket was bound successfully
```

The server is now listening on **port 2000** for incoming connections.

### Step 2: Start a Client

Open Terminal 2:

```bash
cd SocketClient/cmake-build-debug
./SocketClient
```

**Expected output:**
```
connection was successful
please enter your name?
```

Enter your name (e.g., `Alice`) and press Enter.

**Expected output:**
```
type and we will send(type exit)...
```

### Step 3: Send Messages

Type a message and press Enter. The message will be:
1. Sent to the server
2. Printed on the server terminal
3. Broadcasted to all other connected clients

### Step 4: Connect Multiple Clients

Open additional terminals and run the client in each:

```bash
cd SocketClient/cmake-build-debug
./SocketClient
```

Enter different names for each client. Messages from one client will appear in all other clients' terminals.

### Step 5: Disconnect

Type `exit` in any client terminal to disconnect.

### Stopping the Server

Press `Ctrl+C` in the server terminal to stop the server.

## How It Works

### Architecture Overview

```
┌─────────────┐
│   Client 1  │──┐
└─────────────┘  │
                 ├──►┌──────────────┐
┌─────────────┐  │   │              │
│   Client 2  │──┼──►│    Server    │
└─────────────┘  │   │              │
                 │   └──────────────┘
┌─────────────┐  │
│   Client 3  │──┘
└─────────────┘
```

### Server-Side Threading

1. **Main Thread**: Continuously accepts new client connections
2. **Worker Threads**: One thread per client handles message reception
3. **Message Broadcasting**: When a client sends a message, the server broadcasts it to all other clients

**Thread Flow:**
```
Main Thread (accepting)
    │
    ├─→ Client 1 connects → Create Thread 1 → Handle Client 1 messages
    ├─→ Client 2 connects → Create Thread 2 → Handle Client 2 messages
    └─→ Client 3 connects → Create Thread 3 → Handle Client 3 messages
```

### Client-Side Threading

1. **Main Thread**: Handles user input and sends messages to server
2. **Background Thread**: Listens for incoming messages from server

**Thread Flow:**
```
Client Process
    │
    ├─→ Main Thread: Read console input → Send to server
    └─→ Background Thread: Receive from server → Print messages
```

### Message Flow

1. Client 1 types: `"Hello!"`
2. Client 1 sends: `"Alice:Hello!"` to Server
3. Server receives message and prints it
4. Server broadcasts `"Alice:Hello!"` to Client 2 and Client 3
5. Client 2 and Client 3 receive and display: `"Response was Alice:Hello!"`

## Code Components

### SocketUtil Library

**Functions:**
- `createTCPIpv4Socket()` - Creates a TCP IPv4 socket
- `createIPv4Address(char *ip, int port)` - Creates a socket address structure

### SocketServer

**Key Functions:**
- `startAcceptingIncomingConnections()` - Main loop accepting clients
- `acceptIncomingConnection()` - Accepts a new client connection
- `receiveAndPrintIncomingData()` - Receives messages from a client (runs in thread)
- `sendReceivedMessageToTheOtherClients()` - Broadcasts messages to all clients

**Data Structures:**
- `AcceptedSocket` - Stores client connection information
- `acceptedSockets[10]` - Array storing up to 10 connected clients

### SocketClient

**Key Functions:**
- `readConsoleEntriesAndSendToServer()` - Reads user input and sends messages
- `listenAndPrint()` - Receives messages from server (runs in thread)
- `startListeningAndPrintMessagesOnNewThread()` - Creates listening thread

## Usage Example

### Terminal 1 (Server):
```
socket was bound successfully
Alice:Hello everyone!
Bob:Hi Alice!
Charlie:Hey guys!
```

### Terminal 2 (Client - Alice):
```
connection was successful
please enter your name?
Alice
type and we will send(type exit)...
Hello everyone!
Response was Bob:Hi Alice!
Response was Charlie:Hey guys!
exit
```

### Terminal 3 (Client - Bob):
```
connection was successful
please enter your name?
Bob
type and we will send(type exit)...
Response was Alice:Hello everyone!
Hi Alice!
Response was Charlie:Hey guys!
exit
```

## Configuration

### Changing the Port

**Server** (`SocketServer/main.c` line 101):
```c
struct sockaddr_in *serverAddress = createIPv4Address("", 2000);
// Change 2000 to your desired port
```

**Client** (`SocketClient/main.c` line 16):
```c
struct sockaddr_in *address = createIPv4Address("127.0.0.1", 2000);
// Change 2000 to match server port
```

### Changing Maximum Clients

**Server** (`SocketServer/main.c` line 24):
```c
struct AcceptedSocket acceptedSockets[10];
// Change 10 to your desired maximum
```

## Troubleshooting

### Port Already in Use

**Error:** `bind: Address already in use`

**Solution:**
```bash
# Linux/macOS/WSL
sudo lsof -ti:2000 | xargs kill -9

# Or find the process
sudo netstat -tlnp | grep :2000
```

### Connection Refused

**Possible causes:**
1. Server is not running - Start the server first
2. Wrong port number - Check server and client use the same port
3. Firewall blocking - Check firewall settings

**Solution:** Ensure the server is running before starting clients.

### Compilation Errors

**Missing pthread library:**
```bash
# Linux
sudo apt install libpthread-stubs0-dev

# macOS (usually included)
# If missing, install Xcode Command Line Tools
```

**CMake not found:**
```bash
# Install CMake (see Prerequisites section)
```

### Windows-Specific Issues

This code uses Unix socket APIs (`sys/socket.h`, `pthread.h`) which don't work natively on Windows.

**Solutions:**
1. **Use WSL** (Recommended) - Provides native Linux environment
2. **Use MinGW with pthread** - Requires additional setup
3. **Port to Winsock** - Modify code to use Windows socket API

## Technical Details

- **Protocol**: TCP/IP
- **Socket Type**: Stream (SOCK_STREAM)
- **Address Family**: IPv4 (AF_INET)
- **Threading Model**: POSIX threads (pthread)
- **Concurrency**: One thread per client connection
- **Message Format**: `"name:message"`
- **Buffer Size**: 1024 bytes

## Limitations

- Maximum 10 concurrent clients (configurable)
- No authentication or encryption
- No persistent message history
- No private messaging (all messages are broadcast)
- No user list or presence indicators

## Future Enhancements

Potential improvements:
- [ ] Increase client limit
- [ ] Add private messaging
- [ ] Implement user authentication
- [ ] Add message history/logging
- [ ] Support for file transfers
- [ ] GUI client interface
- [ ] SSL/TLS encryption
- [ ] User presence indicators

## License

This project is provided as-is for educational purposes.

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## Author

CSocket Project - Multi-threaded TCP Chat Server

---

**Note**: This project demonstrates multi-threaded socket programming in C. It's designed for learning purposes and may need additional features for production use.

