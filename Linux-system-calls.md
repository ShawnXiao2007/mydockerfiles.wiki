### [fork](https://en.wikipedia.org/wiki/Fork_(system_call))
- `fork` returns the child pid in parent process, 0 in child process.

### [execve](http://stackoverflow.com/questions/3179636/execve-and-sharing-file-descriptors)
- The fd(s) created in the current process are inherited in the child process

### [socket, bind, connect, accept, listen](http://www.cs.dartmouth.edu/~campbell/cs50/socketprogramming.html)
- int accept(listen_fd, out client_addr, ...)
  - Accept a client request, create a new fd. 
  - The listening fd keeps listening.

### [dup2](http://man7.org/linux/man-pages/man2/dup.2.html)
- `int dup2(int oldfd, int newfd);` returns `newfd`

### [pipe](http://man7.org/linux/man-pages/man2/pipe.2.html)
- `int pipe(int pipefd[2]);`