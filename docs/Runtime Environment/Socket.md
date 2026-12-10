Must be included via `require`.

---
### `socket.connect`
Creates a new connection to the given endpoint. This function is not available in WASM builds of Pluto.
#### Parameters
1. The host to connect to. Either an IPv4 or IPv6 address, or a domain name resolving to one.
2. The port to contact the host on.
3. The transport to use, "tcp" or "udp". Defaults to "tcp".
#### Returns
A [socket](#socket-class) instance on success. Nil on failure.
#### Multitasking
If called inside of a coroutine, this function yields. Otherwise, it blocks.

---
### `socket.listen`
Creates a new listener for the given port. This function is not available in WASM builds of Pluto.
#### Parameters
1. An int with the port to listen on, `0` for a random free port, or a string such as `1.2.3.4:567` for systems with multiple public-facing addresses.
#### Returns
On success:
1. A [listener](#listener-class) instance.
2. The port that was bound.

On failure:
1. Nil.

---
### `socket.bind`
A convenience function that wraps [socket.listen](#socketlisten), automatically accepting new clients and spinning up a coroutine for them. This function is not available in WASM builds of Pluto.
#### Parameters
1. A [scheduler](Scheduler) instance.
2. An int with the port to listen on, `0` for a random free port, or a string such as `1.2.3.4:567` for systems with multiple public-facing addresses.
3. The callback function that will be called in a new coroutine for each client socket.
#### Returns
1. The coroutine that was created and added to the scheduler.
2. The port that was bound.
#### Errors
Raises an error to the caller if the port could not be bound.

```pluto norun
local { scheduler, socket } = require "*"

local sched = new scheduler()
socket.bind(sched, 80, |s| -> do
    local content = "Hello, world!"
    s:send("HTTP/1.1 200 OK\r\nConnection: Close\r\nContent-Length: "..#content.."\r\n\r\n"..content)
end)
sched:run()
```

---
### `socket.udpserver`
Creates a pseudo-socket to listen for UDP datagrams on the given port. This function is not available in WASM builds of Pluto.
#### Parameters
1. Either an int with the port to listen on or a string such as `1.2.3.4:567` for systems with multiple public-facing addresses.
#### Returns
A pseudo-socket which can `recv` UDP datagrams and then `send` a response.
```pluto norun
local socket = require "pluto:socket"

local serv = socket.udpserver(30726)
while data := serv:recv() do
    if data == "ping" then
        serv:send("pong")
    end
end
```

---
### `socket.interfaces`
Lists available network adapters. Only available on Windows, Linux, and MacOS.
#### Returns
A sequential table of tables with the following fields:
- `name` — display name of the adapter
- `ip_addr` — LAN IPv4 address as a string
- `netmask` — LAN IPv4 netmask as a string
- `mac_addr` — MAC address as a string using `-` to separate digits
```pluto norun
print(dumpvar(require"socket".interfaces()))
```

---
### `socket.ipint`
Converts an IP address string to integers.
#### Parameters
1. The IP address string.
#### Returns
1. The least significant IPv6 dword.
2. The 2nd least significant IPv6 dword.
3. The 3rd least significant IPv6 dword.
4. The most significant IPv6 dword.
```pluto
local socket = require "pluto:socket"
print("%x":format(socket.ipint("1.2.3.4"))) --> 1020304
print("%x,%x,%x,%x":format(socket.ipint("::cafe:babe:dead:beef"))) --> deadbeef,cafebabe,0,0
```
### `socket.ipstring`
Converts IP address integers to a string.
#### Parameters
1. The least significant IPv6 dword.
2. The 2nd least significant IPv6 dword. Defaults to 0xFFFF.
3. The 3rd least significant IPv6 dword. Defaults to 0.
4. The most significant IPv6 dword. Defaults to 0.
#### Returns
The IP address string.
```pluto
local socket = require "pluto:socket"
print(socket.ipstring(0x01_02_03_04)) --> 1.2.3.4
print(socket.ipstring(0xdeadbeef, 0xcafebabe)) --> ::cafe:babe:dead:beef
```

---
## Socket Class
Socket instances are obtained by calling [socket.connect](#socketconnect) (client), or from a [listener](#listener-class) (server).
### `socket.send`
Sends data on a socket.
#### Parameters
1. The socket instance.
2. The data to send.

### `socket.recv`
Receive data from a socket.
#### Parameters
1. The socket instance.
2. An optional timeout in milliseconds.
#### Returns
- If the socket is open: The oldest chunk of data received as a string.
- If the socket is closed: Nil.
#### Multitasking
If a message is buffered, the function can return immediately. If not, it will yield if inside a coroutine, and block otherwise.
:::warning
If this function is used on a UDP socket without a timeout, it is very easily possible that the call will block or yield forever.
:::
```pluto norun
local socket = require "pluto:socket"

local s = socket.connect("google.com", 80)
s:send("GET / HTTP/1.1\r\nHost: google.com\r\n\r\n")
print(s:recv())
```

### `socket.peek`
Look at received data without consuming it.
#### Parameters
1. The socket instances.
#### Returns
Either the string that would be returned next by [socket.recv](#socketrecv) or nothing if there is no message in the receive buffer.

### `socket.unrecv`
Pushes a chunk of data to the front of the receive buffer, making it oldest for the purposes of [socket.recv](#socketrecv).
#### Parameters
1. The socket instance.
2. The data to push.
```pluto norun
local socket = require "pluto:socket"

local sock = socket.connect("google.com", 80)
sock:unrecv("World")
sock:unrecv("Hello")
print(sock:recv()) --> Hello
print(sock:recv()) --> World
```

### `socket.starttls`
Attempts to add the TLS crypto layer to the socket, making the transport layer a sole carrier for TLS traffic.
#### Parameters (Client)
1. The socket instance.
2. The host name of the intended remote. This may be the same as what was passed to [socket.connect](#socketconnect). This name must be on the certificate that the remote will send.
3. An optional table of options.
#### Parameters (Server)
1. The socket instance.
2. An array of tables describing available certificates. Each certificate needs a `chain` and `private_key` field, which should be a string containing valid PEM. The `private_key` must be RSA.
3. An optional table of options.
#### Options
- `alpn` — An array of protocol names to negotiate via ALPN. On success, the selected protocol is returned as a second value.
- `early_data` — Data to send immediately after the TLS handshake begins. Client only.
- `require_ecdhe` — Only offer ciphersuites with ECDHE forward-secrecy. Client only.
#### Returns
`true` on success and, if ALPN is used, the selected protocol. On failure, returns `false` and the socket is closed. If the socket is already using TLS, returns `nil`.
#### Multitasking
If called inside of a coroutine, this function yields. Otherwise, it blocks.
```pluto norun title="Client Example (Early Data)"
local socket = require "pluto:socket"

local s = socket.connect("pluto-lang.org", 443)
assert(s:starttls("pluto-lang.org", {
    early_data = "GET / HTTP/1.1\r\nHost: pluto-lang.org\r\nConnection: close\r\n\r\n"
}))
while data := s:recv() do
    print(data)
end
```
```pluto norun title="Client Example (ALPN)"
local socket = require "pluto:socket"
local s = socket.connect("pluto-lang.org", 443)
print(select(2, s:starttls("pluto-lang.org", {
    alpn = { "h2", "http/1.1" }
})))
```
```pluto norun title="Server Example"
local { http, scheduler, socket } = require "*"

local certs = {
    {
        chain = http.request("https://tls.cat/certs/faketls-latest/cert.pem"),
        private_key = http.request("https://tls.cat/certs/faketls-latest/key.pem"),
    }
}

local sched = new scheduler()
socket.bind(sched, 443, |s| -> do
    if s:starttls(certs) then
        local content = "Hello, world!"
        s:send("HTTP/1.1 200 OK\r\nConnection: Close\r\nContent-Length: "..#content.."\r\n\r\n"..content)
    end
end)
print("https://127-0-0-1.faketls.com/")
sched:run()
```

### `socket.close`
Closes a socket.
#### Parameters
1. The socket instance.

### `socket.getpeer`
Get information about the other end of a connection.
#### Parameters
1. The socket instance.
#### Returns
1. The IP address as a string.
2. The port.
```pluto norun
local sock = require"socket".connect("1.1.1.1", 443)
local ip, port = sock:getpeer()
print(ip) --> 1.1.1.1
print(port) --> 443
```

### `socket.setpeer`
Sets the endpoint of a UDP socket.
#### Parameters
1. The socket instance.
2. The IP address.
3. The port.

### `socket.getside`
Get which side of the connection a socket is.
#### Parameters
1. The socket instance.
#### Returns
Either `"client"` or `"server"`.
```pluto norun
local sock = require"socket".connect("1.1.1.1", 443)
print(sock:getside()) --> client
```

### `socket.istls`
Check if a connection is encrypted.
#### Parameters
1. The socket instance.
```pluto norun
local sock = require"socket".connect("1.1.1.1", 443)
print(sock:istls()) --> false
assert(sock:starttls("1.1.1.1"))
print(sock:istls()) --> true
```

### `socket.isudp`
Check if a connection is using UDP transport.
#### Parameters
1. The socket instance.
```pluto norun
local sock = require"socket".connect("1.1.1.1", 443, "tcp")
print(sock:isudp()) --> false
sock = require"socket".connect("1.1.1.1", 53, "udp")
print(sock:isudp()) --> true
```

### `socket.isopen`
Check if a connection is still open.
#### Parameters
1. The socket instance.
```pluto norun
local sock = require"socket".connect("1.1.1.1", 443)
print(sock:isopen()) --> true
sock:close()
print(sock:isopen()) --> false
```

---
## Listener Class
Listener instances are obtained by calling [socket.listen](#socketlisten).
### `accept`
Accepts an incoming client connection, waiting until there is one.
#### Returns
A new [socket](#socket-class) instance. The socket can be used as per usual, with the exception of the starttls function being unavailable.
#### Multitasking
- If there is an incoming client connection, this function returns immediately.
- If there is not, it waits for one. Waiting means yielding if called inside a coroutine, and blocking otherwise.
### `hasconnection`
Checks if there is an incoming client connection. If this function returns true, the next call to [accept](#accept) is guaranteed not to block or yield.
```pluto norun
local socket = require "pluto:socket"

local l = socket.listen(80) or error("Failed to bind TCP/80")
while not l:hasconnection() do -- Visit http://localhost to break this loop
    os.sleep(1)
end
print(l:accept():recv())
```
