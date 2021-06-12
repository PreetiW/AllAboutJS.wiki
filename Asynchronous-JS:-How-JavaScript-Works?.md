# JS Engine consists of

* Execution Context
* Event Queue
* Call Stack

[JS Engine Inside the Browser](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=JS%20Engine#R5VnRbpswFP2aSNtDI2wHQh6bLG03bVK3dOrj5IILaARTYxq6r58NNgnY3VINumh7Aq7NtX3Osa%2BvPUGrbXXJcB5%2FoiFJJ9AJqwl6N4EQAIDEQ1qeGosH%2FcYQsSRUlfaGTfKDKKOjrGUSkqJTkVOa8iTvGgOaZSTgHRtmjO661e5p2m01xxExDJsAp6b1Ngl53Fh919nbr0gSxbpl4KiSLdaVlaGIcUh3Bya0nqAVo5Q3b9tqRVIJnsal%2Be%2FimdK2Y4xk%2FJgfbi8vFl%2Brx92PGJ9dbN7d3jxc%2B2fKyyNOSzVg1Vn%2BpBFgtMxCIp04E7TcxQknmxwHsnQnOBe2mG9T8QXEq3JHGCfVs%2F0E7eiFbAjdEs6eRBX1g4ZWC0Z97g7QR8oWHyDvacVgxXjUet6DIl4ULi%2FACFow8lLR7PKeiiEdguU9lFQXnBW1mM9FBQTzal8o3iL5XEp1Eqadib41%2FppSgweBKO%2BCXXBGv5MVTSkTloxmRDadpGnPhNMkysRnIBgQ7aGl5CcRGj9XBdskDGUzVna7%2FA9AMPS7DC9MhsHCwjAci2B0epOgBxFwTYxcx4JRaxwcpJkB0oeN%2BF5nUSJEdppilfNJhRQ4G0i8sMfM3KJe7zXV6w2s3j5ojHLMEyqhXwy0AvjzqdtBEXqt5QBH5LgWHEcDcm4AucL1XxuOg%2B%2F%2Fj8Rb%2BWpyZhaJIxs1YzHj%2F3EEBp4tAq8rEpS1tqGHtxLc7K7Imwq1%2Bzumq66EP0k4dN5cpvQOp2%2FNOsdG8j2D4OXTcQiCe1usmSW6tOtaZ481FsGLkyL4vsyCb%2BAfIhjZgtSrEqw356fEMPyHGLZuol%2BXYTOVlOHzrg6dzueSCCu8WD%2BSmm31PeQ%2BZQhUURdV15J8zmzb7vFQNZPPq5uba1O4X8hDSQp%2BckJt03Ida5AJKbRB6o8GqZnu3a7FUJ3z6%2FfF6eE37010cGS%2BMZ4kj0g4SBaey8O3%2FZ73tyiR0DiI62EkWqAlC8gv%2BobsWHayZhMqbWMkFZnOY7cbNvxUC9c0qRczTVUvNUSgTWq0k2YA6j94cFbXd9Vn3TNcccwiwg1XNaXt0P%2BAZTMbOi2WodMg8NvF82%2FJwV08s%2FK9WAyznq76S%2BPYUjDTLxXG%2B0HoI6W5qZI0TfLiuWz2QDG4yJsT%2FPukkivuGMtpG73bOWrLbS2iAH32hjteNkO8geHhIYO%2BRpBbpBAXcbtfOv5YQfjIpedtFclbm2lzUQKn5U3JMjWll%2FWNDQBTfy59S%2BMVwbKtGZKlFZS0uL8%2BMAJwoBMjF8ymCHWoA77tzGjRVuucTIhxuPDFBIrP%2Ff1MM532t1xo%2FRM%3D)



[Try Me to Understand How JS Works Visually](http://latentflip.com/loupe/?code=JC5vbignYnV0dG9uJywgJ2NsaWNrJywgZnVuY3Rpb24gb25DbGljaygpIHsKICAgIHNldFRpbWVvdXQoZnVuY3Rpb24gdGltZXIoKSB7CiAgICAgICAgY29uc29sZS5sb2coJ1lvdSBjbGlja2VkIHRoZSBidXR0b24hJyk7ICAgIAogICAgfSwgMjAwMCk7Cn0pOwoKY29uc29sZS5sb2coIkhpISIpOwoKc2V0VGltZW91dChmdW5jdGlvbiB0aW1lb3V0KCkgewogICAgY29uc29sZS5sb2coIkNsaWNrIHRoZSBidXR0b24hIik7Cn0sIDUwMDApOwoKY29uc29sZS5sb2coIldlbGNvbWUgdG8gbG91cGUuIik7!!!PGJ1dHRvbj5DbGljayBtZSE8L2J1dHRvbj4%3D)



# Execution Context

* The JS engine reads our code line by line with help of syntax parsers and creates a execution context (Can be more than one) which is responsible for running our code and does bit of 

* The base execution context is called Global (accessible anywhere, not inside any function) Execution context which has
1. Global object - `window` object in case of browser, it will vary in node env but there is always a global object
2. this keyword (which points to global object in this case)
3. A link to the outer environment -  which will be null in case of global execution context
4. You code which it needs to run

That's why even when you don't put anything in the App.js file and run it in the browser, because we are running the Javascript file the execution context is created and we can access the `window` object in the browser console.


## To Create Execution Context JS does two steps

1. Creation and Hoisting:

* In this step the JS setup the memory for variables (declared with var) and functions. Hence when we execution code and try to access variable which is declared later it still works as variable is already present in the memory and we can also call function which is declared later in the code

2. Code Execution

* Runs the code line by line 

## Scope Chain

* Every outer reference in the execution context is link to its lexical env (where it was created). When we try to find a variable declared with `var` inside a function, if it can't find it there it will keep looking to its outer reference until it reaches global. This is called Scope Chain.


# Call Stack

* It keeps information about which function is currently getting executed and what to call next
* It is stack DS which keep adding functions as they gets called
* We can view `Call Stack` by going into `source tab of Dev Tools` and putting breakpoint in the code


# JavaScript is a Single Threaded Language 

Only does one thing at any particular time or nothing

Then how we can handle things which takes time like API calls or save to Database?


### The Browser consist of:

* JS Engine
* Rendering Engine
* HTTP Request

and JS Engine has hooks where it can talk to these and handover things to browser which it cannot handle by itself. The Browser then does the work and after finishing notifies JS Engine that I have finished and here is the callback method you need to execute along the with results. 

The JS engine then executes the callback function and finish the operation

Hence what happens inside the JS engine is synchronous while what happens inside the browser is asynchronous 










