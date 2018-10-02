Welcome to the CompNet wiki!

# Assignment #1 Socket Programming - Client

## bzero((char *) &sin, sizeof(sin));
* set all values in buffer to 0
* first argument : pointer to buffer / second : buffer size

## sin.sin_port=htons(SERVER_PORT);
* converts a port number in host byte order to a port number in network byte order using htons()
