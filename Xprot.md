# 1	Protocol messaging

xprot protocol is a stateless request / response protocol which operates between client and server. Protocol works on top of TCP protocol. Protocol will use port 8988. Xprot client connects to the server and server accept client connection. when server has received the request message and send response the connection will be terminated by closing the connection connection won’t close until server receives message. 
Data sending will be guaranteed by comparing amount of send data to the original data amount. Client will also send to the server length of the data that will be send from the client. Data receiving will be guaranteed by comparing received data to the pre-told data length. Receiving data from the server will also act as receiving data from the client.
# 2	Client side
A client sends an xprot request to a server in the form of a request message. Message includes the Request and “\n” mark.
# 3	Requests
Requests to the server starts with command for example ‘’LIST’’ after command there will be protocol name and at the end there will be ‘’\n’’ mark. Whole syntax will be “LIST xprot\n”. Server will know it received full request when it will receive “\n” mark at the end of the request.
## 3.1	List request 
List request lists all the filenames which are available on the server. List request are called from client side with command ‘’LIST xprot\n” and server will respond to the command to “xprot 200 FILE” and list of files if there are some files on the server. If server doesn’t have any files to send server will send “xprot 404 Error\n” message to the client.
## 3.2	Download request 
”DOWNLOAD file.txt protx\n” requests file.txt from the server. After request DOWNLOAD there will be file name what was requested and at the end there will be protocol name and “\n”.

# 4	Server side 
Server will response to the client requests with response code and with response for example “xprot 200 FILE\n” and after that server will send data what was asked.
Client will know it received full response when it will receive “\n” mark at the end of the response.
## 4.1	Error 
If there will be exception error response will be send to the client.
xprot 404 ERROR- means that server doesn’t have any files to send 
xprot 405 ERROR- means that the file path was not found
xprot 304 ERROR – means that the syntax of message is wrong
xprot 104 ERROR - means that the connection to the server could not be established.
xprot 001 ERROR- means that the server didn’t receive full message lenght
If server won’t accept client connection request 104 Error will be told to client.
## 4.2	File
FILE response returns the data to the client from the server. After file response server will send the data what was requested with DOWNLOAD or LIST request. Full syntax will be “xprot 200 FILE \n <list of files>”. At the end of file name there will be \n mark. If there 
