# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## NAME: M AADHAVAN NAGARAJAN
## REGISTER NUMBER: 212225040001
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program 
Server:
```
import socket
s = socket.socket()

s.bind(("localhost",3024))
s.listen(5)

print("Server running...")

while True:
    c,addr = s.accept()
    
    request = c.recv(1024).decode()
    print("Request received")

    if "GET" in request:
        f = open("index.html","r")
        data = f.read()
        f.close()

        response = "HTTP/1.1 200 OK\n\n" + data
        c.send(response.encode())

    elif "POST" in request:
        data = request.split("\n\n")[1]

        f = open("upload.txt","w")
        f.write(data)
        f.close()

        c.send("HTTP/1.1 200 OK\n\nFile Uploaded".encode())

    c.close()
```

client
```
import socket

s = socket.socket()
s.connect(("localhost",3024))

ch = input("1.Download 2.Upload : ")

if ch == "1":
    req = "GET / HTTP/1.1\nHost: localhost\n\n"
    s.send(req.encode())

    data = s.recv(4096)
    print(data.decode())

else:
    msg = input("Enter data to upload: ")

    req = "POST / HTTP/1.1\nHost: localhost\n\n" + msg
    s.send(req.encode())

    data = s.recv(1024)
    print(data.decode())

s.close()
```

index.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Socket Server</title>
</head>
<body>
    <h1>Welcome to Socket Programming</h1>
    <p>This is a sample HTML file downloaded from the server.</p>
</body>
</html>
```
## OUTPUT
Displaying Content:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c716ce37-b612-47ef-83c7-f1b9bec1bec8" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/261c81e4-dfa3-4d7e-8fbe-988d5f8edc3c" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f304d290-90cb-4e5c-ab28-081c5edbd09d" />

Uploading Content:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/13964745-1be2-43b5-b779-40fbd325db74" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/670c701e-0d43-4d40-85b9-67136903b5b7" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/46b42601-47ae-4bc3-8bae-c5d669316c2a" />


## Result
Thus the socket for HTTP for web page upload and download created and Executed
