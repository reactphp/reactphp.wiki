## How can I use blocking functions?

The short version is: *You can't*.

React is based on non-blocking I/O. Since PHP is single-threaded, that means that you cannot make any blocking calls without blocking the entire process. Which means that if you have 1K concurrent users, if each one blocks for just one millisecond, it will block the entire process for a whole second.

What are blocking functions? Pretty much any existing PHP code that touches the filesystem or the network. This includes, but is not limited to:

* `sleep`
* `file_get_contents`
* `file_put_contents`
* `mkdir`
* `fsockopen`
* `PDO`
* `mysql_*`
* *etc.*

If you need to use blocking calls, move them to a separate process and use inter-process communication.

## How can I use React with my web framework?

There's two answers to this question.

The first one is: You can't, because it makes blocking calls.

The second one is: You shouldn't. React is made for long-running scripts. Network daemons. Programs that need to handle lots of concurrent connections and stream data incrementally. Traditional synchronous PHP stacks are good at what they do. Share-nothing horizontally scalable architecture, short-lived scripts that serve small pages, then go away. Your web framework is made for websites, and websites are best served by something like nginx+fcgi or similar.

So don't try to waste your time making it work with React.

## How do I communicate between processes?

Why should I do this?

* Blocking calls: If you rely on something that does blocking calls, you can have a pool of workers that handle them. You need the workers to talk to the main daemon process.

* Multiple servers: If you have more than one server, and your application is stateful, you need to synchronize the changes between them.

* Sync + async stack: In many cases you will be running an async daemon alongside a traditional web stack. You may want to send messages from sync to async. For example: PHP behind nginx accepts a web request, sends a message to ratchet, ratchet broadcasts to all connected peers.

All of these use cases need the same thing: Inter-process communication. There's a couple supported of ways of doing IPC, that integrate with the event loop:

* [React/ZMQ](https://github.com/reactphp/zmq): Builds on the ZMQ messaging library.
* [React/Stomp](https://github.com/reactphp/stomp): Allows you to connect to a message broker, such as RabbitMQ or Apollo.
* [DNode-PHP](https://github.com/bergie/dnode-php): RPC protocol with implementations in many languages.
* [Predis/Async](https://github.com/nrk/predis-async): Async driver for redis, which can be used for pub/sub or as a message queue.

## What about Threads?

![No](http://www.reactiongifs.com/wp-content/uploads/2012/06/tracey-jordan-nope.gif)

PHP is single threaded. Therefore it is technically impossible to do multithreading in PHP.

React is based on an event loop, which allows for concurrent network I/O within a single thread. It has a very low overhead, which allows it to handle many connections simultaneously. This is the same model that Nginx uses, and it's one of the approaches for solving the C10K problem.