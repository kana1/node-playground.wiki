This page holds any node/js related information.

Node.js

Node.js: use non-blocking, event-driven I/O to remain lightweight and efficient in the face of data-intensive real-time applications that run across distributed devices.

Node.js is not a silver-bullet new platform that will dominate the web development world. Instead, it’s a platform that fills a particular need. And understanding this is absolutely essential. Node.js operates on a single-thread, using non-blocking I/O calls, allowing it to support tens of thousands of concurrent connections (held in the event loop). You definitely don’t want to use Node.js for CPU-intensive operations; in fact, using it for heavy computation will annul nearly all of its advantages [[1](https://www.toptal.com/nodejs/why-the-hell-would-i-use-node-js)]. Node.js was never created to solve the compute scaling problem. It was created to solve the I/O scaling problem, which it does really well.

An important thing to realize is that Node is not a web server. By itself it doesn't do anything. It doesn't work like Apache. There is no config file where you point it to you HTML files. If you want it to be a HTTP server, you have to write an HTTP server (with the help of its built-in libraries). Node.js is just another way to execute code on your computer. It is simply a JavaScript run time [[2](http://blog.modulus.io/absolute-beginners-guide-to-nodejs)].

Why use Node.js? If your use case does not contain CPU intensive operations nor access any blocking resources, you can exploit the benefits of Node.js and enjoy fast and salable network applications. Welcome to the real-time web [[3](https://www.toptal.com/nodejs/why-the-hell-would-i-use-node-js)].


NPM: The Node Package Manager

When discussing Node.js, one thing that definitely should not be omitted is built-in support for package management using the NPM tool that comes by default with every Node.js installation


Express.js.

a Sinatra-inspired web development framework for Node.js, and the de-facto standard for the majority of Node.js applications out there today.

