Welcome to the miniddb wiki! This is a place for me to journal my thought process:

29/06/2017:
The prototype tcp server is done.
Q: Why do we declare ```sockaddr_in``` and then cast to ```sockaddr``` all over the place?
A: ```bind``` and ```accept``` can operate on all kinds of sockets where ```sockaddr_in``` is just the internet kind. [stackoverflow](https://stackoverflow.com/questions/21099041/why-do-we-cast-sockaddr-in-to-sockaddr-when-calling-bind)
***
- simplest design. for all nodes:
1. start tcp server
2. for all peers initiate connection
3. wait for change in variable
4. write changes to all peers

