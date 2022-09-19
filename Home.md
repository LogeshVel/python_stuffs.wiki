Welcome to the python_stuffs wiki!

# synchronous and asynchronous

## synchronous

On a **synchronous** request, you make the request and stop executing your program until you get a response from the HTTP server (or an error if the server can't be reached, or a timeout if the sever is taking way, way too long to reply) The interpreter is blocked until the request is completed.

**A typical synchronous method returns the result directly to the caller as soon as it completes executing.**


A **synchronous** program is executed one step at a time.

## asynchronous

On **asynchronous** requests, you "launch" the request, and you kind of "forget about it", meaning: The interpreter continues executing the code after the request is made without waiting for the request to be completed.

This seems... rather pointless, right? You send the request "to the void of space", and continue executing as usual? What happens when the server sends you its response? I made a request, and I wanna know what happened to it! Otherwise, I wouldn't have typed that in my code to begin with!!

Well, here's where the callback comes in. You launch the request "to the void of space" BUT you provide a callback function so when the HTTP server on the other end sends you its response, that function is run with said response as the first argument.

**An asynchronous method starts a job in the background and returns to the caller immediately.**

An **asynchronous** program behaves differently. It still takes one execution step at a time. The difference is that the system may not wait for an execution step to be completed before moving on to the next one.



[Advanced asyncio](https://youtu.be/sW76-pRkZk8)
