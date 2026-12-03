# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## NAME: VISHAL R
## REG NO: 212225230307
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
```
import socket

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

host = "example.com"
port = 80

s.connect((host, port))

request = "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n"

s.send(request.encode())

response = s.recv(4096).decode(errors="replace")

print("HTTP Response:")
print(response)

s.close()
```
## OUTPUT

<img width="1882" height="1001" alt="Screenshot 2026-12-03 142345" src="https://github.com/user-attachments/assets/7a5ea0e8-9a35-4a10-a8a9-fc959a344d73" />

## Result
Thus the socket for HTTP for web page upload and download created and Executed
