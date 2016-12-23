During instillation of SmartHouse-broker you may expect errors, like these:

    ../deps/libssh-0.6.3/src/gssapi.c:30:27: fatal error: gssapi/gssapi.h: No such file or directory
    #include <gssapi/gssapi.h>

    ../binding.cc:28:17: fatal error: zmq.h: No such file or directory
    #include <zmq.h>

This will occur while thirty-party libraries are building. **It's totally okay to ignore them** - broker mock will work as expected.

But if you want to fix them anyway, please install _libzmq3-dev_ and _libkrb5-dev_ libraries.

**For Ubuntu 16.04**, it could be done by the following commands ([ref 1](https://github.com/rvagg/node-libssh/issues/48), [ref 2](https://github.com/0rpc/zerorpc-node/issues/35)):

    sudo add-apt-repository ppa:chris-lea/zeromq
    sudo add-apt-repository ppa:chris-lea/libpgm
    sudo apt-get update
    sudo apt-get install libzmq3-dev libkrb5-dev

Then, please, perform `npm install` again.