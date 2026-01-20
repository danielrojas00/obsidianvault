---
kindle-sync:
  bookId: '14035'
  title: Node. js
  author: 'Springer, Sebastian;'
  highlightsCount: 595
---
# Node. js
## Metadata
* Author: [[Springer, Sebastian;]]

## Highlights
As usual in JavaScript, the source code isn’t compiled before execution; instead, the files containing the source code are read directly when the application is launched. Launching the application starts a new Node.js process. This is where the first optimization by the V8 — location: [927]() ^ref-13980

---
engine takes place. The source code isn’t directly interpreted, but is first translated into machine code, which is then executed. This technology is referred to as just-in-time (JIT) compilation and is used to increase the execution speed of the JavaScript application. — location: [929]() ^ref-19789

---
All objects are 4-byte-aligned, which means that 2 bits are available to identify pointers. A pointer always ends on 01 in the memory model of the V8 engine, whereas a normal integer value ends on 0. This measure allows integer values to be distinguished very quickly from memory references, which provides an extremely significant performance advantage. — location: [939]() ^ref-56738

---
The first data word consists of a reference to the hidden class of the object, — location: [942]() ^ref-12629

---
The second data word is a pointer to the attributes, that is, the properties of the object. — location: [942]() ^ref-17931

---
third data word refers to the elements of the object. — location: [943]() ^ref-58727

---
Prototypes in JavaScript, on the other hand, are dynamic, which means that properties and methods can be added and removed at runtime. — location: [948]() ^ref-47143

---
objects are represented by their properties and methods, where properties represent the state of an object, and methods are used to interact with the object. — location: [950]() ^ref-36204

---
doesn’t take a class-based approach but instead is based on prototypes, such as the Self language. In JavaScript, every object normally has a prototype property and thus a prototype. In JavaScript, as in other languages, you can create objects. For this purpose, however, you don’t use classes in conjunction with the new operator. Instead, you can create new objects in several different ways. Among other things, you can use constructor functions or the Object.create method. These methods have in common that you create an object and assign the prototype. The prototype is an object from which another object inherits its properties. Another feature of prototypes is that they can be modified at application runtime, allowing you to add new properties and methods. By using prototypes, — location: [954]() ^ref-11862

---
you can build an inheritance hierarchy in JavaScript. — location: [960]() ^ref-28646

---
Normally, accessing properties in a JavaScript engine is done through a directory in the memory. So, if you access a property, this directory is searched for the memory section of the respective property, and then the value can be accessed. Now imagine a large — location: [961]() ^ref-652

---
application — location: [962]() ^ref-25496

---
This method of accessing properties would quickly turn into a problem. — location: [964]() ^ref-17557

---
solution for it—the hidden classes. — location: [965]() ^ref-42222

---
A hidden class is nothing more than a description in which the individual properties of an object can be found in the memory. For this purpose, a hidden class is assigned to each object. This contains the offset to the memory section within the object where the respective property is stored. As soon as you access a property of an object, a hidden class is created for that property and reused for each subsequent access. — location: [969]() ^ref-24461

---
Garbage collection refers to the process of clearing up the application’s memory area in the main memory. Elements that are no longer used are removed from memory so that the space freed up becomes available to the application again. — location: [1024]() ^ref-51120

---
The V8 engine divides the available memory into two areas—one area for storing objects and another area to keep the information about the hidden classes and the executable machine code. The process of garbage collection is relatively simple. When an application is executed, objects and pointers are created in the short-lived area of the V8 engine’s memory. If this memory area is full, it’s cleaned up. Objects that are no longer used are deleted, and objects that are still needed are moved to the long-lived area. — location: [1036]() ^ref-43631

---
Most user interactions cause events that are responded to with appropriate function calls. — location: [1067]() ^ref-9843

---
event-driven means that objects don’t communicate directly with each other via function calls; instead, events are used for this communication. Event-driven programming is therefore primarily used to control the program flow. — location: [1069]() ^ref-50300

---
where the source code is run through linearly, here functions are executed — location: [1071]() ^ref-14285

---
when certain events occur. — location: [1072]() ^ref-4576

---
This pattern is referred to as a publish-subscribe pattern. Objects can thus register with an event emitter and then be notified when the event occurs. The first argument of the on method is the name of the event in the form of a string to respond to. The second argument consists of a callback function that is implemented as — location: [1081]() ^ref-21389

---
arrow function in this case, which is executed once the event occurs. Thus, the function call of the on method does nothing more than register the callback function the first time it’s executed. — location: [1083]() ^ref-45828

---
For this reason, all read and write operations are outsourced using the event loop. — location: [1089]() ^ref-11742

---
The single-threaded approach of Node.js creates the problem that only one operation can be executed at a time. Time-consuming read or write operations in particular would block the entire execution of the application. — location: [1087]() ^ref-6058

---
callback is registered for the request that forwards the request to the operating system; Node.js then regains control and can continue executing the application. Once the external operation is complete, the result is passed back to the event loop. An event occurs and the event loop ensures that the associated callback functions are executed. — location: [1090]() ^ref-57115

---
The event loop alone in combination with the V8 engine allows the execution of JavaScript, but there is still no possibility of interacting with the operating system directly in the form of read or write operations on the file system. In the implementation of server-side applications, accesses to the file system play an important role. — location: [1100]() ^ref-27533

---
libeio — location: [1111]() ^ref-38262

---
offer considerably more possibilities to interact with the file system. — location: [1111]() ^ref-10543

---
To access the file system, Node.js provides its own module, the file system module. This module enables you to address the interfaces of libeio and thus represents a very lightweight wrapper around libeio. — location: [1114]() ^ref-49697

---
libuv — location: [1118]() ^ref-19492

---
This library is primarily used to abstract differences between different operating systems. — location: [1118]() ^ref-7930

---
the core is the V8 engine; it’s supplemented by libev and libeio with the event loop and the asynchronous file system access. With libuv, these two libraries are no longer directly integrated into the platform, but are abstracted. — location: [1120]() ^ref-4966

---
The structure without libuv, — location: [1120]() ^ref-57086

---
it gets more difficult with the event loop and asynchronous file system operations. Some components of libev would need to be rewritten when running on Windows. — location: [1124]() ^ref-12359

---
For Node.js to work on Windows, it’s necessary to provide the core components for Windows platforms. — location: [1122]() ^ref-30261

---
libev is based on native implementations of the operating system of the select function, — location: [1125]() ^ref-62487

---
a variant optimized for the operating system is available in the form of IOCP. — location: [1126]() ^ref-35284

---
avoid having to create different versions of Node.js — location: [1127]() ^ref-40336

---
include an abstraction layer with libuv that allows libev to be used for Linux systems and IOCP for Windows. — location: [1128]() ^ref-32845

---
An operation is passed to the libuv component; within libuv, the operation is passed to the underlying infrastructure, that is, libev or IOCP, — location: [1129]() ^ref-29864

---
Node.js interface remains unchanged regardless of the operating system used. libuv is responsible for managing all asynchronous I/O operations. — location: [1131]() ^ref-29198

---
access to the file system, — location: [1132]() ^ref-35216

---
whether read or write access, is performed via libuv’s interfaces. For this purpose, libuv provides the uv_fs_ functions, as well as timers, that is, time-dependent calls, and asynchronous Transmission Control Protocol (TCP) and User Datagram Protocol — location: [1132]() ^ref-60201

---
libuv manages complex features such as creating and spawning — location: [1135]() ^ref-10713

---
child processes and thread pool scheduling, an abstraction that allows tasks to be completed in separate threads and callbacks to be bound to them. — location: [1135]() ^ref-46668

---
Actually, all servers on the internet are addressed by their IP address. In Internet Protocol version 4 (IPv4), the address is a 32-bit number represented in four blocks of 8 bits each. In IPv6, the addresses have a size of 128 bits and are divided into eight blocks of — location: [1140]() ^ref-36644

---
hexadecimal numbers. You rarely want to work directly with these cryptic addresses, especially if a dynamic assignment via Dynamic Host Configuration Protocol (DHCP) is added. — location: [1142]() ^ref-635

---
The crypto module allows you to encrypt data with different algorithms as well as create digital signatures within your application. — location: [1152]() ^ref-1583

---
With its help, you can compress data and decompress it again when you want to — location: [1160]() ^ref-46659

---
process it. For data compression, you can use two algorithms, Deflate and Gzip. — location: [1160]() ^ref-36337

---
the HTTP parser is written in C and serves as a high-performance tool that reads both HTTP requests and responses. — location: [1167]() ^ref-21828

---
As a developer, this means you can use the HTTP parser to read, for example, the various information in the HTTP header or the text of the message itself. — location: [1168]() ^ref-28390

---
In interactive mode, you can directly enter JavaScript code on the command line and execute it. This type of user interface is referred to as read-eval-print loop (REPL), — location: [1555]() ^ref-17134

---
are read on the command line and evaluated, and then the result is output on the command line. — location: [1556]() ^ref-30454

---
The .break and .clear commands are used when the command line is blocked by incorrect input. — location: [1620]() ^ref-40772

---
http.STATUS_CODES to print the predefined list of HTTP status codes. — location: [1648]() ^ref-65488

---
In the case of Bash on Unix systems, there is a file called .bash_history, which stores all the commands that were entered. A similar functionality exists for the Node.js REPL. In the default configuration, the input is stored in the .node_repl_history file in the user’s root directory. — location: [1654]() ^ref-5153

---
NODE_REPL_MODE — location: [1661]() ^ref-23233

---
sloppy The REPL is set to nonstrict mode. The rules of JavaScript strict mode are overridden. — location: [1663]() ^ref-10157

---
strict The strict value activates the strict mode. In this case, for example, you can no longer create multiple properties with — location: [1665]() ^ref-43586

---
the same name in an object, and changing a constant returns an error. A very good and detailed description of the strict mode can be found at — location: [1666]() ^ref-13787

---
You can use (Ctrl)+(R) and (Ctrl)+(S) to perform backward and forward search runs in the history. — location: [1676]() ^ref-47828

---
You can use the await keyword to wait for an asynchronous operation without registering a callback function. The engine pauses the execution of the current code block until the result is available. The rest of the application remains responsive and can continue its work undisturbed. — location: [1683]() ^ref-15891

---
Normally, you must mark a function in which you want to use the await keyword with the async keyword. Newer versions of the ECMAScript standard provide for a feature called top-level await, which allows you to use await even at the top level of your application and thus without a surrounding async function. — location: [1685]() ^ref-40068

---
application via the Node.js module system. The entire source code is read in and optimized by the JavaScript engine. As a consequence, changes to the source code don’t directly affect the running application. — location: [1699]() ^ref-36687

---
The previous implementation—the CommonJS module system—uses module.exports to export — location: [1709]() ^ref-48020

---
another module system—the ECMAScript module system—has also been included in the standard ECMAScript. This system uses the import and export keywords and isn’t compatible with the CommonJS module system. — location: [1711]() ^ref-26126

---
For the ECMAScript modules to work, it’s required that the files have the .mjs extension. — location: [1714]() ^ref-16505

---
With template strings, such as those used in Listing 3.9, there is a third way to define strings in JavaScript besides single and double quotes. — location: [1735]() ^ref-29884

---
With template strings defined with the backtick character (`), you can use ${} to replace variables or evaluate the JavaScript expressions within a string. It’s also possible to insert line breaks without concatenating the string with the + operator. — location: [1737]() ^ref-60269

---
Actually, a JavaScript engine such as V8 doesn’t have the capabilities to provide a web server in a simple way. For this reason, modules exist for Node.js that extend the functionality of the Node.js platform. — location: [1739]() ^ref-4404

---
Loading modules and other files in Node.js is done via the import keyword. — location: [1743]() ^ref-38451

---
this variable is valid only within the loop. — location: [1750]() ^ref-37720

---
let keyword enables you to define variables at the block level. — location: [1749]() ^ref-10054

---
The third way to define a variable is with the const keyword. Such — location: [1753]() ^ref-65312

---
variables aren’t variables in the true sense, but constants, which means that you can’t change the value of the variable after the initial assignment. — location: [1754]() ^ref-26289

---
With a const object, you can no longer change the reference, but you can change the properties of the object itself. — location: [1756]() ^ref-3862

---
If you actually need variables, you should use let. — location: [1758]() ^ref-42698

---
Using the http module, you can create a client to query other web servers in addition to the initial server. — location: [1758]() ^ref-31676

---
the http module. The return value of this method is the HTTP server, which is available to you as an object for later use. The newly created server object currently has no functionality, nor is a connection opened to the outside world. — location: [1760]() ^ref-33621

---
for your web server application, you only need the server. You can create this with the imported createServer function — location: [1759]() ^ref-4197

---
The next step is to open this very connection toward the clients so that they can connect to the server and retrieve data. The server provides you with the listen method, a way to specify a port and an IP address through which your users can connect to the server. You can pass the port number and the IP address to which the server should be bound to the listen method. — location: [1762]() ^ref-7028

---
Normally, however, you should at least specify the port number, as otherwise any free port will be assigned. The port number is specified as an integer, which must be between 0 and 65,535. — location: [1765]() ^ref-44303

---
There are two things to keep in mind when choosing a port for your web server: The port used must not already be — location: [1766]() ^ref-57335

---
taken by another application, and it should not be in the range of system ports between 0 and 1,023. If you use a port 1,024 or higher, you can run your Node.js script as a normal user; for ports below that value, you need admin privileges. — location: [1767]() ^ref-57425

---
You can specify the IP address as a string, for example, '127.0.0.1'. If you don’t specify any address, the IPv6 address :: or the IPv4 address 0.0.0.0 will be used by default. — location: [1769]() ^ref-32610

---
This means that the server is bound to all interfaces of the system. So, for example, you can reach your server using the name localhost. — location: [1771]() ^ref-1032

---
In addition to specifying the address and port, calling the HTTP server’s listen method opens the connection and makes the server wait for incoming requests. — location: [1772]() ^ref-46426

---
the listen method as the last argument. — location: [1774]() ^ref-27001

---
you don’t take care of such an output yourself, Node.js doesn’t display any further information. — location: [1775]() ^ref-32812

---
Now you should save the script under the name server.mjs. — location: [1776]() ^ref-13623

---
Due to the architecture of Node.js, which is based on the event-driven principle, very little load is created by the web server script because Node.js doesn’t block when it has nothing to do. — location: [1784]() ^ref-14371

---
This primarily causes you to get no output when testing, and, if you leave your browser window open long enough, a time-out error. For this reason, you’ll insert source code in the next step to ensure that incoming requests are also served in a meaningful way. — location: [1788]() ^ref-38526

---
The problem is that although your web server is bound to the correct address and port, it has no logic to handle incoming requests. — location: [1788]() ^ref-12852

---
asynchronous task processing. The web — location: [1793]() ^ref-25431

---
server responds to events, in this case, to the clients’ requests. — location: [1794]() ^ref-43029

---
For this purpose, a function is defined—a callback—which is executed as soon as a request is received. — location: [1794]() ^ref-29621

---
Node.js receives the callback that specifies what should happen when a request from a client reaches the server. — location: [1816]() ^ref-63866

---
request and focus on the server’s response. The first step is to prepare the HTTP header information that will later be sent back to the client. This is done using the writeHead method. The first argument of this function consists of a number representing the HTTP status code. The second argument is an object that contains the actual HTTP header. The key values of the object, such as the content-type value in the example, should be written in lowercase according to convention. — location: [1820]() ^ref-50925

---
Because some browsers such as Firefox return error messages if the character coding isn’t specified correctly, the content type is extended by the information charset=utf-8 to inform the browser that the HTTP body is UTF-8 encoded. — location: [1824]() ^ref-2138

---
You can create the response visible to the user—the HTTP body—using the write method. When this method is called, fragments of the response, called chunks, are sent. — location: [1826]() ^ref-12524

---
However, you should make sure that before calling write, the correct HTTP headers are always sent with writeHead. — location: [1828]() ^ref-28429

---
If you don’t call the writeHead method, the Node.js HTTP server implicitly sends an HTTP header with a status code of 200 and a content type of text/plain, — location: [1829]() ^ref-31095

---
without explicitly providing header information is also valid. Calling write ensures that parts of the response are sent to the client. However, in this case, the client doesn’t know when the server is finished sending the response. — location: [1831]() ^ref-17418

---
so a response — location: [1831]() ^ref-64502

---
the end method of the response object. — location: [1833]() ^ref-23280

---
You can optionally provide a string as an argument. In this case, end behaves in the same way as write as it sends the specified chunk to the client and then terminates the response. — location: [1833]() ^ref-4686

---
The write method has two other features — location: [1835]() ^ref-54226

---
buffer objects. A buffer object consists of binary data that greatly facilitates the streaming of data. — location: [1836]() ^ref-9006

---
second feature consists of specifying the coding of the string, namely, via the — location: [1837]() ^ref-60226

---
second parameter of the write method. — location: [1837]() ^ref-43482

---
Node.js uses utf-8 as the default coding method. Possible other values are utf16le, ascii, or hex. — location: [1838]() ^ref-34507

---
an alternative to combining multiple write calls and one end call, you can also store the entire response to the client in a variable and send it in a single call of the end method. — location: [1840]() ^ref-3953

---
The only change you need to make to the source code of the example is to adjust the content type, which is now text/html instead of text/plain. In addition, the write was dropped, and the HTTP body is sent entirely using the end method. The value passed to the end method contains an HTML string that reflects the structure of the web page to be displayed. — location: [1873]() ^ref-45681

---
separate body constant and use a template string to create a clear multiline string with simple means. — location: [1877]() ^ref-49944

---
Finally, you must pass the body constant to the end method. — location: [1877]() ^ref-1200

---
Because this string is quite large, it’s best to outsource it to the — location: [1876]() ^ref-44994

---
Up to this point, you’ve predominantly been concerned with the response object, that is, the response to the client. Now it’s time to take a closer look at the request object, which is the actual — location: [1882]() ^ref-19341

---
request. This object allows you to read the information sent by the client and include it in the response generation. — location: [1883]() ^ref-20848

---
In classic web applications, information is sent from the browser using the HTTP methods GET and POST. Mostly this is done via forms or parameters that are coded in the URL. You’ll now extend the example and display a string specified by the user in the URL on the output page. — location: [1885]() ^ref-31821

---
The most important adaptation of the source code is that you read the URL the client has requested in the source code and write parts of it in the response. In the request object, the information about which URL the user specified in their browser is present in the url property. — location: [1917]() ^ref-39636

---
A better way to handle URLs is to use the WHATWG URL API, which is now a native part of the Node.js platform; — location: [1925]() ^ref-52757

---
run the node inspect server.mjs command — location: [1986]() ^ref-15310

---
If you add the inspect option when calling your application, the application will start in interactive debug mode. — location: [1994]() ^ref-55700

---
The debug> prompt signals that the debugger is now waiting for your input. — location: [1999]() ^ref-44930

---
If you jump further in the debugger to the second line, you can display the value of the http constant. To do so, you must enter the repl command in the debugger. This command launches an interactive shell from which you can access the debugger environment. — location: [2026]() ^ref-13838

---
the output of a backtrace. — location: [2037]() ^ref-46463

---
The list command helps you to solve this problem. This function ensures that the debugger shows you the currently executed line of source code and a certain number of lines before and after this line. — location: [2031]() ^ref-57359

---
subroutines using the s command and now want to find out how you got to the current location. The backtrace function, or its shorter variant bt, — location: [2038]() ^ref-49203

---
enables you to display the backtrace of the current execution. — location: [2039]() ^ref-50499

---
Another way to find out the values of variables is to use the watch function of the debugger. — location: [2048]() ^ref-58898

---
you pass the name of the variable whose value you want to observe as a string to this function. — location: [2048]() ^ref-29410

---
For more extensive objects, we recommend using the repl command. — location: [2054]() ^ref-63711

---
Watchers therefore offer an advantage mainly for variables with scalar values or small objects. — location: [2053]() ^ref-12242

---
can use for monitoring structures. The unwatch function allows you to remove watchers that have already been set. For this purpose, you only have to pass the name of the variable as a string to the function, and the watcher will be removed. — location: [2061]() ^ref-51002

---
The second watchers function takes no arguments and lists the existing watchers and the associated values of the corresponding variables. — location: [2063]() ^ref-46063

---
A breakpoint represents a marker in the source code at which the debugger automatically stops. With the setBreakpoint function (or sb in the short form) of the debugger, you can define a breakpoint. — location: [2087]() ^ref-37560

---
You can use the c command to continue execution, which then stops at — location: [2090]() ^ref-25104

---
If you don’t specify a value, the breakpoint is set in the current line. — location: [2092]() ^ref-12733

---
you can specify a function as a string at whose first statement the execution will stop. — location: [2093]() ^ref-56526

---
you specify a file name and a line number. — location: [2094]() ^ref-58867

---
The clearBreakpoint or cb command enables you to remove a set breakpoint by specifying the file name and the line number. — location: [2095]() ^ref-29325

---
Alternatively, you can set a breakpoint directly in your source code by inserting the debugger statement. However, the disadvantage is that you have to modify your source code for debugging. In any case, you must make sure to remove all debugger statements after debugging. — location: [2114]() ^ref-62531

---
The --inspect-brk option provides help here by ensuring that the debugger stops at — location: [2161]() ^ref-47736

---
first line; — location: [2161]() ^ref-11055

---
Instead of starting the debugger via the inspect option as before, you must use the --inspect option for remote debugging. — location: [2167]() ^ref-26377

---
nodemon should only be used during development, but never in production. — location: [2206]() ^ref-50723

---
install nodemon via npm using the npm install -g nodemon — location: [2208]() ^ref-35539

---
you should replace the node command with nodemon. — location: [2209]() ^ref-24154

---
With ignore, you can specify files whose modification should not lead to an automatic restart of the process. Finally, execMap is a feature that allows you to automatically start not only JavaScript, but any other scripts, such as Ruby in this case. The execMap property contains a mapping from the file extension to the executing program. — location: [2231]() ^ref-64736

---
inspect for interactive debugging on the command line. — location: [2238]() ^ref-5198

---
additional libraries such as libuv or openssl. This layer represents the execution environment and is written in C++. — location: [2256]() ^ref-55457

---
layer that surrounds the core of the platform is referred to as node bindings and represents the transition between C++ and JavaScript. — location: [2258]() ^ref-48405

---
This part of the platform makes it possible that parts of Node.js itself are implemented in JavaScript and can also be used directly when you implement applications. — location: [2259]() ^ref-45427

---
standard library—consists of the core modules. — location: [2261]() ^ref-15947

---
You have to take care of everything else yourself, which means, for example, you would have to implement access to a database or the WebSocket protocol yourself. But this contradicts the philosophy of Node.js, which envisions many small and reusable components. For this reason, package managers exist for Node.js—most notably Node Package Manager (npm), which is very closely tied to the platform. — location: [2264]() ^ref-43931

---
module is a library in Node.js that can be loaded — location: [2269]() ^ref-51076

---
via the module system and then used in an application. — location: [2269]() ^ref-15834

---
A package consists of one or more modules that have been combined into one package. — location: [2269]() ^ref-40267

---
The range of available packages extends from auxiliary libraries such as lodash and database drivers to complete application frameworks or content management systems (CMSs). — location: [2270]() ^ref-29224

---
Destructuring If you want to store individual properties of objects or elements from arrays in several variables, several operations are necessary, as you — location: [2493]() ^ref-46722

---
For both objects and arrays, you can combine such operations by using destructuring. — location: [2504]() ^ref-39571

---
You can also apply destructuring to deeper levels and combine destructuring for objects and arrays as you wish. — location: [2526]() ^ref-57558

---
The core modules of Node.js have a default export that is broadly similar to the behavior of the old module system. — location: [2530]() ^ref-59948

---
If a file name ends with .mjs, Node.js automatically ensures that the ECMAScript module — location: [2549]() ^ref-44557

---
system is activated. — location: [2550]() ^ref-683

---
Alternatively, you can set the type field in the package.json file to the module value. — location: [2551]() ^ref-7634

---
--input-type flag The third variant is to start your Node.js process with the command-line option --input-type=module. Again, if you decide to do that, you can keep using the .js file extension. — location: [2554]() ^ref-38948

---
package.json File You can use the type field in the — location: [2556]() ^ref-25985

---
package.json file to enable the ECMAScript module system. — location: [2557]() ^ref-52568

---
You can have npm create a package.json file on the command line by running the npm init command. — location: [2560]() ^ref-1207

---
The same restriction applies to the ECMAScript module system. If you try to access these two variables, the system will return a ReferenceError. However, there is a way to obtain the information of the current file and directory name, — location: [2616]() ^ref-18638

---
You can use the import.meta.url property to display the absolute file name of the current script. Here, however, Node.js adds the protocol at the beginning—in this case, the file:// string. To obtain the pure absolute path, you must use the fileURLToPath function from the url module. You get the directory name by passing the absolute file name to the dirname function from the path module. — location: [2630]() ^ref-4602

---
Buffer objects are used whenever binary data — location: [2634]() ^ref-45216

---
handling is involved. — location: [2635]() ^ref-17149

---
The most important methods of buffer objects are the toString method for converting to a string and the write method for writing information to the buffer. — location: [2647]() ^ref-22043

---
you can use the data.toString method, as shown in the example. — location: [2649]() ^ref-23447

---
The timing functions setTimeout, setInterval, and setImmediate aren’t part of the ECMAScript language standard. — location: [2650]() ^ref-44487

---
In the browser, they are part of the window object. Because these functions are essential for implementing time-based features, they have been ported to Node.js and are available globally. — location: [2651]() ^ref-3891

---
have a callback function executed after the specified number of milliseconds has elapsed. — location: [2653]() ^ref-17211

---
The setInterval function executes the specified callback function periodically at intervals, and setImmediate runs the callback function at the end of the current event loop cycle. — location: [2654]() ^ref-44229

---
clear function, for example, clearTimeout, to abort the corresponding operation. — location: [2656]() ^ref-52776

---
setTimeout allows you to — location: [2653]() ^ref-39822

---
console Another functionality you already know from client-side JavaScript—the console object—is also available as a global object and is mainly used for output on the command line during development. — location: [2670]() ^ref-23958

---
debug, info, warn, error   These methods represent different logging priorities.     group, groupEnd   These methods are used to visually group console outputs.     time, timeEnd   These methods allow for a simple time measurement. With  time, you can set a marker, while timeEnd ends the time measurement — location: [2678]() ^ref-33605

---
The two classes, EventTarget and Event, are implementations of the client-side event API. — location: [2690]() ^ref-25602

---
In the broadest sense, you can compare EventTarget to, for example, a button element in the browser that a user has clicked. The biggest difference is that the element structure in the browser is hierarchical, — location: [2691]() ^ref-45497

---
This means that the events aren’t passed through an element tree, but are only triggered at EventTarget. — location: [2692]() ^ref-37460

---
The require function enables you to load external dependencies, while exports or the module object are used to make information available outside your module. — location: [2715]() ^ref-4717

---
only access it within this file, so the variable is only valid within the module. — location: [2721]() ^ref-42404

---
Node.js doesn’t contain anything like that. If you define a variable in a file, you — location: [2720]() ^ref-16009

---
If you define a variable in a file, you can only access it within this file, so the variable is only valid within the module. — location: [2720]() ^ref-42692

---
global: Global Scope — location: [2719]() ^ref-14205

---
If you add a new property to the global object, it will be available as a global property in your entire application, that is, even across file boundaries. — location: [2721]() ^ref-32086

---
Avoid Using Global Variables! At this point, we strongly advise against the use of global variables. — location: [2731]() ^ref-36839

---
Message System for Communicating with Worker Processes You can use three classes, MessageChannel, MessageEvent, and MessagePort, for the communication between worker processes. — location: [2734]() ^ref-16394

---
The MessagePort class represents the end of a bidirectional communication channel, which in turn is represented by the MessageChannel class. The implementation is based on the MessagePort implementation of the browser. — location: [2736]() ^ref-44070

---
performance The performance object is a reference to the perf_hooks module that you can use to measure performance in your application. — location: [2750]() ^ref-16560

---
process — location: [2753]() ^ref-1794

---
The process object is your interface to the current Node.js process running your application. For example, you access standard output, standard input, and standard error output via process.stdout, process.stdin, and process.stderr. You can also use the process object to terminate your application in a controlled manner. — location: [2754]() ^ref-26179

---
With echo $?, you can query the return value of the last application on the Unix shell. — location: [2762]() ^ref-3666

---
A value other than 0 means that an error occurred during execution. — location: [2763]() ^ref-50323

---
The abort method is a little more drastic than process.exit. — location: [2764]() ^ref-24888

---
You can use the argv property of the process object to access the command-line call of your application. Assuming you call your application via the node server.js --env=debug command line, argv contains an array of three elements. — location: [2771]() ^ref-5017

---
The env property provides the environment variables of the current Node.js process. — location: [2774]() ^ref-44960

---
You can use the process object to read the versions of the Node.js platform. process.version returns the version of Node.js itself. process.versions also contains the version information of additional libraries, such as libuv, zlib, openssl, or the V8 engine. — location: [2776]() ^ref-9435

---
With the process object, you can also actively manipulate the current process. — location: [2781]() ^ref-54108

---
you can also use the two methods, process.setgid and process.getgid, with the group ID. The object exported through the process module also represents an EventEmitter. — location: [2784]() ^ref-32851

---
queueMicrotask — location: [2839]() ^ref-60919

---
There are different types of asynchroncity in Node.js. These mainly concern the order of execution. One of the core components of Node.js is the event loop, which is responsible for registering and executing event handlers. — location: [2842]() ^ref-48823

---
To be precise, it’s not part of the event loop, but it’s executed between the different phases of the event loop. Node.js first executes the microtasks—these include directly resolved promises as well as callback functions that you register with the queueMicrotask function. — location: [2862]() ^ref-11121

---
TextEncoder and TextDecoder — location: [2866]() ^ref-20925

---
These are data structures that work with binary raw data. The instances of the Node.js buffer class are also instances of Uint8Array and TypedArray. — location: [2867]() ^ref-39373

---
In Node.js, you often deal with URLs, which is why the platform provides you with the URL class as well as URLSearchParams — location: [2886]() ^ref-9475

---
The URL class represents the various aspects of a URL, such as the protocol, host name, or path. You can use the URLSearchParams class either implicitly along with a URL instance and the searchParams property, or explicitly as a standalone instance. — location: [2903]() ^ref-29487

---
WebAssembly The WebAssembly object controls access to the WebAssembly interfaces of the V8 engine. Using this interface, you can work with WebAssembly within your Node.js application and, for example, outsource performance-critical components. — location: [2905]() ^ref-15510

---
4.3.1    CommonJS In Node.js, a module is a self-encapsulated scope for variables. This means that you can define variables at the top level in a file, and they are valid only in the module. — location: [2911]() ^ref-2961

---
A module never stands for itself; instead, it’s a component of a larger application. — location: [2915]() ^ref-54117

---
The CommonJS module system provides that you load modules represented by files using the require function. This function returns an object representing the public interface of the file. — location: [2922]() ^ref-24819

---
When importing, you pass the path to the file you want to include to the require function. In this context, you can choose between absolute and relative paths. An absolute path starts from the root of the file system; a relative path starts from the current file. Specifying the file extension during import is optional. When loading modules via the require method, the module loader looks not only for the specified — location: [2934]() ^ref-1503

---
file but also for the file name. If no file extension is specified, the module loader appends the extensions .js, .json, and .node. — location: [2936]() ^ref-55190

---
As you already know, the CommonJS module system is still currently the default in Node.js, so you need to explicitly enable the ECMAScript module system. You can achieve this by using one of the following measures: — location: [2941]() ^ref-37723

---
File extension .mjs — location: [2944]() ^ref-8252

---
type field in package.json with the module value — location: [2945]() ^ref-53986

---
--input-type option on the command line with the module value — location: [2946]() ^ref-27021

---
You can import this function using the import keyword. — location: [2954]() ^ref-43409

---
As with the CommonJS modules, the file name and location are arbitrary, and you can use absolute and relative paths. However, you should prefer relative paths for your application in both cases, as this provides better reusability of your application on other systems. — location: [2963]() ^ref-33461

---
Table 4.6, there are two types of exports. Named exports allow you to export variables, functions, or classes. With a default export, you export any expression. — location: [2984]() ^ref-16375

---
There can be only one default export per module, — location: [2985]() ^ref-47782

---
but there can be any number — location: [2986]() ^ref-36566

---
named exports. For named exports, the as keyword also enables you to change the name of the exported object. — location: [2986]() ^ref-35469

---
4.4    Creating and Using Your Own Modules — location: [3029]() ^ref-17299

---
4.4.1    Modules in Node.js: CommonJS For your Node.js application, this principle should be followed: one structure, one file. — location: [3037]() ^ref-53808

---
Loose Coupling, Tight Cohesion This type of modularization uses the principle of loose coupling, — location: [3041]() ^ref-32375

---
that the structures (i.e., functions, objects, or classes) of an application are only loosely connected via interfaces. — location: [3043]() ^ref-59024

---
The components of the individual modules must be closely related to each other, which is referred to as tight cohesion. This means that only the logic actually belonging to the topic of the module is placed in a module. Everything else is swapped to a separate module and addressed via interfaces. — location: [3045]() ^ref-2616

---
Naming Files and JavaScript Structures Unlike JavaScript, not all file systems are case sensitive. To prevent problems in this context, you should only use lowercase letters when naming your files. — location: [3101]() ^ref-28504

---
only the contents and interfaces of a module that are made available through the exports object are published. — location: [3108]() ^ref-34273

---
All other variables, functions, or classes defined within a module are only available in that module. — location: [3109]() ^ref-28985

---
4.4.3    Modules in Node.js: ECMAScript — location: [3110]() ^ref-46294

---
use the type field in the package.json file to activate the ECMAScript module system. — location: [3112]() ^ref-888

---
This command creates a standard package.json. Then you must insert the type — location: [3114]() ^ref-37370

---
the npm init -y command in the directory where you want to create your initial file. This command creates a standard package.json. Then you must insert the type field, — location: [3113]() ^ref-6446

---
you import the wordCount function from the word-count.js file using the import keyword. — location: [3170]() ^ref-20748

---
The change here is that instead of assigning — location: [3152]() ^ref-8008

---
module.exports, you use the export keyword. — location: [3152]() ^ref-57189

---
Required File Name Extension As you’ve seen in the examples in this chapter, specifying the file name extension is mandatory when loading modules in the ECMAScript module system. This applies to both absolute and relative path specifications. — location: [3172]() ^ref-53849

---
4.4.4    Exporting Different Types of Data — location: [3176]() ^ref-3150

---
you export classes or objects or just provide simple values like a string or a number. — location: [3178]() ^ref-46088

---
you can see that implementation and export are separated processes. This is a best practice to make the source code clearer. — location: [3198]() ^ref-59331

---
You should always place the exports at the end of the file so that all developers working with your code will know where to find the module’s interface definition. — location: [3199]() ^ref-39960

---
There are cases when you need to manipulate the behavior of a module from the outside. You can do this by exporting a function that receives arguments from outside and generates a return value based on them. — location: [3201]() ^ref-59207

---
4.4.5    The modules Module The modules module represents the CommonJS module loader. This module shouldn’t be used in conjunction with ECMAScript modules. — location: [3219]() ^ref-14478

---
The two most important components of the modules module are the exports or module.exports object, which you can use to publish modules, and the require function, which you can use to include the module. — location: [3221]() ^ref-31480

---
this module offers you a number of other functionalities that can be very helpful in the development and operation of modules. — location: [3223]() ^ref-63772

---
If you use the ECMAScript module system, then this isn’t the case, and the module variable isn’t defined. — location: [3224]() ^ref-40100

---
These two properties normally specify the absolute file name of the module. — location: [3227]() ^ref-21832

---
information as a basis, — location: [3227]() ^ref-29569

---
module.filename. — location: [3228]() ^ref-15401

---
second variant, that is, module.filename. The module.id property contains the value . when you access it outside of a module, such as in the main file of your application. You can also use these two properties of the module object in the Node.js REPL. — location: [3227]() ^ref-64506

---
You can use the loaded property of the module object to find out if the current module has already been loaded. — location: [3231]() ^ref-62858

---
the value is true. If the current module hasn’t been loaded yet or is still in the load process, the value of this property is false. — location: [3232]() ^ref-43981

---
When a Node.js application is launched, the require.main property is automatically populated with the module object of the initial file. — location: [3233]() ^ref-58551

---
Therefore, you can access the file name of the file that serves as the entry point to your application in each module via require.main.filename. — location: [3234]() ^ref-21720

---
modules module also contains data about the relationships between the modules, that is, which module was loaded by which other module or which modules are loaded by a particular module. The parent property of the module object provides information about the module that loaded the current module. — location: [3235]() ^ref-55104

---
The children property contains an array of modules that the current module loads via require. However, this only applies to your own modules. The core modules aren’t listed in the children array. The objects in this data structure have the same structure as the parent object. — location: [3239]() ^ref-48924

---
4.4.6    Module Loader The inclusion of modules is done either via the require function or via the import statement. — location: [3241]() ^ref-38807

---
For this purpose, you should commit the name of the file that contains the source code of the module. You can specify the file name both as an absolute name and relative to the current file. — location: [3243]() ^ref-27658

---
Resolving Node Package Manager Modules — location: [3253]() ^ref-35501

---
You can load npm modules by not prefixing / or ./ to the module you want to load. — location: [3254]() ^ref-6790

---
If the module loader can’t find the package in this directory structure, it searches in the directories specified in the NODE_PATH environment variable. — location: [3259]() ^ref-40534

---
optimization by caching the module in memory. This means that the module only needs to be loaded and run the first time. The remaining require or import calls with the name of the module are then provided from the cache. As a result, this feature makes sure that the source code is only executed at the first require or import call. — location: [3297]() ^ref-835

---
The better variant, however, is to dispense with any side effect when loading a module and encapsulate it in a function instead. This way, you only have to load the module once and can call the returned function as often as you like. — location: [3321]() ^ref-54676

---
There are several ways to achieve a multiple effect when loading a module. — location: [3320]() ^ref-46904

---
you can load the module, clear the module cache, and load the module again. — location: [3321]() ^ref-11922

---
The resolve method of the require object enables you to find out in which file a certain module is located. — location: [3352]() ^ref-48675

---
The resolve method also performs the same search operations as the actual require method, the only difference being that the module isn’t loaded, but the absolute path of the file in which the module is located is returned as a string. For core modules, resolve returns only the name of the module. — location: [3355]() ^ref-26860

---
Node.js module cache. — location: [3358]() ^ref-7072

---
You can read — location: [3358]() ^ref-20591

---
and edit this cache via the cache property of the require object. The cache object is a normal JavaScript object in which the information is stored. — location: [3358]() ^ref-53017

---
The keys consist of the absolute file names of the respective modules where in each case the value is the module object of the module. — location: [3359]() ^ref-18692

---
If you delete the cache entry for the module after the first require call, — location: [3364]() ^ref-12815

---
the module will be completely removed from the cache, causing it to be reloaded and evaluated the next time it’s called, and any side effect that the module is intended to have will occur again. — location: [3366]() ^ref-47857

---
You can manipulate not only the cache but — location: [3367]() ^ref-45377

---
also the way Node.js loads the modules you include via require. — location: [3367]() ^ref-16706

---
This module enables you to create a web server with Node.js. What is important for you to know at this point is that this is a full-fledged web server that you can run independently from other server applications such as Nginx or Apache. — location: [3390]() ^ref-32569

---
you can respond to incoming HTTP requests and send an appropriate response back to your users’ browsers. — location: [3392]() ^ref-63740

---
The http module and its secure variant, the https module, allow you to respond to different types of requests, accept file uploads, and also take on the role of a browser yourself and send requests to other web servers. — location: [3394]() ^ref-2208

---
Node.js contains a separate module for HTTP/2—the http2 module. — location: [3396]() ^ref-35241

---
you must first create a package.json file in a new directory using the npm init -y — location: [3404]() ^ref-14551

---
If you start the server process and then access it from the browser via the address http://localhost:8080/, — location: [3470]() ^ref-12910

---
This function creates an instance of the server class. — location: [3475]() ^ref-37678

---
You can also do this yourself by creating a new instance using the server constructor of the http module and the new operator. — location: [3476]() ^ref-45264

---
The callback function you pass to the createServer method is bound to the server’s — location: [3477]() ^ref-24693

---
request event. — location: [3478]() ^ref-63358

---
listen With the listen method of the server object, — location: [3479]() ^ref-52222

---
you instruct your server to listen for incoming connections on the specified Transmission Control Protocol (TCP) port and an Internet Protocol (IP) address. — location: [3479]() ^ref-23752

---
write The write method allows you to write only — location: [3481]() ^ref-58344

---
part of the body. — location: [3482]() ^ref-64527

---
You can call this method several times per response. Calling the write method causes the specified content to be sent as a chunk, that is, as part of the message to the client. — location: [3482]() ^ref-33724

---
you can pass the encoding of the string as the second argument and a callback function as the third argument. — location: [3483]() ^ref-6110

---
This function is called as soon as the chunk has been sent. — location: [3484]() ^ref-41811

---
end The write method sends only a part of the message but keeps the response open for further parts. If you want to signal to the client that it has received the entire message with a particular data packet, you must use the end method. — location: [3485]() ^ref-59940

---
client terminates the connection itself after a preconfigured period of time and evaluates this — location: [3487]() ^ref-57107

---
a time-out. — location: [3488]() ^ref-18918

---
The end method has the same signature as the write method. — location: [3488]() ^ref-59186

---
last chunk of a message. After — location: [3489]() ^ref-37842

---
You can use it to send the last chunk of a message. After calling the end method, the response is completed. You can’t send any further chunks. — location: [3488]() ^ref-61252

---
The third optional argument of the listen method allows you to specify the size of the queue for incoming connections. The standard value is 511. — location: [3495]() ^ref-19256

---
Once you’ve bound the server by calling the listen method, it waits for requests. You can stop this process by calling the close method on the server object. This ensures that the server doesn’t accept any new requests. — location: [3500]() ^ref-64337

---
Both write and end accept strings and buffer objects as their first argument. The default value for the encoding is utf8. — location: [3501]() ^ref-19531

---
If you haven’t yet called writeHead — location: [3503]() ^ref-15311

---
before calling write, then write will do this for you and also send the implicit header information to — location: [3503]() ^ref-64708

---
the client. If the write method returns true, it means that the message was successfully passed to the kernel. The value false, on the other hand, means that the message has been queued. When the buffer is freed up again, the drain event gets triggered. Before you finalize the message by calling the end method, you can use the message trailer to add more metadata to the message. The addTrailers method allows you to specify an object with the appropriate information, which is then sent to the client. — location: [3504]() ^ref-64663

---
A special feature of arrow functions is that the parentheses of the parameter list are optional if there is only one parameter. In addition, if there is only one expression, the return value is returned directly. — location: [3521]() ^ref-8815

---
This behavior can be changed by specifying the use strict string. In strict mode, this then has the value undefined. The situation is made even more error-prone by the fact that you can bind a function to another context via the bind method and thus additionally influence the value of this. — location: [3533]() ^ref-21916

---
the value of this is the global object. — location: [3532]() ^ref-25356

---
This fact is especially relevant for asynchronous operations in objects. In this case, you can access the object context by storing it in a separate variable or binding the callback function to the correct context. — location: [3544]() ^ref-63602

---
The listening event isn’t part of the http server itself, but originates from the net module and the server class, which serves as the parent class of the http server. — location: [3562]() ^ref-16425

---
The most important changes consist of defining the information to be displayed in the addresses array and extending the HTML code. Within the template string, the table is built using the map function. To keep the source code as clear and — location: [3638]() ^ref-41119

---
the task of generating the individual rows was outsourced to the createRow function. — location: [3640]() ^ref-7645

---
After that, you must join the returned array into a string using the join method. — location: [3640]() ^ref-29667

---
you must add the possibility to delete addresses from the list. — location: [3646]() ^ref-23189

---
display the address list and delete data. — location: [3647]() ^ref-50198

---
The way in which the server responds determines the URL requested by the client. — location: [3648]() ^ref-17118

---
To identify that URL, you need to evaluate the request. — location: [3648]() ^ref-30542

---
This can be done via the request object, which contains all the information you need on the server side to answer the request accordingly. — location: [3649]() ^ref-3317

---
HTTP request normally consists of two parts: the header and the message body. — location: [3651]() ^ref-60859

---
header contains metadata such as what format the server’s response should be in. It consists of a set of key-value pairs defined in the HTTP standard. The message body (or just body for short) contains the use data of the request. — location: [3652]() ^ref-52089

---
A request without a body occurs when, for example, you inform a web server that you want to see a particular page or delete a resource on the server. — location: [3655]() ^ref-39498

---
To help you implement the additional functionality in your address book, you should make use of the Node.js module system and divide your application into multiple sections. — location: [3662]() ^ref-16907

---
The getList function and the array that holds the data are swapped out into separate modules. — location: [3682]() ^ref-52632

---
generates the HTML structure, you can add one more column per line that contains a link to delete the entry. — location: [3683]() ^ref-19864

---
In the list.js file that — location: [3682]() ^ref-42680

---
You must add the additional column in both the getList and createRow functions. In the latter, the table cell contains a link pointing to the address /delete/<id>, where id identifies the particular data record. — location: [3710]() ^ref-36627

---
you can directly tag the structures you want to make available as an interface to the outside world using the export keyword, like the getList function here. The final part of the application extension is the data.js file, which represents the data storage. — location: [3712]() ^ref-31756

---
In general, you can also solve the import of data by importing a JavaScript Object Notation (JSON) file. — location: [3736]() ^ref-54496

---
This feature is still in experimental status and must first be enabled via the --experimental-json-modules flag. Alternatively, you can read a JSON file with the file system module or use module.createRequire to access the CommonJS module system. — location: [3737]() ^ref-2694

---
The request object is the means by which the client tells the server what to do. The header information of the request is directly available as properties of the request object, and the message body is processed as a stream of one or more data — location: [3743]() ^ref-61676

---
You should treat the request object as a read-only object, or the information received could be corrupted. — location: [3745]() ^ref-41290

---
method The HTTP method specifies what to do with the requested resource. The value of this property is a string that can assume the value GET, POST, PUT, DELETE, HEAD, PATCH, TRACE, or OPTIONS, — location: [3747]() ^ref-16085

---
url In a request, the URL represents the resource the client wants to use. — location: [3750]() ^ref-26446

---
and the url property assumes the value /delete/1. — location: [3752]() ^ref-11212

---
header Metadata about the request is transmitted as key-value pairs via the HTTP header. For example, the accept header with the value application/json defines that the client expects a JSON structure from the server. However, the HTTP header is relevant not only for the server but also for caches located along — location: [3754]() ^ref-8038

---
way. For example, you use the cache-control header to control caching behavior. — location: [3756]() ^ref-60671

---
trailers Trailers serve as the counterpart to the header information . You can access them in a similar way to the headers, namely, via the trailers property. — location: [3759]() ^ref-1593

---
httpVersion This property contains the HTTP version that was used for the — location: [3761]() ^ref-35354

---
request. You can access the individual components of the version number via httpVersionMajor or httpVersionMinor. — location: [3762]() ^ref-40081

---
connection Finally, this property provides access to a socket object that represents the connection between client and server. — location: [3763]() ^ref-27591

---
Deleting Records In the initial file of your application, you must now decide what to do based on the requested URL. — location: [3765]() ^ref-35232

---
id 1 gets deleted. First, you must implement a function that deletes an element from the addresses array. You should outsource this function to a separate module with the file name delete.js. — location: [3767]() ^ref-12340

---
If the client requests the URL /, you must display the address list; if the client calls /delete/1, the record with — location: [3766]() ^ref-58149

---
deleteAddress function, you must make sure that the information coming from the client—in this case, the id—is a string, not a number. — location: [3780]() ^ref-13189

---
For this reason, you must first explicitly convert it to a number before you can perform a strict check for equality with three equal signs. There are several ways to remove an element from an array in JavaScript, including filtering it out using the filter method shown here or using the splice method. — location: [3781]() ^ref-45125

---
you should always do so with three equal — location: [3784]() ^ref-43277

---
Equality in JavaScript If you want to check in JavaScript whether two values match, — location: [3783]() ^ref-554

---
signs. Similarly, you should check for inequality with an exclamation point and two equal signs. This prevents the JavaScript engine from changing the type of the values. Such a strict comparison returns false if you compare string 1 with number 1. With two equal signs, this comparison would return true. If you always use the strict variant for comparisons, you can exclude this source of error. If the types don’t match, you should take typecasting into your own hands. This makes your source code easier to understand. — location: [3785]() ^ref-4886

---
which action to perform based on the URL. — location: [3789]() ^ref-58619

---
In the request callback function in the initial file of your application, you decide — location: [3789]() ^ref-27956

---
you must execute the deleteAddress function and then forward the request back to the list using the request function. — location: [3790]() ^ref-29467

---
HTTP Status Codes The status code signals the status of the request to the browser. The status codes 200 and 302 have already been introduced in two examples. The status codes can be divided into five — location: [3832]() ^ref-24426

---
100–199: Information is provided by the — location: [3836]() ^ref-31757

---
200–299: Feedback is provided on the success of the request. — location: [3837]() ^ref-6493

---
300–399: The client must take further actions (redirection). — location: [3839]() ^ref-13459

---
400–499: A client-side error has occurred. — location: [3840]() ^ref-32437

---
500–599: A server-side — location: [3841]() ^ref-381

---
error has occurred. — location: [3841]() ^ref-23090

---
http.STATUS_CODES object. — location: [3843]() ^ref-30925

---
The easiest way to formulate a correct response header is to use the writeHead method, which normally requires two arguments. — location: [3844]() ^ref-1265

---
number representing the status code, while the second consists of an object with header information. You can use this method only once; after that, you can’t make any modifications to the header. — location: [3845]() ^ref-56706

---
You must also call this method before using — location: [3846]() ^ref-16947

---
write or end to send the body of the message. — location: [3847]() ^ref-35096

---
To set the header information, you must pass the name of the field you want to set to the setHeader method as the first argument, and the corresponding value as the second argument. — location: [3849]() ^ref-610

---
You can also set the header information of the response object individually using the statusCode property and the setHeader method. — location: [3847]() ^ref-18296

---
To modify a header information, you can read the value using the getHeader method and set it via setHeader. — location: [3851]() ^ref-10503

---
The removeHeader method — location: [3852]() ^ref-41474

---
enables you to remove individual fields from the header. — location: [3852]() ^ref-48872

---
5.1.4    Handling the Request Body (Update) The last two operations that are still to be done for your address book are creating and modifying data records. Both operations apply similar structures, so you can combine most of the steps. — location: [3853]() ^ref-59768

---
Delivering the Form First, you need an HTML form that you deliver to the client to create or modify the data records. — location: [3855]() ^ref-20164

---
If you want to edit an existing data record, you must pass the array of addresses and the ID to be edited. Otherwise, you don’t have to transfer anything. The form itself is in a template string, which ensures that the values are correctly inserted into the form elements. Finally, you can return the completed form. — location: [3924]() ^ref-43332

---
Customizing the Router The next step is to include your form in the index.js file of your application. — location: [3927]() ^ref-13575

---
To avoid duplicates in the code, the actual task of sending the response to the client was swapped out to the send function. — location: [3972]() ^ref-60007

---
Restart the server process, and then call the address http://localhost:8080/new; — location: [3973]() ^ref-42952

---
Responding to the Form Submission The actual logic can be found in the callback function of the createServer method. The task of this function is to decide which function to call to create the response; thus, it performs the task of a very simple router in the application. The form is sent to /save using the POST method. — location: [3975]() ^ref-27873

---
In contrast to the header information of the request, the body isn’t available as a property, but must be received via a data stream. The request can be transmitted in one or more parts, called chunks. — location: [4029]() ^ref-44999

---
part of the request is available, the readable event gets triggered. — location: [4030]() ^ref-17929

---
you can retrieve the data using the read method and merge it into a variable. — location: [4031]() ^ref-1502

---
Once the request is completely accepted, the end event gets triggered. At this point, you can use the querystring module of Node.js to process the URL. The parse method ensures that the address formatted as querystring is converted into an object. — location: [4031]() ^ref-5747

---
you must implement and load the saveAddress function. If you save the function in a file named save.js, the import is done via import { saveAddress } from './save.js'; in the index.js file. — location: [4035]() ^ref-36313

---
Saving the Information — location: [4034]() ^ref-45495

---
In the saveAddress function, you distinguish between creating and updating data records depending on whether the passed data record has an id field. For a new data record, you must identify the next free id before inserting it. — location: [4057]() ^ref-30827

---
you should use the map method to extract the id properties of the address records, apply the result to the Math.max method using the spread operator, and add the value 1 to the result. — location: [4059]() ^ref-35602

---
So far, you’ve only delivered dynamic content with your web server. For purely static content such as HTML, CSS, or image files, it makes little sense to store them in a JavaScript template string. — location: [4062]() ^ref-16667

---
For this purpose, you can either use existing packages such as node-static or write the implementation yourself. — location: [4063]() ^ref-42790

---
/>. After that, you just need to make sure that the server delivers the stylesheet correctly. Listing 5.19 shows the adjustments to the createServer callback function. ... import { readFile } from 'fs'; createServer((request, response) => {   const parts = request.url.split('/');   if (parts.includes('delete')) {     data.addresses = deleteAddress(data.addresses, parts[2]); — location: [4083]() ^ref-25767

---
you must add the following line in the head section in the list template of the list.js file: <link rel="stylesheet" href=" style.css" />. — location: [4082]() ^ref-30176

---
you use the readFile function from the fs module to read the requested file from the file system and send it to the client. — location: [4140]() ^ref-47332

---
limit the files a client can request to avoid security problems on your server. The more dynamics you insert at this point, the greater the risk to your system. — location: [4146]() ^ref-64855

---
you should implement a way to upload files. You can implement this yourself and should make use of an already existing functionality. — location: [4153]() ^ref-54467

---
You can create a standard package.json file using the npm init -y command. After this step, you must use the npm install formidable command to install the package. — location: [4155]() ^ref-15214

---
Then the source code of formidable will be downloaded and unpacked into a directory named node_modules. In addition, the package is entered as a dependency in the package.json file in the dependencies section, and a package-lock.json is created, which contains detailed information about the dependencies of your application. — location: [4156]() ^ref-7830

---
dependencies — location: [4225]() ^ref-51179

---
For this reason, you need to install the dependencies in the first step. You can do so via the npm install command in the root directory of your application, where the package.json file is usually located. The package-lock.json file must be included in the version control system that specifies which packages are installed in which version. — location: [4228]() ^ref-2480

---
Using formidable simplifies the handling of the form. — location: [4230]() ^ref-39649

---
The parse function extracts both the form data and the submitted files from the request. — location: [4231]() ^ref-7376

---
Finally, you must use the rename method from the fs module to make sure that the file gets moved to its destination. — location: [4231]() ^ref-32905

---
here. To support spaces in the file names of the requested files, you should use the replaceAll method and replace the string %20, which represents a space character with a real space character when reading the — location: [4234]() ^ref-36185

---
To support spaces in the file names of the requested files, you should use the replaceAll method and replace the string %20, which represents a space character with a real space character when reading the file. — location: [4234]() ^ref-18517

---
For the code example to work smoothly, you should create a subdirectory named assets in the public directory. In the final step, you only need to display the image files in the list. For this purpose, you must insert a new column in the table and display an img element with the file as its source. For data records without an image, no image will be displayed. — location: [4235]() ^ref-42569

---
The HTTP server enables you to respond to the requests from clients. However, if you want to retrieve data from other web servers, for example, via a web service, the HTTP server is of little use. This is where the HTTP client comes into play. — location: [4288]() ^ref-34249

---
In the following sections, Node.js plays the role of the client and interacts with the address book you created earlier. — location: [4294]() ^ref-45376

---
In this context, there are different options available to you to formulate a request. You can either use the http module of Node.js itself or install an additional module. — location: [4294]() ^ref-3874

---
5.2    Node.js as HTTP Client — location: [4292]() ^ref-23375

---
5.2.1    Requests with the http Module — location: [4296]() ^ref-14284

---
The request function of the http module allows you to send requests to any web server. — location: [4297]() ^ref-4914

---
you don’t need to install any additional packages, — location: [4298]() ^ref-9795

---
a somewhat inconvenient interface. To generate a request, — location: [4298]() ^ref-16753

---
To generate a request, you must pass a configuration object and a callback function to the request function, which is executed as soon as the response is received. — location: [4299]() ^ref-5921

---
5.2.2    The request Package — location: [4327]() ^ref-9184

---
A very widely used alternative to the request function of Node.js is the request package. This is an open-source project managed on GitHub and distributed via npm. It’s installed via the npm install request command. — location: [4328]() ^ref-4665

---
Read Accesses After the installation, you can send read requests to a web server by using just a few lines. Listing 5.25 shows the request of the address book example. — location: [4329]() ^ref-18614

---
The post function of the request package generates a POST request to the server. To this request, you must pass an object with the URL to which the information should be sent and the form data. For the key-value combination of — location: [4369]() ^ref-49189

---
formData: formData, you can use the standardized JavaScript shorthand notation formData. You should specify the information to be transmitted as an object. For the file upload, you must pass a readableStream as the value, which you can create via the createReadStream function from the fs module. In the callback function, which is executed after the response arrives, you have access to an error object, the representation of the response, and its body. — location: [4371]() ^ref-18557

---
5.2.3    HTML Parser — location: [4375]() ^ref-42218

---
you locate and extract specific data within the HTML structure. — location: [4377]() ^ref-18626

---
a tool that allows you to work with HTML structures in a similar way to the browser. In addition to this package, there are many other HTML parsers available for Node.js such as the htmlparser2 package or jsdom. — location: [4378]() ^ref-11606

---
Once the server’s data is available to you, you must use the load method of cheerio to load the HTML string. After that you can use selectors to select and use the individual Document Object Model (DOM) nodes. The address data is available in a table structure. This means you need access to the individual table rows, which you get via the tr selector. — location: [4408]() ^ref-48859

---
object, the each method is defined, which you can use to iterate across all found elements. In the callback function, you have access to the index as well as the representation of the object. You can use the index to ignore the first line containing the headings. The line contains alternating td nodes and space characters caused by the indentions in the code. The td nodes in turn contain the text nodes that contain the actual information. You must extract these into an object and insert this object into an array, which you finally output to the console. — location: [4410]() ^ref-28799

---
In the resulting — location: [4410]() ^ref-50747

---
5.3    Secure Communication with HTTPS — location: [4422]() ^ref-10108

---
To switch a Node.js server from HTTP to HTTPS, only a few adjustments are required. — location: [4425]() ^ref-60816

---
HTTP is an unencrypted protocol that poses the risk of a potential attacker eavesdropping on the communication between client and server and thus gaining possession of sensitive data. — location: [4423]() ^ref-25916

---
5.3.1    Creating Certificates — location: [4426]() ^ref-26606

---
First, you need a certificate for encryption. For a product application, you should obtain a certificate from a trusted certificate authority. Alternatively, you can use a Let’s Encrypt certificate. — location: [4427]() ^ref-24706

---
5.3.2    Using HTTPS in the Web Server — location: [4435]() ^ref-46197

---
For secure communication, you need to use the https module of Node.js instead of http. Both are application programming interface (API) compatible, so changes are kept to a minimum. — location: [4436]() ^ref-7743

---
5.4    HTTP/2 — location: [4464]() ^ref-31048

---
First, HTTP/2 should no longer be used in the unencrypted version. Originally, it was planned that HTTP/2 should only exist in an encrypted variant, but the standardization consortium didn’t come to a uniform solution here, so HTTP/2 can be used both encrypted and unencrypted. — location: [4467]() ^ref-3236

---
5.4.1    HTTP/2 Server — location: [4470]() ^ref-64865

---
The new module also builds on an event-based model, so the basic approach to development remains the same. You must import the createSecureServer function from the http2 module and use it instead of the createServer function. — location: [4471]() ^ref-14219

---
The most important difference is that the HTTP/2 server supports the stream event in addition to the request event, which is largely compatible with the http and https modules. This event is triggered when a request is made through an HTTP/2 session and is similar to the request event—the only difference being that this is a socket connection. — location: [4555]() ^ref-64854

---
The constants of the http2 module are also used to generate the response. The specification of [HTTP2_HEADER_STATUS]: 404 is a computed property, that is, a computed property name, which ensures that the value behind the constant is used as an object property. — location: [4561]() ^ref-45119

---
The header information is read via constants defined in the http2 module. In the example, the HTTP2_HEADER_PATH constant is used to access the URL path. Using the respond method of the stream, you can send a part of the response. The constants of the http2 module are also used to generate the response. The specification of [HTTP2_HEADER_STATUS]: 404 is a computed property, that is, a computed property name, which ensures that the value behind the constant is used as an object property. — location: [4560]() ^ref-1195

---
Like the http module, the http2 module can assume the role of an HTTP client and query other servers. — location: [4571]() ^ref-12238

---
5.4.2    HTTP/2 Client — location: [4570]() ^ref-37706

---
To make a request to an HTTP/2 server, you must first establish a connection. This can be done via the connect method to which you pass the target server. — location: [4615]() ^ref-3038

---
In the example, self-signed certificates are used, — location: [4616]() ^ref-54366

---
which usually leads to the termination of the connection. For this reason, you must define the ca key in the second argument and pass the server certificate. — location: [4617]() ^ref-24802

---
In this context, you must pass an object with the computed property HTTP2_HEADER_PATH from the HTTP/2 constants and the value /. — location: [4619]() ^ref-43292

---
In the end handler, you process this data with the cheerio package; read the id, firstname, and lastname information from the table, — location: [4621]() ^ref-53979

---
The second layer of the Express architecture is the middleware layer. In the context of Express, a middleware is a function located between the incoming request and the server’s response to the client. — location: [4659]() ^ref-32566

---
Multiple middleware functions can be chained together to perform specific actions based on the client’s request. — location: [4660]() ^ref-3051

---
The http module of Node.js serves as the foundation for Express. The http module creates the server process on which Express is based. In addition, the request and response objects are available to — location: [4655]() ^ref-44257

---
access the request information and create the response to the client, respectively. — location: [4657]() ^ref-57940

---
The third layer of the Express architecture is the router. This component of Express controls which function should be executed depending on the called URL to generate a response to the client. — location: [4662]() ^ref-9479

---
Based on the chosen http method and URL path, a suitable route is chosen, and one or more callback functions are executed. Within this callback function, you can access the request and response objects, as is the case with the http module. — location: [4696]() ^ref-20219

---
The Express server receives a request from a client. — location: [4696]() ^ref-22647

---
6.3.1    Request The request object is the first argument of the Express routing callback functions and represents the user’s request. — location: [4699]() ^ref-41400

---
In addition to the properties, you also have access to some methods that allow you to read more information about the incoming request. The get method enables you to read header fields from the request. — location: [4724]() ^ref-42919

---
if you’re interested in the Content-Type field, the call is req.get('Content-Type'). — location: [4726]() ^ref-44780

---
6.3.2    Response The response object, which you can access via the second argument of the routing function, represents the response — location: [4728]() ^ref-42452

---
to the client. — location: [4729]() ^ref-30742

---
This Boolean value tells you whether the HTTP headers of the response have already been sent. If this is the case, you can no longer modify — location: [4731]() ^ref-48336

---
For structuring an Express application, a classic model-view-controller (MVC) approach is the best choice. — location: [4763]() ^ref-52839

---
MVC: The Model-View-Controller Pattern The MVC pattern is used to structure applications, especially in web development, where it has become an important standard. — location: [4764]() ^ref-27929

---
Model The models of an MVC application are used for data management. Models encapsulate all operations — location: [4769]() ^ref-55557

---
related to the data of your application. — location: [4769]() ^ref-34771

---
View The task of views consists of displaying information. — location: [4772]() ^ref-7963

---
HTML templates populated with the dynamic data of your application before delivery to the client. In modern applications that are application programming interface (API) heavy, this aspect of the MVC architecture is increasingly taking a back seat, as templates are rarely rendered, and, instead, JSON objects are often sent from the server to the client. — location: [4773]() ^ref-31774

---
Controller A controller contains the — location: [4777]() ^ref-8215

---
control logic of your application. The controller brings models and views together. — location: [4777]() ^ref-53363

---
If the controller contains too much logic, you should outsource it to support functions or models. — location: [4778]() ^ref-51215

---
The more complex the structure becomes, the more time-consuming its adjustments become. — location: [4784]() ^ref-16358

---
moving files and directories and automatically adjusting import statements. — location: [4786]() ^ref-47638

---
An application usually consists of the following components: models, views, controllers, routers, and helpers. — location: [4786]() ^ref-3225

---
the different components—models, views, and controllers—are stored in separate directories. All structures are located in their own files and are named accordingly. — location: [4796]() ^ref-51446

---
When loading the router, you must specify the name of the file in the ECMAScript module system, — location: [4910]() ^ref-22028

---
Node.js doesn’t use this automatically when specifying a directory. — location: [4911]() ^ref-56089

---
Static routes, as you’ve come to know them so far, cover most use cases in a web application. — location: [4920]() ^ref-40785

---
Patterns in Routes Static routes, as you’ve come to know them so far, cover most use cases in a web application. — location: [4919]() ^ref-44450

---
However, there are use cases where you reach the limits due to little flexibility. For this reason, it’s possible to formulate dynamic routes in Express. — location: [4920]() ^ref-44681

---
Route Dependency Note that a route in Express can cause other routes to stop running, depending on where you place it in — location: [4946]() ^ref-57739

---
your application. Express always uses the first suitable route it can find. — location: [4947]() ^ref-52791

---
6.5.2    Controller At this point, your router still implements the complete MVC pattern on its own. This isn’t desirable because readability suffers with increasing functionality, so in the next step, you must outsource everything except the actual route definition to a controller. — location: [4959]() ^ref-2513

---
Export and implementation are linked in this case. However, at this point, you may as well collect all exports at the end of the file. — location: [4977]() ^ref-54931

---
only important thing is to stay consistent and always use the same type of export. — location: [4978]() ^ref-13761

---
In general, you should make sure that a file doesn’t export too many structures, as this can quickly become confusing and indicate that the file hosts too many structures. — location: [4980]() ^ref-52517

---
The controller is included in the router, where a reference to the listAction method of the controller is entered instead of the routing callback function. — location: [4981]() ^ref-36533

---
When extending the router, you must import listAction and use it in the get method of the router. With this modification, you’ve separated the routing of your module and the handling of request and response. — location: [4994]() ^ref-47750

---
The model encapsulates this array and provides a function to read the data and later further methods to modify this data structure. — location: [4998]() ^ref-38364

---
6.5.3    Model — location: [4996]() ^ref-65435

---
Promises A promise is an object that represents the fulfillment of an asynchronous operation in JavaScript. Unlike callback functions, you can work much better with promises and also bind multiple operations to the fulfillment of such a promise object. — location: [5001]() ^ref-51645

---
Promises are a language feature of JavaScript and part of the standard, so they are supported on both the client side and server side. You can create a promise object either with the promise constructor or with Promise.resolve or Promise.reject. — location: [5003]() ^ref-34020

---
and reject arguments. You can use these functions to indicate a success or failure of an asynchronous operation by calling the respective function. Here, you can pass any value that represents something like the return value of the asynchronous operation. — location: [5021]() ^ref-24470

---
You pass a callback function to the promise constructor in the asyncFunction function. This function has access to the resolve — location: [5020]() ^ref-48800

---
The promise object that the asyncFunction returns has the then, catch, and finally methods. — location: [5024]() ^ref-53452

---
Each of these methods accepts a callback function that will be executed in case of success, error, or both, respectively, and will be passed the value you passed when calling resolve or reject. — location: [5025]() ^ref-36196

---
The then method is a special case because — location: [5026]() ^ref-60145

---
here you can specify a second callback function for the case of an error. — location: [5026]() ^ref-47216

---
This promise object is resolved with a reference to the data. This is a problem at first because the information could be changed via this reference. — location: [5029]() ^ref-21659

---
The getAll method returns a promise object that you can create using the Promise.resolve method — location: [5028]() ^ref-40913

---
If you implement the listAction function as an async function as in our example, you can use the await keyword within this function to wait for the promise to resolve. — location: [5052]() ^ref-22543

---
Express supports this type of asynchronicity directly and without additional configuration. — location: [5055]() ^ref-29865

---
6.5.4    View — location: [5056]() ^ref-38726

---
This part is responsible for the display. The output of a JavaScript object isn’t a particularly appealing form of presentation. — location: [5057]() ^ref-5566

---
it’s better to use HTML as the output format at this point. — location: [5058]() ^ref-20833

---
you can save the HTML code in a separate HTML file, read it with JavaScript, and replace the appropriate sections. You can either do this replacement directly using the replace method of the HTML string, or you can use an HTML parser such as Cheerio. — location: [5059]() ^ref-47900

---
The view in this case consists of a render function that receives the data to be displayed as an argument. — location: [5084]() ^ref-49342

---
key design feature of Express is the middleware concept, which makes the framework a very flexible tool. Simply put, middleware here refers to a function that stands between the incoming request and the outgoing response. — location: [5109]() ^ref-44893

---
6.6.1    Custom Middleware You can use a middleware function to extract information from the incoming request and store it, such as with a logger. However, you can also enrich the response based on information from the request. — location: [5113]() ^ref-28548

---
As the first argument, this method optionally accepts a URL path to which the middleware should be applied. — location: [5143]() ^ref-51859

---
If you only pass a callback function, the middleware will be executed on every request. The order in which you register your functions is important. If you first register a regular routing method that doesn’t call the next callback function, your middleware component, which is registered afterwards, won’t be executed. — location: [5144]() ^ref-18188

---
6.6.2    Morgan: Logging Middleware for Express Logging incoming requests is a standard problem for which there are established solutions. Morgan is one of the most popular middleware components available that does this work for — location: [5151]() ^ref-46614

---
you. Use — location: [5153]() ^ref-44282

---
app.listen(8080, () => {   console.log('Server — location: [5172]() ^ref-32707

---
At its core, Morgan consists of a function that accepts a format for the log entries and additional options. — location: [5154]() ^ref-19903

---
The third variant for defining a format consists of using a function instead of a character string. — location: [5180]() ^ref-9138

---
Irrespective of the variant you decide on, you must pass it to the morgan function as the first argument. The option object, which you pass as the second argument to Morgan, allows you to manipulate the behavior of the logger. With the immediate key used in the example, you specify whether the log entry should be written immediately or only when the response is sent to the client. The stream property allows you to specify a writable stream to which the log entries are written. This allows you to write the log entries to not only the console but also a file. — location: [5181]() ^ref-62313

---
you can see how to use the createWriteStream function from the fs module to open a data stream that writes to the access.log file and pass it to Morgan using the stream property of the configuration object. This results in a new entry being written to the file each time it’s accessed. The configuration object of the createWriteStream function with the flags property and the a value ensures that new entries are appended and the existing content isn’t overwritten. Furthermore, the file gets created, if it doesn’t already exist. — location: [5185]() ^ref-59048

---
The skip property allows you to specify a function that can access the request and response and whose return value determines whether an entry is written to — location: [5190]() ^ref-4302

---
the log or not. If the skip function returns the false value, the entry won’t be written. — location: [5191]() ^ref-53522

---
this task becomes much easier if you use the static middleware. — location: [5222]() ^ref-45396

---
6.6.3    Delivering Static Content — location: [5219]() ^ref-6271

---
HTML, JavaScript, CSS, and image files must be loaded. — location: [5221]() ^ref-2876

---
First, you need to make sure that the server delivers the CSS file and that the browser actually loads it. — location: [5246]() ^ref-13258

---
The delivery is carried out via the already mentioned static middleware. — location: [5247]() ^ref-33288

---
you include the static middleware via the use method of the app — location: [5248]() ^ref-48197

---
When you call the static middleware, you pass the name of the directory where the static content resides. For the movie list, this is the public directory in the root of your application. — location: [5276]() ^ref-26586

---
6.7    Extended Routing: Deleting Data Records — location: [5296]() ^ref-22563

---
you provide your users with the option to delete data, — location: [5298]() ^ref-56893

---
you must first insert one link per record in the frontend. This link leads to a route on the server that takes care of deleting the record. — location: [5299]() ^ref-4283

---
After the deletion is done, you must redirect the user to the list so that the view gets updated. — location: [5300]() ^ref-8295

---
The routing functions in Express support all available HTTP methods, including, for example, the DELETE method. — location: [5325]() ^ref-39310

---
the link contains a variable portion representing the ID you can access through the request object. — location: [5331]() ^ref-23578

---
In the removeAction of the controller, you can access the variables of the route via the params object of the request. — location: [5345]() ^ref-19294

---
the routing function by a colon followed by the name of the variable. — location: [5332]() ^ref-28226

---
this case, you can reach the ID passed by the user via request.params.id. Here you should note that Express interprets the transmitted values as strings. To be able to continue using the ID later, you should convert it to a number via the parseInt function. — location: [5346]() ^ref-41322

---
Once you’ve converted the ID, you can call the remove method of the model, which will make sure that the corresponding record in the data source gets deleted. — location: [5364]() ^ref-16982

---
This operation is also asynchronous and works with promises, so put async/await here. — location: [5365]() ^ref-1043

---
avoid a tight coupling between the embedding location and the module here, you must use the baseUrl property that contains the information. This allows you to change the baseUrl in the index.js file at a later stage without having to modify the module. — location: [5369]() ^ref-44824

---
Finally, the remove method of the model filters out the data record to be deleted from the data source and overwrites the data source with the updated information. — location: [5372]() ^ref-50219

---
6.8    Creating and Editing Data Records: Body Parser — location: [5387]() ^ref-3424

---
The body parser provides you with the two functions, json and urlencoded for JSON- and URL-encoded requests, — location: [5543]() ^ref-39990

---
the body parser middleware supports various parsers. If you’re processing an ordinary HTML form, — location: [5574]() ^ref-45358

---
For better control, the controller extracts the required properties from the request.body property provided by the body parser. — location: [5581]() ^ref-39277

---
However, this has the disadvantage that you have no way to send a regular number to the client. With Express 5, you accomplish this with the sendStatus method. — location: [5676]() ^ref-4441

---
However, the problem here is that Express version 4 isn’t compatible with the HTTP/2 module of Node.js. — location: [5722]() ^ref-2347

---
6.10.2    HTTP/2 — location: [5721]() ^ref-9686

---
SPDY is a protocol developed by Google to replace HTTP in version 1. — location: [5725]() ^ref-1746

---
The spdy module is API compatible with the http and https modules of Node.js, so it combines well with Express. With regard to the integration, you can proceed in a similar way as you — location: [5727]() ^ref-37093

---
a template is a static structure, usually an HTML document, with markers that are replaced by concrete values by the template engine at a later point in time. Template engines offer a number of advantages that justify their use in web applications. — location: [5783]() ^ref-19600

---
7    Template Engines — location: [5777]() ^ref-23344

---
Separation of logic and markup Mixing HTML and JavaScript code in an application degrades the readability of the source code on both sides and thus also impacts the maintainability of the entire application. — location: [5786]() ^ref-16653

---
Template engines contribute to this by giving you, the developer, a way to write templates without logic and insert the dynamic parts — location: [5788]() ^ref-21204

---
via markers. — location: [5789]() ^ref-57991

---
Reusability Many template engines have features that allow you to subdivide templates to define blocks, called partials, and then dump them into separate files. — location: [5790]() ^ref-17378

---
Partials can thus be used multiple times in your application. — location: [5791]() ^ref-33274

---
Parallelization of work — location: [5793]() ^ref-16684

---
With a template engine, you can separate the work on the frontend and the backend of your application and parallelize the work. — location: [5794]() ^ref-7613

---
Let’s take the movie/view.js file as an example. This file is responsible for rendering the list and, at its core, consists of a function that provides the HTML structure. — location: [5802]() ^ref-18244

---
7.1    Custom Template Engine — location: [5800]() ^ref-43225

---
Instead of using template strings, you can also implement such a template engine by using markers in your template and then replacing them with dynamic content using the string replace method. Markers in this case are specially marked strings. Usually, special characters such as curly brackets are used here, resulting in markers such as {{movie}}. — location: [5849]() ^ref-53818

---
Template editing takes time and resources in itself, — location: [5854]() ^ref-62866

---
whether you use your own implementation or an existing engine. — location: [5854]() ^ref-56736

---
The templates must be processed. — location: [5854]() ^ref-33570

---
Template engines are anything but simple. — location: [5855]() ^ref-33169

---
7.2    Template Engines in Practice: Pug — location: [5860]() ^ref-54430

---
A very widely used template engine for Node.js is called Pug and was known as Jade for a long time. — location: [5862]() ^ref-18568

---
Calling app.set('view engine', 'pug') causes the default template engine to be set from Express to Pug. This allows you to use the render method of the response object for rendering your templates. — location: [5902]() ^ref-12997

---
By default, the render method expects the templates to be located in a views directory. By calling app.set('views', './templates'), you can change this behavior and adjust the default — location: [5904]() ^ref-16058

---
directory to templates, — location: [5906]() ^ref-2299

---
changing it into a static version as a first step with a hard-coded data record. — location: [5911]() ^ref-20457

---
To do this, you must create a views subdirectory in the movie directory and create a file named list.pug there. Express expects the .pug file extension for template files in combination with Pug. — location: [5911]() ^ref-23027

---
As a first view, you should change the list view to Pug. You can do this by — location: [5910]() ^ref-27322

---
Pug changes the structure of the file considerably, which means the angle brackets of the tags are dropped and so are the closing tags. — location: [5926]() ^ref-17740

---
The indention of the lines reflects the nesting in the Document Object Model (DOM). The attributes of an element are written in parentheses after the tag name, followed by the textual content of a node. To use this template in your application, you should use the render method instead of the send method of the response object in the listAction of the controller. — location: [5927]() ^ref-33190

---
7.2.3    Variables in Pug — location: [5968]() ^ref-62888

---
Like many other template engines, Pug supports the use of variables in templates. This allows you to pass an object to the render method, which you can access in the template. — location: [5970]() ^ref-58439

---
To do this, you must use the #{<variable>} syntax, where <variable> corresponds to the name of the variable you want to access. — location: [5974]() ^ref-2066

---
In the template, you can then access the object via interpolation. To do this, you must use the #{<variable>} syntax, where <variable> corresponds to the name of the variable you want to access. — location: [5973]() ^ref-46728

---
Pug compared to other template engines such as Handlebars is the formulation of templates. — location: [6006]() ^ref-38364

---
First, Pug interprets any line that starts with a < character as text. This means, for example, that regular HTML tags can be written without any problem. Another option is to have a period directly follow the tag that is to be followed by the text. A third variant is to place a | symbol at the beginning of the line. Even then, Pug interprets this line as text. — location: [6012]() ^ref-23915

---
To organize your HTML code and also to apply CSS, HTML classes and IDs are used in most cases. A class is introduced by a . and an ID by a # character; each directly follows the tag. You can combine classes, IDs, and also multiple classes by simply concatenating them. — location: [6015]() ^ref-31677

---
To be more flexible in this context, you can use a loop to iterate over the individual entries. To do this, you must first ensure that the controller passes all records to the view. — location: [6046]() ^ref-54103

---
Extends and includes allow you to create reusable blocks and then combine them into larger templates. — location: [6077]() ^ref-31951

---
Optionally, you can specify placeholders that will be displayed if the block isn’t overwritten. — location: [6090]() ^ref-40814

---
Includes are therefore better suited for independent subtemplates. If the template needs to be integrated into an environment with certain variables, the mixins presented — location: [6142]() ^ref-57431

---
A mixin is very similar to a function. You must first define a mixin, and then you can call it as often as you like. The result of such a call is a template block. — location: [6144]() ^ref-18410

---
A mixin allows you to create a dynamic HTML block relying on a defined interface, namely, the mixin’s signature. — location: [6146]() ^ref-17318

---
To use this mixin, you must first include the file in your list template and then address the mixin. — location: [6154]() ^ref-42698

---
define a mixin via the mixin keyword followed by the mixin name. — location: [6164]() ^ref-21631

---
Mixins become particularly interesting when you combine them with includes. Specifically, this means that you can either swap out individual mixins or a collection of mixins into a separate file, include it via includes, and then use it. With such a strategy, you achieve maximum reusability of your mixins. — location: [6166]() ^ref-51240

---
Pug divides the template processing process into two parts. First, the template is prepared in the compile process. The placeholders are then inserted into this compiled template. — location: [6194]() ^ref-48911

---
You can also address this feature directly, for example, by using the compileFile method. — location: [6196]() ^ref-44013

---
