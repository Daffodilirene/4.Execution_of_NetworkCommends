# 4.Execution_of_NetworkCommands
## AIM :Use of Network commands in Real Time environment
## Software : Command Prompt And Network Protocol Analyzer
## Procedure: To do this EXPERIMENT- follows these steps:
<BR>
In this EXPERIMENT- students have to understand basic networking commands e.g cpdump, netstat, ifconfig, nslookup ,traceroute and also Capture ping and traceroute PDUs using a network protocol analyzer 
<BR>
All commands related to Network configuration which includes how to switch to privilege mode
<BR>
and normal mode and how to configure router interface and how to save this configuration to
<BR>
flash memory or permanent memory.
<BR>
This commands includes
<BR>
• Configuring the Router commands
<BR>
• General Commands to configure network
<BR>
• Privileged Mode commands of a router 
<BR>
• Router Processes & Statistics
<BR>
• IP Commands
<BR>
• Other IP Commands e.g. show ip route etc.
<BR>
## PROGRAM

## File Server:

import socket

s = socket.socket()
s.bind(('localhost', 9000))
s.listen(5)

print("Server is waiting for connection...")

c, addr = s.accept()
print("Connected to:", addr)

filename = c.recv(1024).decode()

with open("received_" + filename, "wb") as f:
    while True:
        data = c.recv(1024)
        if not data:
            break
        f.write(data)

print("File received successfully!")

c.close()
s.close()


## File client:
import socket

s = socket.socket()
s.connect(('localhost', 9000))

filename = input("Enter file name: ")

s.send(filename.encode())

with open(filename, "rb") as f:
    while True:
        data = f.read(1024)
        if not data:
            break
        s.sendall(data)

s.shutdown(socket.SHUT_WR)

print("File sent successfully!")

s.close()

## Ping server:

import socket
import subprocess
import platform

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(5)

print("Server is waiting for connection...")

c, addr = s.accept()
print("Connected to:", addr)

while True:
    hostname = c.recv(1024).decode()

    if not hostname or hostname.lower() == "exit":
        break

    try:
        if platform.system() == "Windows":
            result = subprocess.run(
                ["ping", "-n", "1", hostname],
                capture_output=True,
                text=True,
                timeout=5
            )
        else:
            result = subprocess.run(
                ["ping", "-c", "1", hostname],
                capture_output=True,
                text=True,
                timeout=5
            )

        c.sendall(result.stdout.encode())

    except Exception:
        c.sendall("Host Not Found".encode())

c.close()
s.close()

## Ping client:
import socket

s = socket.socket()
s.connect(('localhost', 8000))

while True:
    hostname = input("Enter hostname: ")

    s.sendall(hostname.encode())

    if hostname.lower() == "exit":
        break

    result = s.recv(4096).decode()
    print("Ping Result:")
    print(result)

s.close()

## Output :
<img width="1920" height="1020" alt="Screenshot 2026-11-27 085617" src="https://github.com/user-attachments/assets/f1c14707-0d5e-4854-acf4-5a05c4dd12c1" />


## Result
Thus Execution of Network commands Performed 
