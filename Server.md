# Server
We start a TCPlistener, that's listening for the localhost, on port number 5555. As long as the server is running it's going to listen for clients. When a client is connected, we handled the client in it's own thread.
We create a user instance with the client, using the addUser function. This function is going to read the stream for a name. It's going to use the name, a predefined user ID, and the TCP client to create a user object, and add it to a user list, and then send the user ID back. As long as the user is connected, we are listening for enum commands, depending on which enum the client sends.

In the createRoom case, we run the createRoom function. createRoom is going to create a new room class, and put it in a room list. This is followen by looping through every client stream, and send the room name.

In the joinRoom case, is going to loop through every user, until the user ID corresponds with the user sending the command. Then it is going to loop through all of the rooms, until finds the corresponding room ID, which the user wants to join. the room and the user is then parsed to the joinRoom function. This function is going to add the user to the corresponding rooms list of users.

In the handleMessage case, it's going to loop through every room in the room list, and call the broadcast message function. That function is going to loop through every user in the room, and is gonna randomly send out a string from the Blast it list of strings. The blasted list is going to be filled by the filledBlasted function, that adds one string at the time, at the same time, in which the GUI is created.
