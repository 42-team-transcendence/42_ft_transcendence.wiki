## Subject requirements
- The user should be able to create channels (chat rooms) that can be either public, or private, or protected by a password.
- The user should be able to send direct messages to other users.
- The user should be able to block other users. This way, they will see no more messages from the account they blocked.
- The user who has created a new channel is automatically set as the channel owner until they leave it.
- The channel owner can set a password required to access the channel, change it, and also remove it.
- The channel owner is a channel administrator. They can set other users as
administrators.
- A user who is an administrator of a channel can kick, ban or mute (for a
limited time) other users, but not the channel owners.
- The user should be able to invite other users to play a Pong game through the chat
interface.
- The user should be able to access other players profiles through the chat interface

## Socket IO
Socket.IO is composed of two parts:
- A server that integrates with (or mounts on) the Node.JS HTTP Server [socket.io](https://github.com/socketio/socket.io)
- A client library that loads on the browser side [socket.io-client](https://github.com/socketio/socket.io-client)

During development, socket.io serves the client automatically for us

- tutoriels du site socket.io : https://socket.io/get-started/private-messaging-part-1/

## Nest JS et websockets libraries
- https://stackoverflow.com/questions/73339762/what-is-the-difference-between-nestjs-websockets-and-nestjs-platform-socket-io
- Handling CORS with socket.io : https://socket.io/docs/v4/handling-cors

## Implémentation du Chat dans le code
### Tutoriels
- Cette série de tuto a l'air vraiment bien : https://www.youtube.com/watch?v=EFvAusAWlJE&list=PL_cUvD4qzbkzS16TsnJDLbHuWBkKIbeVr&index=4
- Cette série aussi a l'air pas mal : https://www.youtube.com/playlist?list=PLBHzlq7ILbsaL1sZxJIxrc4ofSPAMSTzr
### websockets and React
- How to use socket.io with React : https://socket.io/how-to/use-with-react

## Modélisation en DB
Cette modélisation est claire et simple : https://stackoverflow.com/questions/46484989/database-schema-for-chat-private-and-group

## Handle data on connection
https://stackoverflow.com/questions/4743592/send-additional-data-on-socket-connection

## Sockets and check user authorizations
- https://stackoverflow.com/questions/4753957/socket-io-authentication
- https://stackoverflow.com/questions/58670553/nestjs-gateway-websocket-how-to-send-jwt-access-token-through-socket-emit
- https://www.youtube.com/watch?v=tUNaSRa5CFA&list=PLnrGn4P6C4P5J2rSSyiAyxZegws4SS8ey&index=10
- https://github.com/nestjs/nest/issues/882

## sessions, stockage, socket IO rooms
- https://socket.io/get-started/private-messaging-part-2/