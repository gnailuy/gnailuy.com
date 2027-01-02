---
title: UNIX network I/O
date: 2027-01-02 22:08:00 +0800
url: /linux/2027/01/02/unix-network-io/
categories:
- linux
mermaid: true
---

This note is about how an application handles network I/O in UNIX.
The main goal is to reduce the time the application spends waiting for I/O.

<!--more-->

## Five I/O models

Take receiving a datagram as an example.
We can divide the operation into two phases:

1. Wait for the datagram to arrive and become available in the kernel's socket receive queue.
2. Copy the data from the kernel buffer to the application buffer.

The following diagrams show these two phases in blue and green, respectively.
Time goes from top to bottom.

### Blocking I/O

Sockets are blocking by default.
If no datagram is available when we call [recvfrom()](https://man7.org/linux/man-pages/man2/recv.2.html), the calling thread sleeps and the CPU can run other threads.
When a datagram arrives, the kernel copies it to the application buffer before `recvfrom()` returns.

```mermaid
sequenceDiagram
    accTitle: Blocking receive
    participant A as Application
    participant K as Kernel
    rect rgb(223, 237, 255)
        A->>K: recvfrom()
        Note over K: No datagram yet
        Note over A: Wait in recvfrom()
        Note over K: Datagram ready
    end
    rect rgb(216, 245, 234)
        Note over K: Copy to user buffer
        K-->>A: Return byte count
    end
    Note over A: Process datagram
```

### Non-blocking I/O (polling)

On a non-blocking socket, if no datagram is available, `recvfrom()` returns `-1` immediately and sets `errno` to `EAGAIN` or `EWOULDBLOCK`.
We can do other work and try again later.

```mermaid
sequenceDiagram
    accTitle: Polling a non-blocking socket
    participant A as Application
    participant K as Kernel
    rect rgb(223, 237, 255)
        Note over K: No datagram yet
        loop While no data is available
            A->>K: recvfrom()
            K-->>A: -1, errno = EAGAIN
        end
        Note over K: Datagram ready
    end
    rect rgb(216, 245, 234)
        A->>K: recvfrom() again
        Note over K: Copy to user buffer
        K-->>A: Return byte count
    end
    Note over A: Process datagram
```

Note that if we keep calling `recvfrom()` in a tight loop, we may use a lot of CPU time without receiving any data.
Non-blocking here means that the call does not wait for data to arrive.
A successful call still returns after the data is copied.

### I/O multiplexing

We can use `select()`, `poll()`, or `epoll_wait()` to wait for multiple sockets in one thread.
For example, we pass a set of sockets to `select()` and wait until at least one of them is readable.
`select()` updates the set to tell us which sockets are readable.
We then call `recvfrom()` to get the data.

```mermaid
sequenceDiagram
    accTitle: Waiting for a readable socket with select
    participant A as Application
    participant K as Kernel
    rect rgb(223, 237, 255)
        A->>K: select() on multiple sockets
        Note over A: Wait in select()
        Note over K: One socket readable
        K-->>A: Ready count and updated set
    end
    rect rgb(216, 245, 234)
        A->>K: recvfrom() on that socket
        Note over K: Copy to user buffer
        K-->>A: Return byte count
    end
    Note over A: Process datagram
```

For one socket, we now have two system calls instead of one.
The benefit is that we can wait for any of the sockets without polling each one with `recvfrom()`.

Note that another thread may read the datagram after `select()` returns but before we call `recvfrom()`.
With a non-blocking socket, we get `EAGAIN` or `EWOULDBLOCK` in this case instead of waiting for the next datagram.

### Signal-driven I/O

We can ask the kernel to notify us with `SIGIO` when a socket becomes readable.
On Linux, we install a signal handler with `sigaction()`, set the [signal recipient](https://man7.org/linux/man-pages/man2/F_SETOWN.2const.html) with `F_SETOWN`, and enable `O_ASYNC` on the socket.

```mermaid
sequenceDiagram
    accTitle: SIGIO notifies the application before the receive
    participant A as Application
    participant K as Kernel
    rect rgb(223, 237, 255)
        A->>K: sigaction() for SIGIO
        A->>K: F_SETOWN and O_ASYNC
        Note over A: Continue other work
        Note over K: Datagram ready
        K-->>A: SIGIO (readiness)
    end
    rect rgb(216, 245, 234)
        A->>K: recvfrom()
        Note over K: Copy to user buffer
        K-->>A: Return byte count
    end
    Note over A: Process datagram
```

The application can continue running while waiting for the signal.
When the signal arrives, the handler can call `recvfrom()` or notify the main loop to do the read.

### Asynchronous I/O

With [POSIX asynchronous I/O](https://man7.org/linux/man-pages/man7/aio.7.html), we supply the application buffer when we submit the read request.
`aio_read()` returns once the request is queued, whether or not the read has finished.
In this example we request a signal on completion.

```mermaid
sequenceDiagram
    accTitle: Asynchronous read with a completion signal
    participant A as Application
    participant K as I/O system
    rect rgb(223, 237, 255)
        A->>K: aio_read() with buffer
        K-->>A: Request queued
        Note over A: Continue other work
        Note over K: Datagram ready
    end
    rect rgb(216, 245, 234)
        Note over K: Copy to user buffer
        Note over A: Continue other work
        K-->>A: Completion signal
    end
    Note over A: Check the result
    Note over A: On success, use data
```

Unlike `SIGIO` in the previous example, this signal tells us that the read has finished.
We check the result and, if the read succeeded, the data is already in the application buffer.
There is no separate `recvfrom()` call.

### Summary

In the first four models, we handle the first phase differently, but the second phase is the same.
The data is copied during the `recvfrom()` call.
With asynchronous I/O the calling thread can do other work during both phases.

```mermaid
block-beta
    columns 5
    bh["Blocking"] nh["Non-blocking"] mh["Multiplexing"] sh["Signal-driven"] ah["Asynchronous"]
    wait["1. Wait for data"]:5
    b1["Call recvfrom()"] n1["Try recvfrom()"] m1["Call select()"] s1["Enable SIGIO"] a1["Submit aio_read()"]
    b2["Sleep in call"] n2["Retry on EAGAIN"] m2["Wait for any fd"] s2["Other work"] a2["Other work"]
    ready["Datagram ready"]:5
    b3["Same call"] n3["Try again"] m3["select() returns"] s3["SIGIO arrives"] a3["Read pending"]
    copy["2. Copy to the application buffer"]:5
    b4["In recvfrom()"] n4["In recvfrom()"] m4["Call recvfrom()"] s4["Call recvfrom()"] a4["Other work"]
    b5["Read returns"] n5["Read returns"] m5["Read returns"] s5["Read returns"] a5["Completion signal"]
    done["Process the datagram on success"]:5
    classDef head fill:#183653,color:#ffffff,stroke:#183653
    classDef w fill:#dfedff,color:#132f51,stroke:#8aaed4
    classDef c fill:#d8f5ea,color:#114738,stroke:#75bba7
    classDef signal fill:#ffebc3,color:#603b00,stroke:#c99025
    class bh,nh,mh,sh,ah head
    class wait,b1,n1,m1,s1,a1,b2,n2,m2,s2,a2 w
    class copy,b4,n4,m4,s4,a4,done c
    class ready,m3,s3,a5 signal
```

## I/O multiplexing in Linux

### select

With [select()](https://man7.org/linux/man-pages/man2/select.2.html), we use `fd_set` to specify the file descriptors to monitor.
In glibc, the file descriptor number must be less than `FD_SETSIZE`, which is 1024.
This is a limit on the descriptor number, not just the number of sockets we want to monitor.

The timeout argument of `select()` is a `timeval` with seconds and microseconds.
`pselect()` takes a `timespec` with seconds and nanoseconds.

### poll

[poll()](https://man7.org/linux/man-pages/man2/poll.2.html) takes an array of `pollfd` structures.
We specify the events of interest for each descriptor in `events` and check `revents` on return.
There is no `FD_SETSIZE` limit, but the number of entries is still subject to the process's file descriptor limit.

The timeout of `poll()` is in milliseconds.
Note that the unit of a timeout does not guarantee how precisely the thread will wake up.

### epoll

With `select()` and `poll()`, we pass the set of file descriptors to the kernel for each call.
With [epoll](https://man7.org/linux/man-pages/man7/epoll.7.html), the kernel keeps the set between calls.

1. `epoll_create1()` creates an `epoll` instance.
2. `epoll_ctl()` adds, modifies, or removes entries in its interest list.
3. When a monitored descriptor becomes ready, the kernel puts a reference to it on the ready list.
4. `epoll_wait()` waits for events and returns entries from the ready list.

`epoll` is especially useful when we monitor many sockets but only a few are ready at a time.
For short-lived sockets, we also need to consider the cost of changing the interest list with `epoll_ctl()`.
There is no fixed number of sockets at which we should switch from `poll()` to `epoll`.
