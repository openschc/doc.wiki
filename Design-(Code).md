# Design of the code

***

## Software Environment

* Language: the code is in Python, targetting:
  * micropython (for LoPy-type of devices)
  * Python 3 (on server/desktop) 

* Coding Style:
  * You should loosely follow [the google python style guide](http://google.github.io/styleguide/pyguide.html).  However, the style should not be firstly coerced.  Please coding first.

* Usage: the main usage of openschc, is expected to be akin to a library, encapsulating the inner protocol details (a model is maybe Python [http.server](https://docs.python.org/3/library/http.server.html) ? )
 * Concurrency: 
   * The initial design is to have the event loop would be outside the library:
     * TENTATIVE: Abstracting external scheduler through callbacks
     * TENTATIVE: maybe provide a asyncio-like interface (uasyncio)

***

* Design:
  * [Iteration 1](Design-(Code)--~-Attempt-1)
  