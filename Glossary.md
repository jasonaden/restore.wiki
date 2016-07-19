This page will contain definitions of terms related to Restore.

For basic Redux terms, see [Glossary](http://redux.js.org/docs/Glossary.html). I would highly recommend using that glossary and also going through the series on Redux available at: 

[Getting Started with Redux](https://egghead.io/courses/getting-started-with-redux)

This is by given by the developer who created Redux and is an really well done introduction. Three of the videos near the near related to React Redux may appear not to apply to us because a lot of it relates to React. However, the concepts he talks about in there are in use in Restore. 


## CombineReducer

This combines multiple reducers into one reducer which defines the shape of the Store. For details see [combineReducers](http://redux.js.org/docs/api/combineReducers.html)

## thunk 
Understanding this term as it relates to Redux depends on already understanding the Redux store, reducers, actions and action creators. See [Redux Basics](http://redux.js.org/docs/basics/index.html) for info on the these items. If you don't know what those things are, get those cleared up and then return here. 
 
A "thunk" is not specific to Redux -- it refers to a type of programming object that has various uses. But I found the available definitions somewhat confusing and really didn't get to the heart of what it is -- and how it relates to Redux. The [Wikipedia thunk](https://en.wikipedia.org/wiki/Thunk) definition actually does summarize it at a high level but requires some explanation. It says: "In computer programming, a thunk is a subroutine that is created, often automatically, to assist a call to another subroutine. Thunks are primarily used to represent an additional calculation that a subroutine needs to execute...."

Let's say you have multiple methods (subroutines) that request or retrieve data from a remote source. All of them require data on the remote URL and all of have require params in a specific format for passing to the remote source. Rather than building the URL setting and param building into each one, you invoke those methods by wrapping them in a new enclosing method that takes care of defining the remote source and constructing the proper parameters and then calls the original remote call method. That wrapper is called a "thunk." 

In the case of Redux, thunks are added to basic Redux with [redux-thunk](https://github.com/gaearon/redux-thunk). In plain Redux, action creators are functions that return a simple JavaScript object that can be dispatched to the Redux store to cause one or more reducers to generate a new version of the store. The simplest statement of what redux-thunk adds to Redux is that it expands the functionality of the store.dispatch() function from only taking an action as an argument. With redux-thunk loaded you can also pass a thunk to dispatch() -- this is  commonly used to dispatch a function (a thunk) that does some kind of asynch action and at some point in the future calls dispatch to send a synchronous action to the store.  

A far more complete description of the above and thunks as they apply to Redux is available on Stackoverflow [How to dispatch a Redux action with a timeout?](http://stackoverflow.com/questions/35411423/how-to-dispatch-a-redux-action-with-a-timeout/35415559#35415559) which both defines them and their specific Redux use and tells you where they fall in the range of available Redux solutions used to handle asynch actions. 

Also there's a good video called [Basics of Redux Thunk](https://www.youtube.com/watch?v=1QI-UE3-0PU) that does a nice job of introducing them. 


