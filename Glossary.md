This page will contain definitions for terms related to Restore

For basic Redux terms, see [Glossary](http://redux.js.org/docs/Glossary.html)

## CombineReducer

This combines multiple reducers into one reducer which defines the shape of the Store. For details see [combineReducers](http://redux.js.org/docs/api/combineReducers.html)

## thunk 
A "thunk" is a thing that exists outside of Redux -- it has uses in different environments with different use cases. But, I found the available definitions of it somewhat confusing and really didn't get to the heart of what it is -- and how it relates to Redux. The [Wikipedia thunk](https://en.wikipedia.org/wiki/Thunk) definition actually does summarize it at a high level but requires some explanation. It says: "In computer programming, a thunk is a subroutine that is created, often automatically, to assist a call to another subroutine. Thunks are primarily used to represent an additional calculation that a subroutine needs to execute...."

Let's say you have multiple method (subroutines) that request or retrieve data from a remote source. All of them require data on the remote URL and have to put together params in a specific format for passing to the remote source. In this case you could wrap the methods in an enclosing method that takes care of defining the remote source and constructing the proper parameters. That wrapper is called a "thunk." 

A far more complete description of thunks as they apply to Redux is available on Stackoverflow [How to dispatch a Redux action with a timeout?](http://stackoverflow.com/questions/35411423/how-to-dispatch-a-redux-action-with-a-timeout/35415559#35415559) which both defines they and their specific Redux use and tells you where they fall in the range of solutions for handling asynch actions. 

Also there's a good video that called [Basics of Redux Thunk](https://www.youtube.com/watch?v=1QI-UE3-0PU) that does a nice job of introducing them. 


