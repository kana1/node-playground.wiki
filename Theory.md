**MEAN** (MongoDB, ExpressJS, AngularJS, NodeJS) Stack

stack is very popular among web developers. This stack is galloping the most popular, free of charge, open source, web development stack LAMP (Linux, Apache, MySQL and PHP, Perl or Python). In MEAN, MongoDB offers a more flexible, accommodating layer for storing data. Node.js provides a better nexus for running your server, while Express.js helps standardize how you build your websites. On the client and AngularJS provides a clean way of adding interactive functions. Put them all together and they make a clean, coherent mechanism for moving data from user to disk farm and back again. Though both stacks are powerful, ultimately the choice to switch to a MEAN stack from LAMP will be based in your organization and the priorities and use-cases for the project under development  [[1](http://www.mantralabsglobal.com/blogs/lamp-vs-mean-stack-business-and-developer-perspective/)].

**Node.js**

Node.js: use non-blocking, event-driven I/O to remain lightweight and efficient in the face of data-intensive real-time applications that run across distributed devices.

Node.js is not a silver-bullet new platform that will dominate the web development world. Instead, it’s a platform that fills a particular need. And understanding this is absolutely essential. Node.js operates on a single-thread, using non-blocking I/O calls, allowing it to support tens of thousands of concurrent connections (held in the [event loop](https://blog.risingstack.com/node-js-at-scale-understanding-node-js-event-loop/)). You definitely don’t want to use Node.js for CPU-intensive operations; in fact, using it for heavy computation will annul nearly all of its advantages [[2](https://www.toptal.com/nodejs/why-the-hell-would-i-use-node-js)]. Node.js was never created to solve the compute scaling problem. It was created to solve the I/O scaling problem, which it does really well.

An important thing to realize is that Node is not a web server. By itself it doesn't do anything. It doesn't work like Apache. There is no config file where you point it to you HTML files. If you want it to be a HTTP server, you have to write an HTTP server (with the help of its built-in libraries). Node.js is just another way to execute code on your computer. It is simply a JavaScript run time [[3](http://blog.modulus.io/absolute-beginners-guide-to-nodejs)].

In conclusion if your use case does not contain CPU intensive operations nor access any blocking resources, you can exploit the benefits of Node.js and enjoy fast and salable network applications. Welcome to the real-time web [[4](https://www.toptal.com/nodejs/why-the-hell-would-i-use-node-js)].

**NPM**: The Node Package Manager

When discussing Node.js, one thing that definitely should not be omitted is built-in support for package management using the NPM tool that comes by default with every Node.js installation


**Express.js**

a Sinatra-inspired web development framework for Node.js, and the de-facto standard for the majority of Node.js applications out there today.

