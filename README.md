# UDP Client-Server Communication Using Python

## 📌 Project Description

This project demonstrates **UDP (User Datagram Protocol) communication** between a client and a server using Python's built-in `socket` module.

The UDP client sends messages to the server, and the server receives the messages and sends an acknowledgment response back to the client.

This project demonstrates basic network communication using connectionless sockets.

## 🚀 Features

- UDP-based client-server communication.
- Sending messages from client to server.
- Receiving messages from the server.
- Server displays the client's IP address and port number.
- Server sends an acknowledgment response.
- Client can terminate communication by entering `exit`.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Networking Protocol:** UDP
- **Module:** Python Socket

## 📂 Project Structure

```text
UDP-Client-Server/
│
├── UDP_client.py
├── UDP_server.py
└── README.md
```

## ⚙️ Requirements

- Python 3.x
- Any Python-supported IDE (VS Code, PyCharm, etc.)

No external Python libraries are required.

## ▶️ How to Run the Project

### Step 1: Clone the Repository

```bash
git clone <your-repository-link>
```

### Step 2: Open the Project Folder

```bash
cd UDP-Client-Server
```

### Step 3: Start the UDP Server

Open the first terminal and execute:

```bash
python UDP_server.py
```

Expected output:

```text
UDP Server is running...
Waiting for client messages...
```

### Step 4: Start the UDP Client

Open another terminal and execute:

```bash
python UDP_client.py
```

Expected output:

```text
UDP Client Started
Enter message (exit to quit):
```

### Step 5: Send Messages

Enter a message in the client terminal.

Example:

```text
