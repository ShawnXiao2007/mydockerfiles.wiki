### How to set static ip addresses for ubuntu guests VM.
- The benefit of static ip is: suppose you want to connect to the vm, static ip makes it easy. You don't need to change the ip address everytime.
- Steps:
  - Open the network management GUI tool. 
  - Edit the connection you want to edit.
  - Go to IPv4 settings
  - Set the IP address, net mask, network gateway. Refer to the ipconfig output of the host machine. Look at the net mask and gateway.
  - Set the DNS server, use either 8.8.8.8 or 8.8.4.4.

### How to output pdf file to browser from Python?
- [[python return pdf to browser](http://stackoverflow.com/questions/19719118/python-return-a-pdf-to-the-browser)]

### How to call fastCGI process from Python
- [Python fcgi client](http://stackoverflow.com/questions/6801673/python-fastcgi-client)

### Install jupyter notebook
- Install anaconda
- Go to cmd, type `jupyter notebook`

### vim disable auto-indent when pasteing
- `:set paste`

### tmux page up
- Press `ctl+b` then `[`. Then page up/down will work normally.

### git
- checkout a commit, the HEAD is detached. Made local changes, how to create a branch with the changes? `git checkout -b new_branch_name`. The changes will be kept and new branch is created.

### hello world fcgi with C++
- [Hello world fcgi with Cpp](http://chriswu.me/blog/writing-hello-world-in-fcgi-with-c-plus-plus/)
- [fcgi specs](http://www.mit.edu/~yandros/doc/specs/fcgi-spec.html)

### clear known hosts in chrome secure shell
- Open debugger with `Ctl+shift+i/j` and type `term_.command.removeAllKnownHosts()`

### useful links
- [Makefile cheatsheet](http://ricostacruz.com/cheatsheets/makefile.html)
- [Vim cheatsheet](https://vim.rtorr.com/)
- [Vim ctags cheatsheet](https://www.cheatography.com/firemind/cheat-sheets/vim-rails-dev/)
- [Cloud IaaS 2016](https://www.spec.org/order.html)

### PoL-DFA tips
- `sudo make reco`
- `export CXXFLAGS=-std=c++0x` and then make the PoL-DFA
- 