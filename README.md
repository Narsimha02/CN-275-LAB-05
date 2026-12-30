
## Chat SERVER Code
import socket
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(('127.0.0.1', 12346))
server.listen(1)
print("Chat Server is waiting...")
conn, addr = server.accept()
print("Client connected:", addr)
while True:
msg = conn.recv(1024).decode()
if not msg:
break
print("Client:", msg)
if msg.lower() == "exit":
break
reply = input("Server: ")
conn.sendall(reply.encode())
if reply.lower() == "exit":
break
conn.close()
server.close()
print("Chat Server closed.")

##Echo CLIENT Code
import socket
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
host = '127.0.0.1'
port = 12345
client.connect((host, port))
print("Connected to Echo Server")
while True:
message = input("Enter message: ")
client.sendall(message.encode())
data = client.recv(1024)
print("Echo from Server:", data.decode())
if message.lower() == "exit":
break
client.close()
print("Client disconnected.")

## Chat SERVER Code
import socket
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(('127.0.0.1', 12346))
server.listen(1)
print("Chat Server is waiting...")
conn, addr = server.accept()
print("Client connected:", addr)
while True:
msg = conn.recv(1024).decode()
if not msg:
break
print("Client:", msg)
if msg.lower() == "exit":
break
reply = input("Server: ")
conn.sendall(reply.encode())
if reply.lower() == "exit":
break
conn.close()
server.close()
print("Chat Server closed.")
##Chat Client Code
import socket
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect(('127.0.0.1', 12346))
print("Connected to Chat Server")
while True:
msg = input("Client: ")
client.sendall(msg.encode())
if msg.lower() == "exit":
break
reply = client.recv(1024).decode()
if not reply:
break
print("Server:", reply)
if reply.lower() == "exit":
break
client.close()
print("Disconnected from Server.")
