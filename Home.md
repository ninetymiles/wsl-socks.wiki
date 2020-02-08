## Welcome to the WslProxy wiki!

Here is some document archives about the project

### Socks5 Protocol

WslLocal server provide standard socks5 proxy service.

In the following description, 'C' stand for client and 'S' stand for server.

#### Initialize

Client send init message for server, with client capabilities bit.

> C -> S : InitRequest

Server response with NO_AUTH or PASSWORD if need authentication.

> S -> C : InitResponse

#### Authenticate

Client send user name and password, only when server response with PASSWORD in 'Initialize' stage.

> C -> S : PasswordAuthRequest

Server send auth result SUCCESS or FAILURE back.

> S -> C : PasswordAuthResponse

#### Request

Client send target address and port to connect.

> C -> S : CommandRequest

Server will try to connect the target, response with SUCCESS if connection established, response FAILED if not connected or 'Authenticate' stage failed.

> S -> C : CommandResponse

After response SUCCESS, the following traffic will all forward between client and the target server directly untill the connection closed.

#### Flowchart

![Socks](images/flowchart_socks.png)

### Wsl WebSocket Protocol

WslLocal communicate WslRemote with WebSocket protocol.

All the control message encoded in WebSocketTextFrame in JSON format, and all the proxy traffic encoded in WebSocketBinaryFrame.

#### Handshake

Server will send hello message when client connected.

> S -> C : {'type':'hello'}

If authentication enabled, server will send with auth algorithm and nonce, default hs256 (HmacSHA256)

> S -> C : {'type':'hello', 'action':'hs256', 'token':'NONCE'}

#### Proxy

When handshake completed, client can start request for proxy connection.

> C -> S : {'type':'request', 'action':'connect', 'address':'www.google.com', 'port':'443'}

If authentication enabled, client send request message should also include auth token.

> C -> S : {'type':'request', 'action':'connect', 'address':'www.google.com', 'port':'443', 'token':'TOKEN'}

TOKEN = HMAC.init(SECRET).update(NONCE).update(address).update(port)

If token valid and proxy connection success, server will send success response.

> S -> C : {'type':'response', 'action':'success'}

After success response, all the BinaryWebSocketFrame traffics will tunnel between client and proxy host, till the connection closed.

If proxy connection failed, server will send failure response, and force shutdown the socket after 3 seconds timeout,
client should close the socket immediately when receive the message.

> S -> C : {'type':'response', 'action':'failure'}

If token auth failed, server will send reject response, and force shutdown the socket after 3 seconds.

> S -> C : {'type':'response', 'action':'reject'}

#### Flowchart

![Websocket](images/flowchart_websocket.png)

### Appendex

- SOCKS Protocol Version 5 https://www.ietf.org/rfc/rfc1928.txt
- The WebSocket Protocol https://www.ietf.org/rfc/rfc6455.txt
