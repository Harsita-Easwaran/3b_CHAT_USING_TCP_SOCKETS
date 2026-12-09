# 3b.CREATION FOR CHAT USING TCP SOCKETS
## AIM
To write a python program for creating Chat using TCP Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server
4. Send and receive the message using the send function in socket.
## PROGRAM
### Server:
```
import socket

s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(('localhost', 8080))
s.listen(5)

print("Waiting for connection...")
c, addr = s.accept()

while True:
    ClientMessage = c.recv(1024).decode()

    if not ClientMessage or ClientMessage.lower() == "exit":
        break

    print("Client:", ClientMessage)

    msg = input("Server: ")
    c.send(msg.encode())

    if msg.lower() == "exit":
        break

c.close()
s.close()
```
### Client:
```

import socket

s = socket.socket()
s.connect(('127.0.0.1', 8080))

while True:
    msg = input("Client: ")
    s.send(msg.encode())

    if msg.lower() == "exit":
        break

    reply = s.recv(1024).decode()
    print("Server:", reply)

    if reply.lower() == "exit":
        break

s.close()
```
## OUPUT
<img width="2880" height="1720" alt="image" src="https://github.com/user-attachments/assets/868d828e-31a4-4190-89a2-a28cd980eba8" />

## RESULT
Thus, the python program for creating Chat using TCP Sockets Links was successfully 
created and executed.
