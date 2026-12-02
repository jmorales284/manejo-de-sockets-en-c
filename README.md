# Chat multiusuario con sockets TCP en C

Servidor de chat en **C con sockets TCP de bajo nivel**, con un servidor Linux y clientes Windows (Winsock2). El servidor atiende hasta 100 clientes a la vez en un **solo hilo**, usando multiplexación de E/S con `poll()`.

## Características

- **Servidor Linux** ([`server.c`](server.c)): `socket` / `bind` / `listen` / `accept` sobre IPv4, en el puerto 8080.
- **E/S multiplexada con `poll()`**, sin un hilo por cliente.
- Registro de usuario con validación de nombres duplicados.
- **Sesiones privadas** entre usuarios y mensajes de difusión.
- **Cliente Windows** ([`client.c`](client.c)) con Winsock2: un hilo recibe mensajes mientras el principal envía, y la consola usa colores ANSI.

### Comandos del chat

| Comando | Acción |
|---|---|
| `/who` | Lista los usuarios conectados |
| `/open <user>` / `/close <user>` | Abre o cierra una sesión privada |
| `/sessions` | Muestra las sesiones abiertas |
| `/to <user> <msg>` | Mensaje directo |
| `/broadcast <msg>` | Mensaje a todos |
| `/exit` | Desconectarse |

## Cómo ejecutar

```bash
# Servidor (Linux)
gcc -Wall -O2 -o server server.c
./server                      # escucha en 0.0.0.0:8080
```

```powershell
# Cliente (Windows, MinGW)
gcc client.c -o client.exe -lws2_32
client.exe <ip_servidor> [puerto]     # p. ej. client.exe 192.168.1.20 8080
```

Para probarlo en una red local, permite el puerto 8080/TCP en el firewall del servidor (`sudo ufw allow 8080/tcp`).

## Conceptos aplicados

Modelo cliente-servidor · TCP · API de sockets BSD y Winsock · `poll()` · manejo de desconexiones · protocolo de comandos de texto
