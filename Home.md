Welcome to the miniddb wiki! This is a place for me to journal my thought process:

### 30/06/2017
Using libev greatly simplifies the implementation as opposed to prettifying poll myself. This will remain a challenge for me in the future. It might end up looking like libev.
***
I don't like the way I'm currently passing the poll class into the listen socket class, I think it violates encapsulation. Designing isn't straightforward.

### 29/06/2017
I'm going to enhance the server with poll over select (because select is an antique) and epoll (because there's more code overhead with epoll, and I'm lazy). [blog](https://www.ulduzsoft.com/2014/01/select-poll-epoll-practical-difference-for-system-architects/)

The prototype tcp server is done.
Q: Why do we declare ```sockaddr_in``` and then cast to ```sockaddr``` all over the place?
A: ```bind``` and ```accept``` can operate on all kinds of sockets where ```sockaddr_in``` is just the internet kind. [stackoverflow](https://stackoverflow.com/questions/21099041/why-do-we-cast-sockaddr-in-to-sockaddr-when-calling-bind)
***
- simplest design. for all nodes:
1. start tcp server
2. for all peers initiate connection
3. wait for change in variable
4. write changes to all peers

