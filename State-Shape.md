# Slices of State

* state: {
>* session: {}
>* servers: {}
>* channels: {}
>* dmRooms: {}
* }

# Example State for viewing a server 

* state: {
>* servers: { servers: {}, currentServer: { members: {} } }
>* channels: { channels: {}, currentChannel: {messages: {}, pins: {} } }
* }

# Example State for viewing a dmRoom

* state: {
>* dmRooms : { dmRooms: {}, currentDmRoom: { members: {}, messages: {} } }
* }